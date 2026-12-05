# ADR-0016: SMS Through a Gateway Interface, Log-Only Fake in v1

| Item | Value |
|---|---|
| Status | Accepted |
| Date | 2026-12-01 (`26fa7b2`, OI-6) |
| Related | FR-IDN-6, [§2.2](../02-backend-modules.md#22-module-ownership), [§3.6](../03-main-flows.md#36-forget-password-otp) |

## Context
Forget-password needs an OTP sent to the user's mobile. Choosing and contracting an SMS provider is out of scope for v1, but the flow must work end to end.

## Decision
Identity sends OTPs through an `SmsGateway.send(mobile, message)` interface in the Gateways module. v1 binds a **fake** implementation that writes the message to the application log. A real provider replaces it by configuration, with no change in Identity.

## Alternatives Considered
| Option | Why not |
|---|---|
| Integrate a real provider now | Cost and contract work not justified for v1. |
| Show the OTP in the API response | Defeats the purpose of verifying the mobile number, even in testing. |

## Consequences
- **Good:** the full OTP flow (rate limits, attempts, reset token) is built and testable now.
- **Bad:** OTPs in logs are sensitive: log access must be restricted and the fake must be **disabled in production** (A15). The real provider's latency and failures are untested until it is added.
