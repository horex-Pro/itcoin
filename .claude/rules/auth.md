---
paths:
  - "backend/src/auth/**"
  - "backend/src/users/**"
  - "backend/src/mail/**"
  - "frontend/src/lib/**"
---

# Auth (docs/04 §4.2, docs/07)

- httpOnly cookies: access token 15 min; refresh token 30 days, rotating, cookie path `/api/v1/auth`. Refresh replaces the stored hash.
- OTP: 6 digits, 10 min, 5 wrong tries, resend ≥ 60 s apart and ≤ 5 per hour. In development the code is also printed in the backend log.
- Never weaken cookie flags, guards or throttler limits (07 §8) to make something pass.
- Frontend: on `TOKEN_EXPIRED`, `apiFetch` makes **one shared in-flight refresh** and retries once. If refresh fails, clear cached user data and go to `/login`.
