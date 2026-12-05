# SSE, server send updates to clients:
Served by the Realtime module, in memory (one backend instance). After a reconnect the app reloads its state over REST. See [Architecture §7](ARCHITECTURE.md#7-real-time-sse).

1. On passenger request a ride, send event to nearest drivers (or tell the passenger no driver is nearby)
2. On driver offer a ride price, send offers to passenger
3. On passenger accept an offer, notify the chosen driver and close the ride for the other notified drivers
4. On driver arrived to pickup or start/complete the ride notify passenger
5. On ride cancelled, notify the other party
6. On online payment needed/succeeded/failed/refunded, notify the payer

# Ride → Invoice (in-process calls)
No message bus: Ride calls Invoice right after its own database commit. Every call is idempotent, and a sweep job every 5 minutes repeats any call that failed. See [Architecture §5](ARCHITECTURE.md#5-ride-flows).

1. On ride started -> draft invoice
2. On ride completed -> finalize invoice (cash: Paid), start payment if ride paid online
3. On ride cancelled after driver assigned -> unpaid cancellation invoice for whoever cancelled

# APIs
Full list with paths: [Architecture §9](ARCHITECTURE.md#9-api-endpoints).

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
2. Account
    - Login
    - Admin login
    - Register
    - Forget-Password (OTP via fake SMS gateway that logs the OTP)
        1. Request OTP
        2. Verify OTP -> reset token
        3. Reset password with the reset token
    - Profile, passenger/driver: Get, Update
3. Lookups (read only for the apps)
    - List countries, ride types, car types, car makes
4. Ride
    - My Rides (list & details)
    - Request Ride
    - Current active ride (includes the driver's position for live tracking)
    - Driver: open ride requests sent to me
    - Driver: submit offer on a pending ride
    - Passenger: list offers & accept one
    - Driver: arrived at pickup / start ride / arrived at drop-off / complete ride
    - Cancel ride (passenger or driver)
    - Passenger: rate ride
5. Driver (part of the Ride module)
    - Go online (with first location)
    - Update my current location (every 10 s)
    - Go offline
6. Invoices (Payment)
    - My Invoices (list & details)
    - Pay invoice online if there any one not paid, one by one (asking again resumes the open payment link)
    - Driver: settle cancellation invoice(s) online: one, several or all unpaid in a single payment (unpaid invoices never block the driver)
    - Payment gateway webhook
7. Realtime
    - Subscribe to SSE

Hints [business rules/logic]:
- Nearest driver
    1. Driver should be online and seen in the last 60 s
    2. Should be not on an active ride
    3. Should be within range: 3 miles
- Driver go offline
    1. Should be not on an active ride (open offers are withdrawn)
- Request a ride
    1. Passenger not blocked
    2. Passenger not on an active ride
    3. Passenger hasn't any unpaid invoice
- Offer
    1. Ride still pending, driver was notified of it, price >= minimum
- Accept an offer
    1. Offer not expired, ride still pending, driver still online and not on another active ride
- Invoice for cash ride should be completed on complete the ride
