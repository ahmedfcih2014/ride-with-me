# SSE, server send updates to clients:

1. On passenger request a ride, send event to nearest drivers
2. On driver offer a ride price, send offers to passenger
3. On driver arrived to pickup or start/complete the ride notify passenger

# Events (PUB/SUB)

1. On ride started -> draft invoice
2. On ride completed -> start payment if ride paid online
3. On ride cancelled after driver assigned -> unpaid cancellation invoice for whoever cancelled

# APIs

1. Admin:
    - CRUD for lookups + Caching (Will read through cache)
    - Reporting for payment & invoices (Accountant management)
    - Users management (view + block/unblock)
        1. Passengers
        2. Drivers
    - Ride management (view)
    - CRUD for admins
    - Upgrade/downgrade profile level (Manager, Accountant)
    - CRUD for promotions (Manager, Accountant)
2. Identity
    - Login
    - Register
    - Forget-Password (OTP via fake SMS gateway that logs the OTP)
3. Profile, passenger/driver
    - Get
    - Update
4. Ride
    - My Rides (list & details)
    - Request Ride
    - Current active ride
5. Driver
    - Update my current location
    - Go offline/online
    - My cancellation invoices (list & details)
    - Settle invoice(s) online: one, several or all unpaid in a single payment (unpaid invoices never block the driver)
6. Invoices (Payment)
    - My Invoices (list & details)
    - Paid invoice online if there any one not paid, one by one

Hints [business rules/logic]:
- Nesrest driver
    1. Driver should be online
    2. Should be not on an active ride
    3. Should be within range: 3 miles
- Driver go offline
    1. Should be not on an active ride
- Request a ride
    1. Passenger not blocked
    2. Passenger not on an active ride
    3. Passenger hasn't any unpaid invoice
- Invoice for cash ride should be completed on complete the ride