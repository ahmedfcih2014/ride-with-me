# Tech stack

1. Nest JS [modular monolith; one image run as `api` and `worker` roles, see ARCHITECTURE.md §7]
2. Redis [For cache, driver GEO index, and Streams (consumer groups) for internal events; AOF persistence on]
3. Mongo [For documents based entities]
4. MySQL [For tables based entities]
5. React JS [Admin portal, Passenger app, Driver app]
6. Google maps