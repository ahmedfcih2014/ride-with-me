# Architecture

| Item | Value |
|---|---|
| Version | 1.0 (Draft) |
| Related | [SRS](SRS.md), [Data Model](DATA_MODEL.md), [Functionalities](FUNCTIONALITIES.md), [Tech Stack](TECH_STACK.md) |
| Answers | [Review Report 2](../reviews/REPORT_2.md), [Review Report 3](../reviews/REPORT_3_SIMPLE_ARCH.md), [Review Report 4](../reviews/REPORT_4_SIMPLE_ARCH.md), sized for this project |

How **Ride With Me** is built. The aim is the **simplest design that is still correct**: no lost invoices, no driver on two rides, no double payment, no data that only lives in a cache.

A larger design for running many instances (outbox + Redis Streams, SSE fan-out across instances, a reconciliation job with invariants, 16 ADRs) is on the branch `feat/fix-arch`. It is kept there for the day this project outgrows one server. It is **not** part of v1.

---

## 1. Shape of the System

### 1.1 Ground rules
1. **One backend process.** NestJS runs as a single instance. It serves REST, SSE and the payment webhook, and runs the one background job. A crash is handled by a restart policy, not by redundancy.
2. **Modules talk by in-process method calls.** There is no message bus. A call that must not be lost is idempotent and is backed by a periodic sweep (§5.3).
3. **Databases are the source of truth.** MongoDB and MySQL hold every fact. Redis holds only things that can be lost and rebuilt (cache, live driver positions, OTPs). Losing Redis never loses money or ride state.
4. **Every state change is a conditional update.** "Change X from status A to status B only if it is still A." The first write wins, and the loser gets `409`.

Rule 1 is what keeps everything else simple: SSE connections, short-lived caches and the job all live in one process. If a second instance is ever needed, read `feat/fix-arch` first. SSE delivery, the in-memory caches (§8.1) and "the job runs once" would all need the changes described there.

### 1.2 Containers

```mermaid
flowchart LR
    subgraph Browser
        PA[Passenger App]
        DA[Driver App]
        AP[Admin Portal]
    end
    NGX["nginx<br/>serves the 3 SPA builds,<br/>proxies /api (SSE unbuffered)"]
    API["NestJS backend<br/>1 instance<br/>REST + SSE + webhook + sweep job"]
    MONGO[("MongoDB<br/>single-node replica set")]
    MYSQL[("MySQL<br/>invoices, payments")]
    REDIS[("Redis<br/>cache, driver GEO, OTP")]
    MAPS[Google Maps]
    PSP[Payment provider]
    SMS["SMS gateway<br/>(fake: writes to log)"]

    PA & DA & AP --> NGX --> API
    PSP -- webhook --> NGX
    API --> MONGO & MYSQL & REDIS
    API --> MAPS & PSP & SMS
    PA & DA -. "map tiles, place search" .-> MAPS
    PA & DA -. "pay on hosted checkout page" .-> PSP
```

| Container | Notes |
|---|---|
| nginx | Serves the three React builds. Proxies `/api` to the backend with `proxy_buffering off` and a read timeout above the SSE ping interval (§7). |
| Backend | NestJS, TypeScript. Restart policy `always`. Health endpoint `GET /api/health` (Mongo, MySQL, Redis). |
| MongoDB | A **single-node replica set** (`--replSet rs0`, one member). This is a startup flag, not a cluster. It is needed for multi-document transactions (status + audit, accept). |
| MySQL | InnoDB. Money columns are `DECIMAL(10,2)`. |
| Redis | No persistence needed (§1.1 rule 3). |

---

## 2. Backend Modules

```mermaid
flowchart TB
    ADM[Admin]
    RID["Ride<br/>(rides, offers, audit,<br/>driver availability)"]
    INV["Invoice<br/>(invoices, payments)"]
    ACC["Account<br/>(users, profiles, admins,<br/>auth, OTP)"]
    subgraph Shared
        LK[Lookup]
        PR[Promotion]
        RT[Realtime / SSE]
        INT["Integrations<br/>Maps, Payment, SMS"]
    end

    ADM --> ACC & RID & INV & LK & PR & RT
    RID --> ACC & INV & LK & PR & RT & INT
    INV --> RT & INT
    ACC --> LK & INT
    RT --> ACC
```

An arrow means "calls an exported service method of". There are **no cycles**. Each module reads and writes only its own data.

| Module | Owns | Does |
|---|---|---|
| **Account** | `Users`, `PassengerProfile`, `DriverProfile`, `Admin` (Mongo); OTP and reset tokens (Redis) | Register (creates the profile), login, admin login, forget password, profile view/update, block/unblock, the startup seed (§10). Exports the auth guards (§8). |
| **Ride** | `Ride`, `RideOffer`, `RideStatusAudit` (Mongo); `drivers:geo`, `drivers:lastseen` (Redis) | Driver online/offline/location, nearest-driver search, ride request, offers, accept, status changes, cancel, admin force close, rate, the sweep job (§5.3). |
| **Invoice** | `Invoice`, `PaymentTransaction`, `invoice_payment_transaction` (MySQL) | Draft, finalize and cancellation invoices; pay, settle, webhook. Gets everything it needs about a ride as method arguments and **never calls Ride**. |
| **Admin** | Nothing | All `/admin/*` endpoints and their role checks; calls the other modules. |
| Lookup | Lookup collections (Mongo) + Redis cache | Read-through cached reads, CRUD with cache invalidation (FR-ADM-1, 2). Delete is a soft delete (`isActive = false`), because rides and profiles reference lookups. An inactive entry stays readable through the records that already reference it, but it is never offered again: the app lists (`GET /lookups/*`) return only active entries, and a write that sends an inactive or unknown ID gets `422` (§5.1, "Inactive lookups"). |
| Promotion | `Promotion` (Mongo) | CRUD; `findByCode` for ride requests. |
| Realtime | Open SSE connections (in memory) | `GET /api/events`; `push(profileId, event, data)`; `disconnect(userId)`. |
| Integrations | Nothing | `MapsGateway.routeDistanceMiles`, `PaymentGateway` (§6.4), `SmsGateway.send` (fake in v1). Each is an interface, so the implementation can be swapped. |

Why there is no separate Driver module: driver availability and rides need each other. Going offline needs "is the driver on an active ride?", and the nearest-driver search needs "who is free?". Two modules would call each other, so the driver live state lives in Ride. In the same way, Identity and Profile are one **Account** module, because register creates a profile and the profile shows the user's name.

### 2.1 Calls between modules
| Caller → Provider | Method | Used for |
|---|---|---|
| Ride → Invoice | `hasUnpaidInvoices(profileId)` | FR-RID-2 (counts `Draft` and `Pending`; never `Void`). |
| Ride → Invoice | `createDraft(ride)`, `finalize(ride)`, `createCancellation(ride)`, `voidDraft(ride)` | After the Mongo commit (§5). All idempotent. |
| Ride → Invoice | `startPayment(profileId, invoiceIds)` | First payment attempt of an online ride (§6). |
| Ride → Account | `getDriverCard(profileId)`, `getPassengerCard(profileId)`, `setAvailability(profileId, bool)` | SSE payloads; the `availableForRides` flag. |
| Ride → Promotion / Lookup / Maps | `findByCode`, `getRideType`, `routeDistanceMiles` | Ride request. |
| Ride, Invoice → Realtime | `push(profileId, event, data)` | SSE (§7). |
| Admin → Account, Ride, Realtime | `block(userId)`, then `Ride.removeDriver(profileId)` (drivers only), then `disconnect(userId)` | FR-ADM-3. A blocked driver leaves the search at once, and the user's open streams are closed. |
| Admin → Ride | `forceClose(rideId, adminId)` | FR-ADM-10 (§5.3). |

**Identifiers:** outside Account, passengers and drivers are always identified by their **profile ID**. That includes rides, offers, Redis keys, SSE, `Invoice.profileId` and `PaymentTransaction.profileId`. The access token carries both `userId` and `profileId`. `userId` is used only for login, blocking and password reset.

---

## 3. Key Decisions

| Decision | Why | The larger option (`feat/fix-arch`) |
|---|---|---|
| Modular monolith, **one instance** | One developer, small load; nothing to coordinate. | `api` + `worker` roles, 2+ instances. |
| **Direct calls** Ride → Invoice after commit, idempotent, plus a **sweep job** | Simplest way to never lose an invoice. Redis pub/sub (the original plan) drops a message when the handler fails or the process restarts. | Transactional outbox + Redis Streams + inbox + DLQ + reconciliation. |
| **Mongo decides "driver busy"** through a unique index on active rides | A database constraint cannot drift; no busy set to keep in step. | Redis busy set + reserve/release + repair job. |
| Stale drivers removed **lazily during search** | No cleanup job needed. | Periodic cleanup job. |
| SSE **in memory**; on reconnect the client **reloads state over REST** | One instance means one place to look; REST is the truth. | Redis pub/sub fan-out + per-user replay buffer + `Last-Event-ID`. |
| Expired payment attempts are **resolved lazily** when the user pays again | No payment job; the invoice stays Pending and blocks the passenger, so the user always comes back through this path. | Periodic status-check and refund-retry job. |
| Short in-memory cache of `isActive` (app guard) and of the admin record (admin guard) | A blocked user is locked out within 60 s; a deleted or demoted admin loses their rights at once (the entry is evicted on change). No token revocation store needed. | — (left open there) |
| Keep: Mongo/MySQL split, SSE, snapshots, ULIDs, `lat/lng` as String, offer TTL, cancellation fee as an invoice, no ride timeout | Already decided in the SRS; still simple. | Same, with ADRs. |

---

## 4. Driver Availability and Search (Ride module)

| Redis key | Type | Meaning |
|---|---|---|
| `drivers:geo` | GEO | Last position of each online driver (member = driver profile ID). |
| `drivers:lastseen` | Sorted set (score = time of last update) | Online drivers and when they were last heard from. Membership = online. |

| Action | Rule |
|---|---|
| `POST /api/driver/online {lat, lng}` | `GEOADD` + `ZADD`; `availableForRides = true`. |
| `PUT /api/driver/location {lat, lng}` every 10 s | Only if the driver is in `drivers:lastseen` (else `409`, and the app calls *online* again). Then `GEOADD` + `ZADD`. |
| `POST /api/driver/offline` | (1) Delete the driver's open offers (those that still have `expiresAt`) and push `ride.offer_withdrawn` to their passengers. (2) If the driver has an active ride → `409`. (3) `ZREM` both keys; `availableForRides = false`. |
| `removeDriver(profileId)` (admin block) | `ZREM` both keys; `availableForRides = false`. The guard rejects the driver's next call, so they cannot come back online. |
| **Nearest drivers** (FR-RID-4) | `GEOSEARCH drivers:geo BYRADIUS 3 mi ASC COUNT 20`. Drop members whose last-seen time is older than 60 s, and `ZREM` them from both keys (lazy cleanup). Drop drivers with an active ride: one indexed query, `Ride.find({ driver: {$in: ids}, active: true })`. Well within NFR-1. |

- **Busy is not stored in Redis.** A Mongo **partial unique index** on `Ride(driver)` where `active = true` makes it impossible to assign one driver to two active rides, even when two passengers accept at the same moment (§5.1).
- A driver whose app goes silent for over 60 s is dropped at the next search, even during a ride. Their next location update gets `409`, and the app calls *online* again. No data is lost.
- The `availableForRides` flag on the profile is for display only. Redis decides who is searchable.

---

## 5. Ride Flows

Every ride status change runs **one Mongo transaction**: a conditional update on the expected status, plus the caller's ownership (`passenger = me` or `driver = me`), plus a `RideStatusAudit` insert. No match → `409`.

### 5.1 Request, offer, accept

```mermaid
sequenceDiagram
    autonumber
    actor P as Passenger
    participant R as Ride
    participant I as Invoice
    participant RT as Realtime
    actor D as Drivers

    P->>R: POST /rides (rideType, pickup, dropoff, paymentMethod, promoCode?)
    R->>I: hasUnpaidInvoices(passenger)
    break unpaid invoice
        R-->>P: 409
    end
    R->>R: ride type (422 if unknown or inactive), promotion (422 if unknown), Maps distance (503 on timeout)
    R->>R: insert Ride Created, active=true + audit
    break unique (passenger, active) violated
        R-->>P: 409 already has an active ride
    end
    R->>R: nearest drivers (§4)
    R->>R: Ride where id and status=Created → Pending, notifiedDrivers = ids + audit
    break no match (the passenger cancelled meanwhile)
        R-->>P: 409, no driver notified
    end
    R->>RT: push each driver ride.requested (or passenger ride.no_drivers)
    R-->>P: 201

    D->>R: POST /rides/:id/offers (price)
    Note over R: ride Pending, driver in notifiedDrivers,<br/>driver last seen <= 60 s, driver has no active ride,<br/>price has <= 2 decimals and >= minOffer
    R->>R: upsert RideOffer (ride, driver): price, expiresAt = now + 15 min
    R->>RT: push passenger ride.offer (+ driver card)

    P->>R: POST /rides/:id/offers/:offerId/accept
    Note over R: driver last seen <= 60 s, else 409
    R->>R: transaction: offer where ride=id and expiresAt > now<br/>Ride where passenger=me and status=Pending → WaitingDriver, driver, acceptedPrice<br/>offer isAccepted=true, unset expiresAt + audit<br/>delete the driver's other open offers
    alt committed
        R->>RT: push driver ride.assigned, other notified drivers ride.closed,<br/>passengers of the deleted offers ride.offer_withdrawn
        R-->>P: 200
    else no match, offer expired, or unique (driver, active) violated
        R-->>P: 409
    end
```

- **`Created → Pending` is conditional.** Since a passenger may cancel from `Created` (§5.3), the request moves the ride to `Pending` only if it is still `Created`. If the update matches nothing, the ride was cancelled meanwhile: no driver is notified and the request answers `409`. Any offer on such a ride also gets `409`, because the ride is not `Pending`.
- **Inactive lookups.** A new write must reference only active lookups: a ride request with an inactive RideType, a register with an inactive Country, and a driver profile update with an inactive CarMake or CarType all get `422`. A field that is not sent (or sent unchanged) is not checked, so a profile that already points at an inactive entry keeps it and still shows it.
- **One offer per driver per ride** (unique `(ride, driver)`); a new offer replaces the old one.
- **Only free, online drivers can offer.** Offer submit checks that the driver is in `drivers:lastseen` (seen within 60 s) and has no active ride. When a driver is accepted on one ride, their open offers on other rides are deleted in the same transaction and those passengers get `ride.offer_withdrawn`. An offer that races past these checks is still stopped by the unique `(driver, active)` index on accept.
- **`minOffer = ceil2(milePrice × distanceMile)`** (money rule, §6.1). It is sent in `ride.requested`.
- **Two accepts on one ride:** only one matches `status = Pending`. **One driver accepted by two passengers:** the unique `(driver, active)` index rejects the second commit. **Accept vs driver going offline:** both write the offer document, so Mongo lets only one of them win (§4).
- The offer is checked against `expiresAt > now` and not only for existence, because the TTL monitor deletes expired offers only about once a minute.
- No driver found → the ride stays Pending and the passenger may cancel for free (no automatic timeout, OI-9). Drivers who come online later do not see it.

### 5.2 Ride lifecycle and invoice

```mermaid
sequenceDiagram
    autonumber
    actor D as Driver
    participant R as Ride
    participant I as Invoice
    participant RT as Realtime
    actor P as Passenger

    D->>R: POST /rides/:id/arrived
    R->>R: WaitingDriver → DriverArrived + audit
    R->>RT: push passenger ride.driver_arrived
    D->>R: POST /rides/:id/start
    R->>R: DriverArrived → Ongoing, extraWaitingMinute + audit
    R->>I: createDraft(ride)
    R->>RT: push passenger ride.started
    D->>R: POST /rides/:id/dropoff
    R->>R: Ongoing → Arrived + audit
    D->>R: POST /rides/:id/complete
    R->>R: Arrived → Completed, active=false, closedAt, invoiceSynced=false + audit
    R->>I: finalize(ride)
    Note over I: cash → Paid, online → Pending
    R->>RT: push passenger ride.completed
    R-->>D: 200 (grandTotal)
    opt online
        R-)I: startPayment(passenger, [invoiceId]) (not awaited)
        I->>RT: push passenger payment.required (paymentUrl)
    end
```

- **Waiting minutes** (FR-RID-8) are computed once at start, from the time of the `DriverArrived` audit record: `max(0, ceil(minutes since DriverArrived) − waitingMinutesIncluded)`.
- **Invoice calls run after the Mongo commit.** If one fails, the error is logged and the driver still gets `200`; the sweep (§5.3) creates the invoice later. All methods are idempotent through the unique `(rideId, type)` key, so a repeated call is harmless. `finalize` creates the invoice itself if `createDraft` never ran.
- **`invoiceSynced`.** A close that needs an Invoice call sets `invoiceSynced = false` in the same transaction. When the call succeeds, Ride sets it to `true`. A close that needs no call sets it to `true` at once. If the `true` write is lost, the sweep only repeats a harmless call.
- **Cash amount for the driver.** The `complete` response carries `grandTotal`, computed from the ride with the §6.1 formulas, so the driver knows what to collect even if `finalize` failed.
- If `startPayment` fails, nothing is lost: the invoice is Pending, and the passenger pays it from the invoice screen (§6).

### 5.3 Cancel, rate, and the sweep

**Cancel** `POST /rides/:id/cancel`:
- A passenger may cancel from `Created`, `Pending`, `WaitingDriver` or `DriverArrived`. Cancelling from `Created` is free, as from `Pending`. This way a ride left in `Created` by a failure during the request never locks the passenger out.
- A driver may cancel only the ride assigned to them, from `WaitingDriver` or `DriverArrived`.
- One transaction: `Cancelled`, `active = false`, `closedAt`, `cancelledBy`, `cancellationFeePayer`, `invoiceSynced` + audit. **Who pays is decided here, once**, and stored in `cancellationFeePayer` (`passenger`, `driver`, or absent for no fee), so the sweep never has to decide again:
  - No driver assigned (`Created`, `Pending`) → no fee.
  - A driver was assigned → the canceller pays their fee (`cancellationPassengerFees` or `cancellationDriverFees`), except in the two cases below.
  - **Vanished driver.** A passenger who cancels in `WaitingDriver` or `DriverArrived` pays no fee if the driver was not seen in the last 60 s (`drivers:lastseen`).
  - **Passenger no-show.** A driver who cancels in `DriverArrived` after `waitingMinutesIncluded` has passed (counted from the `DriverArrived` audit time, as in §5.2) pays **no fee**; the passenger pays `cancellationPassengerFees` instead (`cancellationFeePayer = passenger`). `GET /rides/active` gives the driver `noShowCancelAt`, so the app can show when the free cancel starts.
- If `cancellationFeePayer` is set → `invoiceSynced = false`, then `Invoice.createCancellation(ride)` creates the invoice for that payer. Otherwise `invoiceSynced = true`.
- If a driver was assigned → push `ride.cancelled` to the other party. If the ride was `Pending` → push `ride.closed` to the notified drivers.

**Admin force close** `POST /admin/rides/:id/close` (Manager, Content; FR-ADM-10): the way out for a ride that nobody else can move. Examples are a driver who lost their phone, was blocked or left after pickup.
- Allowed from **any active status**. One transaction: `Cancelled`, `active = false`, `closedAt`, `cancelledBy = admin` + audit (`actor = Admin`, `actorId` = admin ID).
- **No fee for anyone.** If the ride had reached `Ongoing`, its Ride invoice is **voided** with `Invoice.voidDraft(ride)` (`invoiceSynced = false` until that call succeeds). Otherwise `invoiceSynced = true`.
- **Void, not delete.** `createDraft` runs after the `Ongoing` commit, so it can still be in flight when the admin closes the ride. If the close deleted the Draft, a late `createDraft` could insert a Draft afterwards. A Draft can never be paid, so the passenger would be blocked for good (FR-RID-2). Instead, `voidDraft` **upserts** the `(rideId, Ride)` row with status `Void`: it turns an existing Draft into `Void`, or inserts a `Void` row (zero amounts) if none exists yet. A late `createDraft` (or `finalize`) then hits the unique `(rideId, type)` key and does nothing. `Void` is final and never counted as unpaid.
- Push `ride.cancelled` (`cancelledBy = admin`) to the passenger and to the driver, if any. If the ride was `Pending` → push `ride.closed` to the notified drivers.
- Logged at warn level.

**Rate** `POST /rides/:id/rate`: passenger only, `Completed → Rated`, sets `rateCar` and `rateDriver`. A driver's average rating is computed on read (an aggregate over their rated rides); nothing is stored on the profile.

**Sweep job** (the only background job): every **5 minutes**, Ride loads the rides with `invoiceSynced = false` (a partial index makes this cheap). There is no time window, so a long MySQL or process outage is repaired too. For each ride it calls the same idempotent method again, then sets `invoiceSynced = true`:
- `Completed` or `Rated` → `finalize`
- `Cancelled` with `cancellationFeePayer` set → `createCancellation`
- `Cancelled` by an admin → `voidDraft`

An existing invoice (or an existing `Void` row) makes each call a no-op. This repairs the only gap of the direct-call design: a failure or restart between the Mongo commit and the MySQL write. While that gap is open (at most about 5 minutes, and only after a failure), the passenger could request another ride without the unpaid-invoice block. That is accepted for v1. Each repair is logged at warn level.

---

## 6. Invoices and Payments (Invoice module)

### 6.1 Invoice

```mermaid
stateDiagram-v2
    [*] --> Draft: createDraft (ride started)
    [*] --> Pending: createCancellation
    Draft --> Paid: finalize, cash
    Draft --> Pending: finalize, online
    [*] --> Paid: finalize, cash, no Draft yet (createDraft failed)
    [*] --> Pending: finalize, online, no Draft yet (createDraft failed)
    [*] --> Void: voidDraft, no Draft yet (ride force-closed by an admin)
    Draft --> Void: voidDraft (ride force-closed by an admin)
    Pending --> Paid: payment succeeded
```

`createDraft` and `finalize` change only a `Draft` row (or insert one if none exists); they leave a `Void`, `Pending` or `Paid` row untouched. **`Paid` and `Void` are final.** `Void` is not unpaid (FR-RID-2), is excluded from report totals, and is never paid.

- `total = round2(acceptedPrice + extraWaitingMinute × extraWaitingMinutePrice)` (Cancellation: `total = fee`)
- `discount = round2(min(total × discountPercentage / 100, cappedDiscount))` (0 without a promotion; always 0 for Cancellation)
- `vat = round2((total − discount) × vatRate)`; `vatRate` comes from config and is **stored on the invoice**. It applies to both invoice types.
- `grandTotal = total − discount + vat`
- Amounts are frozen once the invoice leaves Draft.

**Money rule (one rule everywhere).** All money has 2 decimals. In MongoDB it is stored as `Number`, and in MySQL as `DECIMAL(10,2)`.
- Input: admin-entered prices, fees and `cappedDiscount`, and driver offers, must have at most 2 decimals, else `422`.
- Computed values go through `round2` (half up) or, for `minOffer`, `ceil2`. Both live in `packages/shared` and work in integer cents. They first round `x × 100` to 6 decimals, so float noise such as `12.3400000001` does not become `12.35`.
- Comparisons (`offer >= minOffer`, `capturedAmount = amount`) are made on the rounded values.

### 6.2 Payment transaction

```mermaid
stateDiagram-v2
    [*] --> Pending: startPayment
    Pending --> Paid: success webhook, amount ok, invoices Pending
    Pending --> Rejected: failure / expired / no session / captured but not applicable
    Rejected --> Paid: late success, invoices still Pending
    Rejected --> Refunded: captured but not applicable, refund ok
    Rejected --> Refunded: marked refunded by an accountant (manual refund)
```

One transaction per attempt. It links to its invoice(s) through `invoice_payment_transaction`, so failed attempts stay traceable (Report 2 N1). It succeeds or fails for **all** its invoices together (FR-INV-11).

### 6.3 Starting a payment
`POST /api/invoices/:id/pay` (passenger, FR-INV-8), `POST /api/invoices/settle {invoiceIds | all}` (driver, FR-INV-11), and the first attempt of an online ride all call `startPayment(profileId, invoiceIds)`:

1. MySQL transaction: `SELECT` the invoices `FOR UPDATE`. Each one must belong to the caller and be `Pending`, else `409`.
2. If an invoice is linked to a **Pending** transaction:
   - **Same invoice set, session still open** → return its `paymentUrl` (resume). Done.
   - **No session yet and the transaction is younger than 60 s** → `409 PAYMENT_STARTING`. The first request is still inside `createSession` (step 4), so the app retries after a moment. This stops a double click from opening two sessions.
   - **Session expired** (`sessionExpiresAt` has passed; there is no grace period) **or no session was created within 60 s** → leave the transaction and resolve the old attempt: ask `PaymentGateway.getStatus`. Paid → apply it as a success webhook (§6.4) and stop. Otherwise → `Rejected` (`expired`), call `expireSession` (best effort), and start again at step 1. No grace is needed: `getStatus` is authoritative once the session has expired, and a capture that still lands later arrives as a webhook and is handled by §6.4 (`Rejected → Paid`, or a refund).
   - **Different set, session still open** → `409` ("a payment for one of these invoices is in progress").
3. Insert a `Pending` transaction (`amount = Σ grandTotal`, `sessionExpiresAt = now + 30 min`) and its links, then commit.
4. Call `PaymentGateway.createSession(transactionId, amount, sessionExpiresAt)` **outside** the MySQL transaction, with a 30 s timeout (well under the 60 s of step 2). The `transactionId` is the client reference and the idempotency key. Save `gatewayReference` and `paymentUrl`, and return the URL. If the call fails → `Rejected` (`error`) and `502`.

Since a Pending (unpaid) invoice blocks the passenger, every abandoned attempt is resolved the next time they pay. No job is needed. A driver's abandoned attempt is resolved the same way when they settle again.

### 6.4 Webhook
`POST /api/payments/webhook`, no auth token:
1. `PaymentGateway.verifyWebhook` checks the signature (invalid → `401`). It returns `{ transactionId, kind: success | failure | expired, capturedAmount }`.
2. MySQL transaction: lock the transaction row.
   - **success**, status `Pending` or `Rejected`, `capturedAmount = amount`, and every linked invoice still `Pending` → transaction `Paid`; invoices `Paid` (`paidAt`). Push `payment.succeeded`.
   - **success** otherwise (wrong amount, or an invoice already paid by another attempt) → `Rejected` (`captured_not_applicable`). After commit, call `refund` with the `transactionId` as the **idempotency key**, so a repeated `success` webhook for the same transaction (which runs this branch again as a retry) can never refund twice. If it succeeds → `Refunded` (`refundedAt`) and push `payment.refunded`. If it fails → no push, error log for the accountant; the row is "refund owed".
   - **failure / expired** while `Pending` → `Rejected`. Push `payment.failed`.
   - Anything else (already `Paid` or `Refunded`, duplicate delivery) → no change.
3. Answer `200` only after the MySQL transaction commits, or when nothing had to change (no-op, duplicate). On any internal error (MySQL down, handler throws) answer `500`, so the provider retries. The handler is idempotent, so a retry is safe. A failed refund after the commit still gets `200`; it is logged and shown as "refund owed" in the admin report (FR-ADM-5).
4. **Clearing "refund owed".** After refunding by hand at the provider, an Accountant or Manager calls `POST /admin/payments/:id/mark-refunded`. It is allowed only for a "refund owed" row (`Rejected`, `capturedAmount` set, `refundedAt` null), else `409`. It sets `Refunded` and `refundedAt`, and is logged at warn level with the admin ID. No push is sent.

### 6.5 Payment provider requirements
Any provider with a **hosted checkout page** works if it supports: a client reference on the session, a session expiry, signed webhooks, a status query by session, and refunds. Stripe Checkout fits, for example; the choice is made at implementation time. Local development uses a **fake gateway** (a simple page that calls the webhook with success or failure).

---

## 7. Real-Time (SSE)

- **Endpoint:** `GET /api/events`, opened with a fetch-based SSE client (`@microsoft/fetch-event-source`) so the token goes in the `Authorization` header, not the URL.
- **Registry:** in memory, `Map<profileId, Set<connection>>`. `push` writes to every open connection of that profile. Admins have no SSE.
- **Heartbeat:** a `: ping` comment every 25 s. The client reconnects automatically (NFR-10).
- **Missed events are not replayed.** After every (re)connect the client **reloads its state over REST**:
  - Passenger: `GET /rides/active` (with offers), `GET /invoices?status=Pending`.
  - Driver: `GET /rides/requests` (Pending rides where the driver is in `notifiedDrivers`), `GET /rides/active`.

  This is why `notifiedDrivers` is stored on the ride.
- **Live tracking** (SRS §5.1) is **polling**, not SSE. While a ride is `WaitingDriver`, `DriverArrived` or `Ongoing`, `GET /rides/active` includes the driver's last position (`GEOPOS`). The passenger app polls it every 10 s.

| Event | To | Data |
|---|---|---|
| `ride.requested` | Notified drivers | rideId, pickup, dropoff, distanceMile, rideType, minOffer |
| `ride.no_drivers` | Passenger | rideId |
| `ride.offer` | Passenger | rideId, offerId, price, expiresAt, driver card |
| `ride.offer_withdrawn` | Passenger | rideId, offerId (the driver was accepted elsewhere or went offline) |
| `ride.assigned` | Chosen driver | rideId, pickup, dropoff, acceptedPrice, passenger card |
| `ride.closed` | Other notified drivers | rideId |
| `ride.driver_arrived`, `ride.started`, `ride.completed` | Passenger | rideId, status |
| `ride.cancelled` | The other party (both parties when an admin closes the ride) | rideId, cancelledBy |
| `payment.required` | Payer | transactionId, invoiceIds, amount, paymentUrl |
| `payment.succeeded`, `payment.failed`, `payment.refunded` | Payer | transactionId, invoiceIds (`payment.refunded` only after the provider confirms the refund) |

Cards contain a name, a picture and car details (for drivers), never mobile numbers.

---

## 8. Security

### 8.1 Authentication
- **JWT** (HS256), valid for 24 h, with no refresh token in v1.
  - Passenger / driver claims: `sub = userId`, `profileId`, `role = passenger | driver`, `aud = app`.
  - Admin claims: `sub = adminId`, `role`, `aud = admin`.
- Guards: `AppAuthGuard` (`aud = app`, optional role) and `AdminAuthGuard` + `@Roles(...)` (FR-ADM-7).
- **Admins are checked against the database, not the token.** `AdminAuthGuard` loads the admin by `sub` through a 60 s in-memory cache and checks `@Roles(...)` against the **stored** role; the token's `role` claim is only a hint for the Admin app's menus. A missing admin gets `401`. Updating or deleting an admin evicts their cache entry, so a removed or demoted admin loses their rights at once (one instance).
- **The last Manager is protected.** Deleting or demoting the last Manager answers `409 LAST_MANAGER`. Role changes and deletes of admins run one at a time behind an in-process lock (one instance), so two Managers cannot demote each other at the same moment and leave none.
- **Blocked users:** the app guard checks `isActive` through a 60 s in-memory cache. `block` evicts the cache entry, Admin removes a blocked driver from `drivers:geo` / `drivers:lastseen` (so they are not notified any more), and Admin closes the user's SSE streams. A blocked user is locked out at once, or within 60 s at most. A blocked driver's active ride is closed by an admin (§5.3).
- **Register** writes `Users` and the profile in **one Mongo transaction**. Before the unique check, `mobile` is normalised: digits only, with no leading `0`.
- **Ownership (NFR-6):** every query filters by the token's `profileId`, and every ride status change includes `passenger = me` or `driver = me` in its condition.

### 8.2 Forget password (FR-IDN-6)
1. `POST /auth/password/otp {country, mobile}`: at most 3 per mobile per hour. If the user exists, store the hashed 6-digit code in Redis (`otp:<userId>`, TTL 5 min, attempts 0) and send it through `SmsGateway`. Always answer `202`.
2. `POST /auth/password/otp/verify {country, mobile, code}`: at most 5 attempts per code; the code is deleted after the 5th. Wrong code, no code and unknown mobile all get the **same** `400`. On success, delete the code and return a random `resetToken` (Redis, TTL 10 min, single use).
3. `POST /auth/password/reset {resetToken, newPassword}`: consume the token and store the new bcrypt hash. Existing tokens stay valid until they expire (accepted for v1).

### 8.3 Other rules
- Rate limits (`@nestjs/throttler`, in memory): login 10 per minute per IP, OTP request as above.
- CORS: only the three app origins.
- Public endpoints (no token): register, login, admin login, the forget-password steps, the payment webhook (authenticated by its signature only) and `GET /health`.
- The fake SMS gateway writes the OTP to the log. The backend **refuses to start** with the fake gateway when `NODE_ENV=production`.
- Secrets (JWT key, DB passwords, Maps server key, payment keys) come from environment variables, never from the repo. The Maps **browser** key is restricted to the app origins.

---

## 9. API Endpoints

All paths are under `/api`. Errors use `{ "code": "RIDE_NOT_PENDING", "message": "..." }`: `400`/`422` for invalid input, `401`/`403` for auth, `404`, `409` for state conflicts. Lists take `?page=&limit=` (default 20, max 100).

| Area | Endpoints |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `POST /auth/password/otp`, `POST /auth/password/otp/verify`, `POST /auth/password/reset`, `POST /admin/auth/login` |
| Profile | `GET /me/profile`, `PATCH /me/profile` |
| Lookups | `GET /lookups/countries`, `/lookups/ride-types`, `/lookups/car-types`, `/lookups/car-makes` (active entries only) |
| Driver | `POST /driver/online`, `PUT /driver/location`, `POST /driver/offline` |
| Ride | `POST /rides`, `GET /rides/active`, `GET /rides`, `GET /rides/:id`, `GET /rides/requests` (driver), `POST /rides/:id/offers` (driver), `GET /rides/:id/offers` (passenger), `POST /rides/:id/offers/:offerId/accept`, `POST /rides/:id/arrived`, `/start`, `/dropoff`, `/complete` (driver), `POST /rides/:id/cancel`, `POST /rides/:id/rate` |
| Invoice | `GET /invoices`, `GET /invoices/:id`, `POST /invoices/:id/pay` (passenger), `POST /invoices/settle` (driver), `POST /payments/webhook` |
| Realtime | `GET /events` |
| Admin | `/admin/lookups/:type` (CRUD; delete is soft), `/admin/promotions` (CRUD), `/admin/admins` (CRUD), `GET /admin/users`, `POST /admin/users/:id/block`, `POST /admin/users/:id/unblock`, `PATCH /admin/profiles/:id/level`, `GET /admin/rides`, `GET /admin/rides/:id`, `POST /admin/rides/:id/close`, `GET /admin/reports/invoices` (with a "refund owed" filter: `Rejected`, `capturedAmount` set, `refundedAt` null), `POST /admin/payments/:id/mark-refunded` (Accountant, Manager) |

Request and response shapes are written as NestJS DTOs and published with `@nestjs/swagger` at `/api/docs`. The code is the contract; there is no separate spec to keep in sync.

---

## 10. Deployment, Code Layout, Logging

**Deployment.** There is one `docker-compose.yml` with `nginx`, `api`, `mongo` (single-node replica set, initialised by a one-shot `mongo-init` service), `mysql` and `redis`. The same file runs locally and on a single production host; each environment has its own `.env`. Daily `mongodump` and `mysqldump` backups go off the host.

**Seed.** On every start the backend runs an idempotent seed (upserts, so a second run changes nothing). It creates the first `Manager` admin from `SEED_ADMIN_USERNAME` / `SEED_ADMIN_PASSWORD` if no admin exists, and a default `ProfileLevel` if none exists. Profile types are a fixed enum (`passenger`, `driver`), not an editable lookup. The default level cannot be deactivated; to change it, mark another level as the default. CI (GitHub Actions) runs lint, type-check, tests and builds the images on every pull request.

**Code layout.** A pnpm workspace:
```
apps/
  api/            NestJS: src/modules/{account,ride,invoice,admin,lookup,promotion,realtime}
                         src/integrations/{maps,payment,sms}, src/common
  passenger/      React (Vite)
  driver/         React (Vite)
  admin/          React (Vite)
packages/
  shared/         enums, DTO types, SSE event types used by api and the apps
```
A module imports another module only through that module's exported service, never its Mongoose models or TypeORM entities.

**Logging.** Structured JSON logs (`nestjs-pino`) with a request ID on every line, and `rideId` / `invoiceId` where relevant. These are logged at warn/error level:
- invoice calls that failed after a ride commit
- repairs made by the sweep
- rejected webhooks, and webhooks answered `500`
- refund failures
- rides force-closed by an admin

`GET /api/health` is used by the restart policy and by uptime checks.

---

## 11. When to Grow

This design changes when one of these becomes true. At that point, take the matching part from `feat/fix-arch`:

| Trigger | Take from `feat/fix-arch` |
|---|---|
| A second backend instance is needed | SSE fan-out and replay buffer through Redis; Redis locks for the sweep; throttling and the `isActive` cache moved to Redis. |
| Invoice gets its own team or service | Transactional outbox + Redis Streams + inbox. |
| Payments become high volume | Periodic payment status-check and refund-retry job. |
| Auditors ask for full payment history | `payment_status_audit` table. |
