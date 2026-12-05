# 3. Main Flows

[Architecture index](README.md) · Previous: [2. Backend Modules](02-backend-modules.md) · Next: [4. Event Catalog](04-event-catalog.md)

Sequence diagrams for the main flows (Report 2 A3). Participants are the backend modules of [§2](02-backend-modules.md); each store is drawn next to the module that owns it.

Conventions used in every flow:
- **Status change** = a conditional update on the expected current status (`update Ride where _id = :id and status = <from>`) plus a `RideStatusAudit` insert. If no document matched, the transition is rejected with 409. This is how a status change racing a cancel, or two accepts, is resolved: the first write wins.
- **Event bus** = Ride writes the event to its outbox **in the same Mongo transaction** as the status change and audit; a relay publishes it to the Redis Stream `ride-events`; Invoice consumes it in group `invoice` ([§4](04-event-catalog.md)). Delivery is at-least-once; consumers are idempotent (NFR-9) by `eventId` and by the unique key `(rideId, type)`.
- **SSE events** used below: `ride.requested`, `ride.offer`, `ride.no_drivers`, `ride.assigned`, `ride.closed`, `ride.driver_arrived`, `ride.started`, `ride.completed`, `ride.cancelled`, `payment.required`, `payment.succeeded`, `payment.failed`, `payment.refunded`. Payloads and delivery: [§6](06-realtime-sse.md).
- Endpoint paths are working names; the contracts are defined in the OpenAPI spec (A14).

## 3.1 Request a Ride and Notify Nearest Drivers
FR-RID-1…4, FR-DRV-4, NFR-1.

```mermaid
sequenceDiagram
    autonumber
    actor P as Passenger App
    participant RID as Ride
    participant DB as Mongo (Ride)
    participant IDN as Identity
    participant INV as Invoice
    participant LK as Lookup
    participant PR as Promotion
    participant MAP as Gateways (Maps)
    participant DRV as Driver
    participant RT as Realtime
    actor D as Driver Apps

    P->>RID: POST /rides (rideTypeId, pickup, dropoff, paymentMethod, promoCode?)
    RID->>IDN: isActive(userId)
    RID->>INV: hasUnpaidInvoices(userId)
    break blocked or has unpaid invoice
        RID-->>P: 409 with reason
    end
    RID->>LK: getRideType(rideTypeId)
    opt promoCode given
        RID->>PR: findByCode(code)
        break unknown code
            RID-->>P: 422 unknown promotion
        end
    end
    RID->>MAP: routeDistanceMiles(pickup, dropoff)
    RID->>DB: insert Ride (Created, active = true, snapshots, distanceMile) + audit
    break unique index (passenger, active = true) violated
        RID-->>P: 409 already has an active ride
    end
    RID->>DRV: findNearbyDrivers(pickup, 3)
    DRV-->>RID: driverIds (online, seen in last 60 s, not busy)
    RID->>DB: status Created to Pending + audit
    loop each driver found
        RID->>RT: pushToUser(driver, ride.requested)
        RT-->>D: SSE ride.requested
    end
    opt no driver found
        RID->>RT: pushToUser(passenger, ride.no_drivers)
    end
    RID-->>P: 201 ride (Pending)
```

- The "one active ride per passenger" check is enforced by a unique partial index, so two requests sent at once cannot both pass.
- With no driver in range the ride stays **Pending**; the passenger is told and may cancel (no automatic timeout, OI-9). Drivers who come online later do not receive rides that are already Pending.

## 3.2 Driver Offer and Passenger Accept
FR-DRV-5, FR-RID-5, FR-RID-6, DR-1e.

```mermaid
sequenceDiagram
    autonumber
    actor D as Driver App
    participant RID as Ride
    participant DB as Mongo (Ride)
    participant DRV as Driver
    participant RT as Realtime
    actor P as Passenger App

    D->>RID: POST /rides/:id/offers (price)
    RID->>DB: load ride
    break ride not Pending, or price below milePrice x distanceMile
        RID-->>D: 409 or 422
    end
    RID->>DB: insert RideOffer (expiresAt = now + 15 min)
    RID->>RT: pushToUser(passenger, ride.offer)
    RT-->>P: SSE ride.offer
    RID-->>D: 201 offer

    P->>RID: POST /rides/:id/offers/:offerId/accept
    RID->>DRV: reserve(driverId)
    break driver offline, not seen recently, or busy
        DRV-->>RID: false
        RID-->>P: 409 driver not available
    end
    RID->>DB: begin transaction
    RID->>DB: update Ride where status = Pending, set WaitingDriver, driver, acceptedPrice
    RID->>DB: update RideOffer where expiresAt > now, set isAccepted, unset expiresAt
    RID->>DB: insert audit Pending to WaitingDriver
    alt both updates matched
        RID->>DB: commit
        RID->>RT: pushToUser(driver, ride.assigned)
        RT-->>D: SSE ride.assigned
        RID->>RT: pushToUser(other offering drivers, ride.closed)
        RID-->>P: 200 ride (WaitingDriver)
    else ride already accepted or offer expired
        RID->>DB: abort
        RID->>DRV: release(driverId)
        RID-->>P: 409
    end
```

- **Same driver, two passengers:** `reserve` is one Redis script (check online and fresh, then `SADD busy`), so only one accept can reserve the driver.
- **Two accepts on the same ride:** only one matches `status = Pending`; the other aborts and releases its driver.
- **Accept racing the TTL delete:** the offer update requires `expiresAt > now`, because the Mongo TTL monitor runs only about once a minute. Once accepted, `expiresAt` is unset, so the TTL index can no longer delete the offer.
- The ride and offer updates share one Mongo transaction, which needs MongoDB running as a replica set (A12).
- Other offers are not touched: they become void because the ride is no longer Pending, and the TTL index deletes them later.
- A driver may go offline with open offers; accepting such an offer fails at `reserve`.

## 3.3 Driver Online, Location Updates, Offline
FR-DRV-1…3, DR-1c, DR-1i.

```mermaid
sequenceDiagram
    autonumber
    actor D as Driver App
    participant DRV as Driver
    participant R as Redis (Driver)
    participant PRF as Profile

    D->>DRV: POST /driver/online (lat, lng)
    DRV->>PRF: setAvailability(driverId, true)
    DRV->>R: GEOADD drivers:geo, ZADD drivers:lastseen now
    DRV-->>D: 200

    loop every 10 s while online
        D->>DRV: PUT /driver/location (lat, lng)
        alt driver is in drivers:geo
            DRV->>R: GEOADD drivers:geo, ZADD drivers:lastseen now
            DRV-->>D: 204
        else driver is offline
            DRV-->>D: 409 go online first
        end
    end

    D->>DRV: POST /driver/offline
    DRV->>R: script: if in drivers:busy fail, else ZREM drivers:geo and drivers:lastseen
    alt driver is busy
        DRV-->>D: 409 on an active ride
    else
        DRV->>PRF: setAvailability(driverId, false)
        DRV-->>D: 200
    end
```

Redis keys owned by Driver (members are driver profile IDs):

| Key | Type | Meaning |
|---|---|---|
| `drivers:geo` | GEO | Live location of every online driver. Membership = online. |
| `drivers:lastseen` | Sorted set, score = last update time | Drivers not seen for 60 s are treated as gone (app closed without going offline). |
| `drivers:busy` | Set | Drivers on an active ride; changed only by `reserve` / `release`. |

`findNearbyDrivers` = `GEOSEARCH drivers:geo` by 3-mile radius, then drop members that are in `drivers:busy` or have a `drivers:lastseen` score older than 60 s; all in Redis, so it meets NFR-1. A periodic job removes stale members from `drivers:geo` and `drivers:lastseen` (A10). The 10 s update interval and the 60 s stale limit are config values.

## 3.4 Ride Lifecycle, Invoice and Online Payment
FR-DRV-6, FR-RID-7, FR-RID-8, FR-INV-1…6, FR-INV-9.

```mermaid
sequenceDiagram
    autonumber
    actor D as Driver App
    participant RID as Ride
    participant DRV as Driver
    participant RT as Realtime
    actor P as Passenger App
    participant BUS as Event bus
    participant INV as Invoice
    participant DB as MySQL (Invoice)
    participant PG as Gateways (Payment)
    participant PSP as Payment Provider

    D->>RID: POST /rides/:id/arrived
    RID->>RID: status WaitingDriver to DriverArrived + audit
    RID->>RT: pushToUser(passenger, ride.driver_arrived)
    D->>RID: POST /rides/:id/start
    RID->>RID: status DriverArrived to Ongoing + audit + outbox ride.started, set extraWaitingMinute (one Mongo transaction)
    RID->>RT: pushToUser(passenger, ride.started)
    RID-->>BUS: relay publishes ride.started (pricing inputs)
    BUS->>INV: ride.started
    INV->>DB: insert Draft Ride invoice (unique rideId + type) + processed_event
    INV->>BUS: XACK
    D->>RID: POST /rides/:id/dropoff
    RID->>RID: status Ongoing to Arrived + audit
    D->>RID: POST /rides/:id/complete
    RID->>RID: status Arrived to Completed, active = false + audit + outbox ride.completed (one Mongo transaction)
    RID->>DRV: release(driverId)
    RID->>RT: pushToUser(passenger, ride.completed)
    RID-->>BUS: relay publishes ride.completed (pricing inputs)
    BUS->>INV: ride.completed
    alt cash
        INV->>DB: compute totals, invoice Paid + processed_event (one transaction)
        INV->>BUS: XACK
    else online
        INV->>DB: compute totals, invoice Pending, insert PaymentTransaction Pending + processed_event (one transaction)
        INV->>PG: createSession(transactionId, amount, expires in 30 min)
        PG->>PSP: create checkout session
        PSP-->>PG: gatewayReference, paymentUrl
        INV->>DB: save gatewayReference, paymentUrl
        INV->>RT: pushToUser(passenger, payment.required with paymentUrl)
        RT-->>P: SSE payment.required
        INV->>BUS: XACK
        P->>PSP: pays on the provider page
        PSP->>INV: POST /payments/webhook
        INV->>PG: verifyWebhook(signature)
        INV->>DB: lock transaction by transactionId (client reference), apply §7.3
        alt duplicate, or no transition from the current status
            INV-->>PSP: 200, ignored
        else success, amount matches, all linked invoices Pending
            INV->>DB: transaction Paid, linked invoices Paid + audit (one transaction)
            INV->>RT: pushToUser(passenger, payment.succeeded)
        else success, but amount mismatch or an invoice already Paid
            INV->>DB: transaction Refunding + audit
            INV->>PG: refund(gatewayReference, capturedAmount)
            INV->>RT: pushToUser(passenger, payment.refunded)
        else failure
            INV->>DB: transaction Rejected + audit, invoices stay Pending
            INV->>RT: pushToUser(passenger, payment.failed)
        end
        INV-->>PSP: 200
    end
```

- **Waiting minutes (FR-RID-8)** are computed once, at start, from audit timestamps: `extraWaitingMinute = max(0, ceil(minutes(DriverArrived to Ongoing)) − waitingMinutesIncluded)`. No live timer is needed.
- **Event handling** (idempotency, retries, the payment-session step after a crash) follows [§4.5](04-event-catalog.md#45-consumer-rules-invoice).
- **Pricing inputs in both events:** `ride.started` and `ride.completed` both carry `rideId`, the passenger `userId`, `paymentMethod`, `acceptedPrice`, `extraWaitingMinute`, `extraWaitingMinutePrice` and `promotionSnapshot`. If `ride.started` is lost or arrives late, `ride.completed` creates the invoice instead (an upsert on `(rideId, type)`), so a ride never gets two invoices and never ends up without one.
- The external gateway call happens **outside** any MySQL transaction: the transaction row is committed as Pending first, then the session is created.
- **A payment that never arrives:** the session expires after 30 minutes and the transaction becomes Expired ([§7.4](07-payment-state-machines.md#74-webhook-and-status-check)); the invoice stays Pending, so the passenger cannot request another ride (FR-RID-2) until they pay it through flow [§3.5b](#35b-pay-one-invoice-passenger-or-settle-many-driver).
- **Rejected or expired attempt:** the invoice stays **Pending**; a new attempt creates a new transaction ([§7.5](07-payment-state-machines.md#75-starting-a-new-attempt)). All statuses and transitions: [§7](07-payment-state-machines.md).

## 3.5 Cancellation and Settling Invoices
FR-RID-9, FR-DRV-7, FR-INV-8, FR-INV-10…12.

### 3.5a Cancel a ride

```mermaid
sequenceDiagram
    autonumber
    actor U as Passenger or Driver App
    participant RID as Ride
    participant DRV as Driver
    participant RT as Realtime
    participant BUS as Event bus
    participant INV as Invoice
    participant DB as MySQL (Invoice)

    U->>RID: POST /rides/:id/cancel
    RID->>RID: update where status in allowed set and caller is on the ride, set Cancelled, active = false + audit (actor) + outbox ride.cancelled (one Mongo transaction)
    break no match (already Ongoing, Cancelled, or not the caller's ride)
        RID-->>U: 409
    end
    alt a driver was assigned
        RID->>DRV: release(driverId)
        RID->>RT: pushToUser(other party, ride.cancelled)
    else still Pending
        RID->>RT: pushToUser(drivers who offered, ride.closed)
    end
    RID-->>BUS: relay publishes ride.cancelled (rideId, cancelling userId and role, driverAssigned, fee)
    RID-->>U: 200
    BUS->>INV: ride.cancelled
    opt driverAssigned
        INV->>DB: insert Cancellation invoice, Pending, online (unique rideId + type)
    end
    INV->>DB: processed_event (same MySQL transaction)
    INV->>BUS: XACK
```

Allowed set: a passenger may cancel from `Created`, `Pending`, `WaitingDriver` or `DriverArrived`; a driver only from `WaitingDriver` or `DriverArrived`, and only their own ride. The fee comes from the ride type snapshot (`cancellationPassengerFees` or `cancellationDriverFees`).

### 3.5b Pay one invoice (passenger) or settle many (driver)

```mermaid
sequenceDiagram
    autonumber
    actor U as Passenger or Driver App
    participant INV as Invoice
    participant DB as MySQL (Invoice)
    participant PG as Gateways (Payment)
    participant PSP as Payment Provider

    alt passenger pays one invoice
        U->>INV: POST /invoices/:id/pay
    else driver settles cancellation invoices
        U->>INV: POST /invoices/settle (invoiceIds or all)
    end
    INV->>DB: begin, SELECT invoices FOR UPDATE
    break any invoice not owned by caller or not Pending
        INV->>DB: rollback
        INV-->>U: 409
    end
    opt same invoice set already in a Pending transaction with a live session
        INV->>DB: rollback
        INV-->>U: 200 existing paymentUrl (resume)
    end
    break any invoice in a different Pending transaction
        INV->>DB: rollback
        INV-->>U: 409
    end
    INV->>DB: insert PaymentTransaction Pending (amount = sum of grandTotal), link invoices, commit
    INV->>PG: createSession(transactionId, amount, expires in 30 min)
    PG->>PSP: create checkout session
    PSP-->>PG: gatewayReference, paymentUrl
    INV->>DB: save gatewayReference, paymentUrl
    INV-->>U: 200 paymentUrl
    Note over U,PSP: Result arrives by webhook, handled as in §3.4. On success all linked invoices become Paid in one MySQL transaction.
```

- A passenger with any unpaid invoice is rejected at ride request ([§3.1](#31-request-a-ride-and-notify-nearest-drivers), step 3) until it is paid here.
- An invoice may belong to only **one Pending transaction at a time**; the row lock plus this check stops double payment from two tabs or a settle racing a single pay. Asking again for the same invoice(s) resumes the existing session ([§7.5](07-payment-state-machines.md#75-starting-a-new-attempt)).
- A driver's unpaid invoices block nothing (FR-INV-12); settling is optional for them in v1.

## 3.6 Forget Password (OTP)
FR-IDN-6.

```mermaid
sequenceDiagram
    autonumber
    actor U as Passenger or Driver App
    participant IDN as Identity
    participant R as Redis (Identity)
    participant DB as Mongo (Users)
    participant SMS as Gateways (SMS)

    U->>IDN: POST /auth/password/otp (country, mobile)
    IDN->>R: INCR otp:rate:country:mobile (TTL 1 h)
    break more than 3 requests in the hour
        IDN-->>U: 429
    end
    IDN->>DB: find active user by country + mobile
    opt user found
        IDN->>R: SET otp:userId = hash(code), attempts = 0, TTL 5 min (replaces any older code)
        IDN->>SMS: send(mobile, code)
        Note over SMS: v1 fake gateway writes the code to the log
    end
    IDN-->>U: 202 (same answer whether or not the user exists)

    U->>IDN: POST /auth/password/otp/verify (country, mobile, code)
    IDN->>R: increment attempts on otp:userId
    alt no code, or more than 5 attempts
        IDN->>R: DEL otp:userId
        IDN-->>U: 400 request a new code
    else wrong code
        IDN-->>U: 400 invalid code
    else code matches
        IDN->>R: DEL otp:userId (single use)
        IDN->>R: SET reset:token = userId, TTL 10 min
        IDN-->>U: 200 resetToken
    end

    U->>IDN: POST /auth/password/reset (resetToken, newPassword)
    IDN->>R: GETDEL reset:token
    break token missing or expired
        IDN-->>U: 400
    end
    IDN->>DB: update password = bcrypt(newPassword)
    IDN-->>U: 204
```

- The code is 6 digits and stored hashed. With at most 5 attempts per code and 3 codes per hour, guessing is not practical.
- The short-lived, single-use **reset token** proves the OTP was verified before the reset.
- Logging the code is for v1 only and must be off in production (A15).

---

[Architecture index](README.md) · Previous: [2. Backend Modules](02-backend-modules.md) · Next: [4. Event Catalog](04-event-catalog.md)
