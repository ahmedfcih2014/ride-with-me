# Tech stack

1. Nest JS
    - Socket IO, real time communication when bidirectional needed
    - SSE, server send updates to clients, e.g.
        1. driver updates to passenger
        2. ride request offered prices
        3. ride state changed
        4. notifications
        5. etc...
    - Events (PUB/SUB), between modules & redis
        1. On ride create to draft invoice
        2. On ride arrived to start payment if ridepaid online
        3. to be continued
    - APIs
        1. Admin portal:
            - CRUD for lookups + Caching (Will read through cache)
            - Reporting for payment & invoices (Accountant management)
            - Users management (block and unblock)
            - Ride management
        2. User
            - Identity [Login/Register/Forget-Password]
            - Profile [Get/Update]
        3. Ride
            - Request
            - Follow rides state machine
2. Redis [For cash and pub/sub pattern]
3. Mongo [For documents based entities]
4. MySQL [For tables based entities]
5. React JS [Admin portal, Passenger app, Driver app]
6. Google maps