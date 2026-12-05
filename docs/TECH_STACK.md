# Tech stack

1. Nest JS + TypeScript, Node.js 22 LTS [one modular-monolith instance, see [Architecture](ARCHITECTURE.md)]
    - `@nestjs/schedule` (sweep job), `@nestjs/throttler` (rate limits), `@nestjs/swagger` (API docs), `nestjs-pino` (logs), JWT, bcrypt
2. Redis [For lookup cache, driver GEO index + last-seen, OTP and reset tokens; nothing that cannot be lost]
3. Mongo [For documents based entities; single-node replica set for transactions; Mongoose]
4. MySQL [For tables based entities; TypeORM]
5. React JS + Vite [Admin portal, Passenger app, Driver app; `@microsoft/fetch-event-source` for SSE]
6. Google maps [route distance on the server, maps and place search in the apps]
7. Payment provider with hosted checkout (e.g. Stripe Checkout; fake gateway for local development)
8. SMS gateway interface [fake implementation that logs the message in v1]
9. Docker Compose, nginx, pnpm workspaces, GitHub Actions
