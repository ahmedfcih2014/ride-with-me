# SSE, server send updates to clients:
Served by the shared **Realtime** sub-module; other modules push through it (see [ARCHITECTURE.md §1](ARCHITECTURE.md#1-backend-modules)).

1. On passenger request a ride, send event to nearest drivers
2. On driver offer a ride price, send offers to passenger
3. On driver arrived to pickup or start/complete the ride notify passenger

# Events (PUB/SUB)
All published by **Ride**.

1. On ride assigned (offer accepted) -> Driver: mark driver busy
2. On ride started -> Invoice: draft invoice
3. On ride completed -> Invoice: finalize invoice, start payment if ride paid online; Driver: mark driver free
4. On ride cancelled after driver assigned -> Invoice: unpaid cancellation invoice for whoever cancelled; Driver: mark driver free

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
3. Profile, passenger/driver
    - Get
    - Update
4. Lookup (read only for the apps)
    - List countries, ride types, car types, car makes
5. Ride (incl. ride offers and ride status audit)
    - My Rides (list & details)
    - Request Ride (uses Promotion for the code, Lookup for the ride type, Driver for nearest drivers, Invoice for the unpaid check)
    - Current active ride
6. Driver
    - Update my current location
    - Go offline/online
7. Invoices (Payment)
    - My Invoices (list & details)
    - Pay invoice online if there any one not paid, one by one
    - Driver: my cancellation invoices (list & details)
    - Driver: settle invoice(s) online: one, several or all unpaid in a single payment (unpaid invoices never block the driver)
8. Realtime
    - Subscribe to SSE

Hints [business rules/logic]:
- Nearest driver (Driver module: Redis GEO + busy set)
    1. Driver should be online
    2. Should be not on an active ride (not in the busy set)
    3. Should be within range: 3 miles
- Driver go offline
    1. Should be not on an active ride (not in the busy set)
- Request a ride
    1. Passenger not blocked
    2. Passenger not on an active ride
    3. Passenger hasn't any unpaid invoice (Invoice `hasUnpaidInvoices`)
- Invoice for cash ride should be completed on complete the ride
