# SSE, server send updates to clients:
Served by the shared **Realtime** sub-module; other modules push through it (see [ARCHITECTURE.md §1](ARCHITECTURE.md#1-backend-modules)). Flows: [ARCHITECTURE.md §2](ARCHITECTURE.md#2-main-flows).

1. On passenger request a ride, send event to nearest drivers (or tell the passenger no driver is nearby)
2. On driver offer a ride price, send offers to passenger
3. On passenger accept an offer, notify the assigned driver and close the ride for the other offering drivers
4. On driver arrived to pickup or start/complete the ride notify passenger
5. On ride cancelled, notify the other party
6. On online payment needed/succeeded/failed/refunded, notify the payer (payment link + result)

# Events (outbox + Redis Streams)
All published by **Ride**, consumed by **Invoice**, delivered at least once and handled idempotently. Catalog: [ARCHITECTURE.md §3](ARCHITECTURE.md#3-event-catalog-and-delivery-guarantees).

1. On ride started -> draft invoice
2. On ride completed -> finalize invoice, start payment if ride paid online
3. On ride cancelled after driver assigned -> unpaid cancellation invoice for whoever cancelled

Driver busy/free is not an event: Ride calls Driver `reserve` on accept and `release` on complete/cancel.

# APIs
Grouped by the backend module that serves them.

1. Admin (endpoints only; data is owned by the modules it calls)
    - CRUD for lookups + Caching (Will read through cache) -> Lookup
    - CRUD for promotions (Manager, Accountant) -> Promotion
    - CRUD for admins -> Identity
    - Users management (view + block/unblock) -> Identity, Profile
        1. Passengers
        2. Drivers
    - Upgrade/downgrade profile level (Manager, Accountant) -> Profile
    - Ride management (view) -> Ride
    - Reporting for payment & invoices (Accountant management) -> Invoice
2. Identity
    - Login
    - Admin login
    - Register (creates the passenger/driver profile through Profile)
    - Forget-Password (OTP owned by Identity, sent through the SMS gateway in Gateways; v1 fake gateway logs the OTP)
        1. Request OTP
        2. Verify OTP -> reset token
        3. Reset password with the reset token
3. Profile, passenger/driver
    - Get
    - Update
4. Lookup (read only for the apps)
    - List countries, ride types, car types, car makes
5. Ride (incl. ride offers and ride status audit)
    - My Rides (list & details)
    - Request Ride (uses Identity for the blocked check, Promotion for the code, Lookup for the ride type, Driver for nearest drivers, Invoice for the unpaid check)
    - Current active ride
    - Driver: submit offer on a pending ride
    - Passenger: list offers & accept one
    - Driver: arrived at pickup / start ride / arrived at drop-off / complete ride
    - Cancel ride (passenger or driver)
    - Passenger: rate ride
6. Driver
    - Go online (with first location)
    - Update my current location (every 10 s while online)
    - Go offline
7. Invoices (Payment)
    - My Invoices (list & details)
    - Pay invoice online if there any one not paid, one by one (asking again for the same invoice resumes the open payment link)
    - Driver: my cancellation invoices (list & details)
    - Driver: settle invoice(s) online: one, several or all unpaid in a single payment (unpaid invoices never block the driver)
    - Payment gateway webhook
8. Realtime
    - Subscribe to SSE (resume with `Last-Event-ID`; see [ARCHITECTURE.md §5](ARCHITECTURE.md#5-real-time-delivery-sse-at-scale))

Hints [business rules/logic]:
- Nearest driver (Driver module: Redis GEO + last-seen + busy set)
    1. Driver should be online
    2. Should be not on an active ride (not in the busy set)
    3. Should be within range: 3 miles
    4. Should have sent a location in the last 60 s
- Driver go offline
    1. Should be not on an active ride (not in the busy set)
- Request a ride
    1. Passenger not blocked
    2. Passenger not on an active ride
    3. Passenger hasn't any unpaid invoice (Invoice `hasUnpaidInvoices`)
- Accept an offer
    1. Offer not expired
    2. Ride still pending
    3. Driver still online and not busy (Driver `reserve`)
- Invoice for cash ride should be completed on complete the ride
