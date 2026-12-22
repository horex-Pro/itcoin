# itcoin: Functional Requirements

Every MVP feature below follows the same 20 fields. Rules cite the decision log (D-xxx) and the assumptions in `01-product-requirements.md` §8 (A-xx). Endpoints and error codes are exactly those in `06-api-specification.md`. Collections and fields are those in `05-database-design.md`. Where this file had to fill a gap that no other document covers, the text says **"Assumption (owner review)"**. The agent builds those as written until the owner says otherwise.

Project setup (repository, local MongoDB connection, skeletons, Swagger, error envelope) is task T-01 (0.50 h) and belongs to no single feature. Test tasks T-16 to T-18 and the buffer T-20 are shared by all features.

## Feature index

| ID | Name | Main tasks | Effort (h) |
|---|---|---|---|
| AUTH-001 | Registration | T-02, T-11 | 0.20 backend |
| AUTH-002 | Email verification and OTP resend | T-02, T-11 | 0.25 backend |
| AUTH-003 | Login | T-03, T-11 | 0.15 backend |
| AUTH-004 | Session refresh | T-03, T-10 | 0.15 backend |
| AUTH-005 | Logout | T-03, T-10 | 0.05 backend |
| AUTH-006 | Roles, guards and admin seed | T-03 | 0.15 backend |
| ASSET-001 | Asset catalogue | T-04 | 0.15 |
| PRICE-001 | Price ingestion | T-04 | 0.45 |
| PRICE-002 | Price calculation, staleness and public price board | T-04 | 0.40 |
| PRICE-003 | Price charts | T-05, T-12 | 0.50 backend |
| WALLET-001 | Balances and ledger | T-06 | 0.60 |
| WALLET-002 | Toman deposit via mock gateway | T-07, T-14 | 0.60 backend |
| WALLET-003 | Transaction history | T-08, T-14 | 0.15 backend |
| TRADE-001 | Buy (includes the shared trade core) | T-08, T-13 | 0.35 backend |
| TRADE-002 | Sell | T-08, T-13 | 0.15 backend |
| CONVERSION-001 | Convert | T-08, T-13 | 0.25 backend |
| ADMIN-001 | User management | T-09, T-15 | 0.20 backend |
| ADMIN-002 | Toman top-up | T-09, T-15 | 0.15 backend |
| ADMIN-003 | Asset enable/disable | T-09, T-15 | 0.08 backend |
| ADMIN-004 | All-transactions monitoring | T-09, T-15 | 0.12 backend |
| ADMIN-005 | Audit recording | T-09 | 0.05 backend |
| UI-001 | Design system, themes and layout | T-10 | 0.80 |
| UI-002 | Public pages | T-11 | 0.70 |
| UI-003 | User pages | T-12, T-13, T-14 | 1.60 |
| UI-004 | Admin pages | T-15 | 0.55 |
| UI-005 | Number and date formatting | T-10 | 0.20 |

---

## Authentication

### AUTH-001 — Registration

1. **Feature ID:** AUTH-001
2. **Feature name:** Registration
3. **Business objective:** Let a visitor create a USER account tied to an email they control, so every wallet belongs to a verified person (D-030).
4. **Description:** The visitor submits a username, email and password. The backend validates them, creates the user with status PENDING_VERIFICATION, hashes the password with bcrypt, creates a 6-digit OTP and emails it (rules in AUTH-002).
5. **User stories:**
   - As a visitor, I want to sign up with a username, email and password so that I can use itcoin.
   - As a visitor, I want a clear message when my email or username is already taken.
6. **Actors and permissions:** Visitor (public endpoint). The created role is always USER. No request can create an ADMIN (D-035).
7. **Preconditions:** Not logged in (the frontend sends logged-in users from `/register` to their home page). SMTP configured, or development/test mode active (D-024, D-090).
8. **Functional requirements:**
   - FR-1 `POST /auth/register` accepts `{username, email, password}`.
   - FR-2 Email is trimmed and lowercased. `usernameLower` stores the lowercase username.
   - FR-3 A duplicate email or username (case-insensitive, including BLOCKED and DELETED accounts, D-057) is rejected with `EMAIL_TAKEN` / `USERNAME_TAKEN`.
   - FR-4 The user is created with role USER, status PENDING_VERIFICATION, `emailVerifiedAt` null and a bcrypt `passwordHash` (cost 12, set by env; lower only in tests).
   - FR-5 An OTP is created and emailed as in AUTH-002 FR-8.
   - FR-6 The response is 201 `{userId, email}`. The frontend opens `/verify?email=<email>`.
   - FR-7 Assumption (owner review): if sending the email fails, the user is still created and the response is still 201. The error is logged, and the verify page's "resend code" button lets the user try again.
9. **Business rules:** Username 3–20 chars `[A-Za-z0-9_]`, unique case-insensitive. Email unique case-insensitive (D-034). Password ≥ 8 chars with at least one letter and one digit (D-031). Unverified users cannot log in (D-030). No public admin sign-up (D-035).
10. **Input validation:** `username` matches `^[A-Za-z0-9_]{3,20}$`. `email` is a valid address, ≤ 254 chars. `password` is 8–72 chars with ≥ 1 letter and ≥ 1 digit. Assumption (owner review): maximum 72 characters, because bcrypt ignores bytes after 72. Unknown fields → `VALIDATION_ERROR`.
11. **Success scenarios:** A new visitor submits valid data → 201 → the email with the code arrives → the user is PENDING_VERIFICATION.
12. **Failure scenarios:** `VALIDATION_ERROR` (field list), `EMAIL_TAKEN`, `USERNAME_TAKEN`, `RATE_LIMITED`.
13. **Edge cases:** The same email in different letter case → `EMAIL_TAKEN`. A username that differs only in case → `USERNAME_TAKEN`. Two simultaneous identical submissions → the unique index makes the second fail with `EMAIL_TAKEN`. Re-registering an unverified email → `EMAIL_TAKEN`; the verify page offers a resend.
14. **Security requirements:** The password is never logged or returned. bcrypt hash only (NFR-SEC-01). Throttled (07 §8). Revealing that an email is taken is accepted for the MVP.
15. **API dependencies:** `POST /auth/register`.
16. **Database dependencies:** `users`, `email_otps`.
17. **Acceptance criteria:**
   - AC-1 A valid request → 201, and the `users` document has status `PENDING_VERIFICATION`, role `USER` and a `passwordHash` starting with `$2`.
   - AC-2 The stored email is lowercase.
   - AC-3 Registering `A@X.com` after `a@x.com` → 409 `EMAIL_TAKEN`.
   - AC-4 Password `abcdefgh` → 400 `VALIDATION_ERROR` naming `password`.
   - AC-5 Exactly one email with a 6-digit code reaches the test inbox.
   - AC-6 A body containing `role` → 400 `VALIDATION_ERROR`.
18. **Testing requirements:** Unit: DTO validation rules. Integration: success, both duplicate cases, validation errors, OTP created and email captured in the test inbox. E2E: sign-up flow (D-087, flow 1).
19. **Dependencies on other features:** AUTH-002, UI-002, UI-005 (digit conversion in inputs).
20. **Estimated implementation effort:** ≈ 0.20 h backend (part of T-02). The page is in T-11. Tests are in T-16, T-17 and T-18.

### AUTH-002 — Email verification and OTP resend

1. **Feature ID:** AUTH-002
2. **Feature name:** Email verification and OTP resend
3. **Business objective:** Prove the user owns the email before allowing login (D-030).
4. **Description:** The user enters the 6-digit code from the email. Codes expire after 10 minutes and are cancelled after 5 wrong attempts. A new code can be requested at most once per 60 seconds and 5 times per hour (D-029).
5. **User stories:**
   - As a new user, I want to enter the code from my email so that my account becomes active.
   - As a new user, I want to request a new code if mine expired or never arrived.
6. **Actors and permissions:** Visitor with a PENDING_VERIFICATION account (public endpoints).
7. **Preconditions:** An account exists (AUTH-001).
8. **Functional requirements:**
   - FR-1 `POST /auth/verify-email {email, code}` looks up the user by lowercase email. An unknown email → `NOT_FOUND`. Assumption (owner review): BLOCKED and DELETED accounts → `NOT_FOUND`; an already-ACTIVE account → 200 `{verified: true}` with no change.
   - FR-2 Only the user's newest unconsumed OTP is checked. Creating a new OTP sets `consumedAt` on older unconsumed ones.
   - FR-3 The code's SHA-256 is compared with `codeHash` in constant time. On a match: `consumedAt` = now, user status ACTIVE, `emailVerifiedAt` = now → 200 `{verified: true}`.
   - FR-4 On a mismatch: `failedAttempts` + 1 → 400 `OTP_INVALID` with `details.attemptsLeft` = 5 − failedAttempts. The 5th wrong attempt also cancels the code (`consumedAt` set), and from then on → `OTP_EXPIRED`.
   - FR-5 A code older than 10 minutes, or no usable code → 400 `OTP_EXPIRED`.
   - FR-6 `POST /auth/otp/resend {email}` → 200 `{sent: true}` for unknown, ACTIVE, BLOCKED or DELETED emails, with no email sent. For a PENDING_VERIFICATION user, the limits below apply first.
   - FR-7 Resend limits: < 60 s since the newest OTP's `createdAt` → 429 `OTP_RESEND_TOO_SOON` with `retryAfterSeconds`. Already 5 OTPs created in the last hour (the registration code counts) → 429 `OTP_RESEND_LIMIT`. Otherwise create a new OTP and send it.
   - FR-8 OTP creation: a cryptographically random 6-digit code (leading zeros allowed), stored as SHA-256, expiring after 10 minutes. The email has a Persian subject and body with the code and its 10-minute validity. Development mode also writes the code to the server log (D-024). Test mode puts the email in the in-memory inbox (D-090).
   - FR-9 Frontend `/verify`: a 6-digit input (Persian digits converted, UI-005) and a resend button with a 60-second countdown. On success → `/login` with a success toast (A-04).
9. **Business rules:** D-029, D-030, D-024, D-090, A-04.
10. **Input validation:** `email` is a valid address. `code` matches `^[0-9]{6}$` on the server; the client converts Persian digits first.
11. **Success scenarios:** The correct code within 10 minutes → account ACTIVE → the user can log in.
12. **Failure scenarios:** `OTP_INVALID` (with `attemptsLeft`), `OTP_EXPIRED`, `NOT_FOUND`, `OTP_RESEND_TOO_SOON`, `OTP_RESEND_LIMIT`, `RATE_LIMITED`, `VALIDATION_ERROR`.
13. **Edge cases:** Entering a code replaced by a resend → `OTP_INVALID` (counts as an attempt on the newest code). A resend at exactly 60 s is allowed. Verifying in two tabs: the second finds the account ACTIVE → 200. Server time decides expiry.
14. **Security requirements:** Codes stored only as hashes and never returned by the API. Constant-time comparison. Throttled (07 §8). The only code in logs is the development-mode line (NFR-OBS-02).
15. **API dependencies:** `POST /auth/verify-email`, `POST /auth/otp/resend`.
16. **Database dependencies:** `email_otps`, `users`.
17. **Acceptance criteria:**
   - AC-1 The correct code 9:59 after creation → 200 and status `ACTIVE`.
   - AC-2 The correct code 10:01 after creation → 400 `OTP_EXPIRED`.
   - AC-3 4 wrong codes → the 4th response has `attemptsLeft: 1`. The 5th wrong code → `attemptsLeft: 0`. The correct code afterwards → `OTP_EXPIRED`.
   - AC-4 A resend 30 s after the previous code → 429 `OTP_RESEND_TOO_SOON` with `retryAfterSeconds` between 1 and 30.
   - AC-5 A 6th code requested within one hour → 429 `OTP_RESEND_LIMIT`.
   - AC-6 A resend for an unknown email → 200 and the test inbox stays empty.
   - AC-7 After a resend, the previous code → `OTP_INVALID`.
18. **Testing requirements:** Unit: the OTP service with a controllable clock (expiry, attempts, resend limits). Integration: both endpoints, every error code. E2E: flow 1 reads the code from the test inbox.
19. **Dependencies on other features:** AUTH-001, UI-002.
20. **Estimated implementation effort:** ≈ 0.25 h backend (part of T-02), including the mail module. The page is in T-11.

### AUTH-003 — Login

1. **Feature ID:** AUTH-003
2. **Feature name:** Login
3. **Business objective:** Give verified users and admins a secure session using httpOnly cookies (D-026).
4. **Description:** Email and password are checked. A session is created with a 30-day refresh token (A-12) and a 15-minute access token (D-025), both set as httpOnly cookies.
5. **User stories:**
   - As a user, I want to log in with my email and password so that I reach my dashboard.
   - As an unverified user, I want to be told to verify my email and be offered a new code.
   - As an admin, I want to land on the admin panel after logging in.
6. **Actors and permissions:** Visitor with an ACTIVE USER or ADMIN account (public endpoint).
7. **Preconditions:** The account exists. For success, it is ACTIVE.
8. **Functional requirements:**
   - FR-1 `POST /auth/login {email, password}`. The email is lowercased.
   - FR-2 An unknown email, wrong password or DELETED account → 401 `INVALID_CREDENTIALS`, with an identical message each time. bcrypt compare runs against a fixed dummy hash when the user is not found, so response times are similar.
   - FR-3 Correct password + PENDING_VERIFICATION → 403 `EMAIL_NOT_VERIFIED`. The frontend shows "verify your email" with a resend button. Correct password + BLOCKED → 403 `ACCOUNT_BLOCKED`.
   - FR-4 Session: a random 32-byte refresh token (base64url). `sessions` stores its SHA-256 with `expiresAt` = now + 30 days (A-12) and the first 200 chars of the user agent.
   - FR-5 Access token: HS256 JWT with claims `{sub, role, sid}`, expiring after 15 minutes.
   - FR-6 Cookies: `access_token` (HttpOnly, SameSite=Lax, Path=/, Max-Age 900). `refresh_token` (HttpOnly, SameSite=Lax, Path=/api/v1/auth, Max-Age = seconds until `expiresAt`). Secure is off on http://localhost. Response 200 `{user}`. No token appears in the body.
   - FR-7 The frontend sends USER to `/dashboard` and ADMIN to `/admin` (A-11).
   - FR-8 Several sessions per account are allowed (D-028).
9. **Business rules:** D-025, D-026, D-028, D-030, D-032. No per-email lockout (D-088); the throttler is the only brute-force control.
10. **Input validation:** `email` is a valid address. `password` is a non-empty string ≤ 72 chars. The password policy is not checked at login.
11. **Success scenarios:** Valid credentials → 200, cookies set → redirect to the role's home page.
12. **Failure scenarios:** `INVALID_CREDENTIALS`, `EMAIL_NOT_VERIFIED`, `ACCOUNT_BLOCKED`, `RATE_LIMITED`, `VALIDATION_ERROR`.
13. **Edge cases:** Logging in while already logged in → a new session; the old one stays valid. An uppercase email works. A blocked user with the right password → `ACCOUNT_BLOCKED`. A deleted user → `INVALID_CREDENTIALS`.
14. **Security requirements:** Generic credential errors. httpOnly cookies only (NFR-SEC-03). Refresh token stored hashed (NFR-SEC-02). Throttled (07 §8). Accepted risk: no lockout (D-088).
15. **API dependencies:** `POST /auth/login`, `GET /auth/me`.
16. **Database dependencies:** `users`, `sessions`.
17. **Acceptance criteria:**
   - AC-1 Valid login → 200 with two `Set-Cookie` headers, both HttpOnly and SameSite=Lax. The refresh cookie's Path is `/api/v1/auth`.
   - AC-2 The access token's `exp − iat` = 900.
   - AC-3 A `sessions` document exists whose `refreshTokenHash` ≠ the raw cookie value.
   - AC-4 A wrong password and an unknown email give identical status, code and message.
   - AC-5 Unverified → 403 `EMAIL_NOT_VERIFIED`. Blocked → 403 `ACCOUNT_BLOCKED`.
   - AC-6 Requests beyond the login throttle limit → 429 `RATE_LIMITED`.
18. **Testing requirements:** Integration: every outcome above, cookie attributes and the session document. E2E: flow 1 ends with login.
19. **Dependencies on other features:** AUTH-001, AUTH-002, AUTH-006, UI-002.
20. **Estimated implementation effort:** ≈ 0.15 h backend (part of T-03). The page is in T-11.

### AUTH-004 — Session refresh

1. **Feature ID:** AUTH-004
2. **Feature name:** Session refresh
3. **Business objective:** Keep users signed in for up to 30 days while access tokens stay short-lived (D-025).
4. **Description:** When the access token expires, the frontend silently calls refresh. The server rotates the refresh token (D-027) without reuse detection (D-089) and issues a new access token.
5. **User stories:**
   - As a user, I want to stay logged in while I use the app without being asked for my password every 15 minutes.
6. **Actors and permissions:** USER or ADMIN holding a valid refresh cookie.
7. **Preconditions:** A session from AUTH-003 that is not revoked or expired.
8. **Functional requirements:**
   - FR-1 `POST /auth/refresh` reads only the `refresh_token` cookie.
   - FR-2 The SHA-256 of the cookie must match a session that is not revoked and has `expiresAt` > now. Otherwise → 401 `INVALID_REFRESH`. A BLOCKED user → 403 `ACCOUNT_BLOCKED`. A DELETED user → `INVALID_REFRESH`.
   - FR-3 Rotation: a new random refresh token replaces `refreshTokenHash` through a conditional update that matches the old hash. `lastRefreshedAt` = now. `expiresAt` does not change (A-12).
   - FR-4 A new access token is issued with the same `sid`. Both cookies are set → 204.
   - FR-5 The old refresh token now fails with `INVALID_REFRESH`. Using it does **not** revoke the session (D-089).
   - FR-6 Frontend: on `TOKEN_EXPIRED`, one shared in-flight refresh, then one retry of the original request. If the refresh fails → clear the cache → `/login` (04 §11).
   - FR-7 Assumption (owner review): two tabs can refresh at the same moment with the same cookie, and the loser gets `INVALID_REFRESH` even though the session is fine. So the frontend retries the original request once on `INVALID_REFRESH` before redirecting to `/login`, because the other tab may already have stored new cookies.
9. **Business rules:** D-025, D-027, D-089, A-12.
10. **Input validation:** No body. A missing cookie → `INVALID_REFRESH`.
11. **Success scenarios:** After 15 minutes, a page request gets `TOKEN_EXPIRED` → refresh → the retry succeeds and the user notices nothing.
12. **Failure scenarios:** `INVALID_REFRESH`, `ACCOUNT_BLOCKED`, `RATE_LIMITED`.
13. **Edge cases:** Parallel requests → one refresh (FR-6). Simultaneous refreshes from two tabs (FR-7). Refresh after day 30 → `INVALID_REFRESH` → login. Refresh after logout → `INVALID_REFRESH`.
14. **Security requirements:** Hash-only storage. The cookie path limits where the refresh cookie is sent. No token in any body. Accepted risk: no reuse detection (D-089).
15. **API dependencies:** `POST /auth/refresh`.
16. **Database dependencies:** `sessions`, `users`.
17. **Acceptance criteria:**
   - AC-1 A valid refresh → 204, both cookies replaced, and the session's `refreshTokenHash` changed.
   - AC-2 Replaying the previous refresh token → 401 `INVALID_REFRESH`, and the new token still works.
   - AC-3 Refresh after logout → `INVALID_REFRESH`.
   - AC-4 Refresh with the clock at login + 30 days + 1 s → `INVALID_REFRESH`.
   - AC-5 A blocked user's refresh → 403 `ACCOUNT_BLOCKED`.
   - AC-6 Frontend: 5 parallel requests that get `TOKEN_EXPIRED` trigger exactly 1 refresh call.
18. **Testing requirements:** Integration: AC-1 to AC-5 with a controllable clock. Unit (frontend logic): the shared-refresh helper (AC-6).
19. **Dependencies on other features:** AUTH-003, AUTH-006, UI-001 (API client).
20. **Estimated implementation effort:** ≈ 0.15 h backend (part of T-03). The client refresh logic is in T-10.

### AUTH-005 — Logout

1. **Feature ID:** AUTH-005
2. **Feature name:** Logout
3. **Business objective:** Let a user end their session on the current device immediately (D-027, D-028).
4. **Description:** The session is revoked on the server and both cookies are cleared. Other devices stay logged in.
5. **User stories:**
   - As a user, I want to log out on a shared computer so that nobody else can use my account there.
6. **Actors and permissions:** USER or ADMIN.
7. **Preconditions:** Logged in.
8. **Functional requirements:**
   - FR-1 `POST /auth/logout` identifies the session from the access token's `sid` or, failing that, from the refresh cookie's hash (both cookies reach `/api/v1/auth/*`).
   - FR-2 It sets `revokedAt` on that session only (D-028), clears both cookies (Max-Age=0) → 204.
   - FR-3 If no session can be identified → 401 `UNAUTHENTICATED`, and the cookies are cleared anyway.
   - FR-4 The revoked session's access token is rejected at once, because the guard checks the session (AUTH-006 FR-1, A-09).
   - FR-5 The frontend clears the TanStack Query cache. Assumption (owner review): it then goes to `/login`.
9. **Business rules:** D-027, D-028, A-09.
10. **Input validation:** No body.
11. **Success scenarios:** Logout → 204 → login page. A later request with the old cookies → 401.
12. **Failure scenarios:** `UNAUTHENTICATED` (cookies cleared anyway).
13. **Edge cases:** Logout with an expired access token but a valid refresh cookie → still revokes (FR-1). Double logout → the second gets 401 and nothing changes.
14. **Security requirements:** Server-side revocation, not just clearing cookies.
15. **API dependencies:** `POST /auth/logout`.
16. **Database dependencies:** `sessions`.
17. **Acceptance criteria:**
   - AC-1 Logout → 204 and both cookies cleared.
   - AC-2 The old access token right after → 401 `UNAUTHENTICATED`.
   - AC-3 The old refresh token → `INVALID_REFRESH`.
   - AC-4 A second session of the same user still works.
18. **Testing requirements:** Integration: AC-1 to AC-4.
19. **Dependencies on other features:** AUTH-003, AUTH-006.
20. **Estimated implementation effort:** ≈ 0.05 h backend (part of T-03). The header button is in T-10.

### AUTH-006 — Roles, guards and admin seed

1. **Feature ID:** AUTH-006
2. **Feature name:** Roles, guards and admin seed
3. **Business objective:** Enforce who can do what on the server, and give the owner an admin account without public admin sign-up (D-035, D-063).
4. **Description:** One guard authenticates every non-public request against the token, the session and the user's status. A roles guard limits endpoints to USER or ADMIN. The first admin is created from `.env` at startup.
5. **User stories:**
   - As the owner, I want an admin account to exist after the first start so that I can manage the platform.
   - As a user, I want a block or logout to take effect immediately.
6. **Actors and permissions:** System (seed), USER, ADMIN.
7. **Preconditions:** `ADMIN_EMAIL`, `ADMIN_USERNAME`, `ADMIN_PASSWORD` and `JWT_ACCESS_SECRET` are set; otherwise startup fails (04 §7).
8. **Functional requirements:**
   - FR-1 `AuthGuard`: verify the JWT signature and expiry (expired → `TOKEN_EXPIRED`, invalid → `UNAUTHENTICATED`). Load the session by `sid` (missing, revoked or expired → `UNAUTHENTICATED`) and the user (BLOCKED → `ACCOUNT_BLOCKED`; DELETED or PENDING_VERIFICATION → `UNAUTHENTICATED`) (A-09).
   - FR-2 `RolesGuard`: USER-only for `/wallet`, `/deposits`, `/trades/*`, `/transactions`. ADMIN-only for `/admin/*`. A mismatch → 403 `FORBIDDEN` (D-063).
   - FR-3 `@CurrentUser()` provides `{id, role, sessionId}`.
   - FR-4 Seed at startup: if no user has `ADMIN_EMAIL` → create role ADMIN, status ACTIVE, `emailVerifiedAt` = now. If one exists → change nothing (D-035). Assumption (owner review): if that user is a USER, log a warning and leave it as USER. If `ADMIN_PASSWORD` fails the password policy, startup fails.
   - FR-5 No endpoint can set or change a role (D-056).
   - FR-6 `GET /prices`, `GET /prices/:code/chart`, the `/mock-gateway/*` endpoints and the public `/auth/*` endpoints need no login.
   - FR-7 Throttler: a global limit plus per-route auth limits (07 §8). Exceeded → 429 `RATE_LIMITED`.
9. **Business rules:** D-032, D-035, D-056, D-063, A-09.
10. **Input validation:** Env values are validated at startup (`JWT_ACCESS_SECRET` ≥ 32 chars).
11. **Success scenarios:** First start with an empty database → one admin exists → the admin logs in → `/admin`.
12. **Failure scenarios:** `UNAUTHENTICATED`, `TOKEN_EXPIRED`, `ACCOUNT_BLOCKED`, `FORBIDDEN`, `RATE_LIMITED`. Startup failure on missing or invalid env values.
13. **Edge cases:** A user blocked mid-session → the next request → `ACCOUNT_BLOCKED`, with no 15-minute delay. A token signed with another secret → `UNAUTHENTICATED`. A second start does not reset the admin password.
14. **Security requirements:** Server-side role checks only (NFR-SEC-07). The admin password is never logged.
15. **API dependencies:** All protected endpoints.
16. **Database dependencies:** `users`, `sessions`.
17. **Acceptance criteria:**
   - AC-1 A USER cookie on `GET /admin/users` → 403 `FORBIDDEN`.
   - AC-2 An ADMIN cookie on `GET /wallet` → 403 `FORBIDDEN`.
   - AC-3 After a block, the user's very next request → 403 `ACCOUNT_BLOCKED`.
   - AC-4 A first start creates exactly one ADMIN. A second start creates none and leaves `passwordHash` unchanged.
   - AC-5 Every public endpoint answers without cookies.
18. **Testing requirements:** Integration: guard outcomes, role matrix, seed behaviour on two starts.
19. **Dependencies on other features:** AUTH-003.
20. **Estimated implementation effort:** ≈ 0.15 h backend (part of T-03).

---

## Assets and prices

### ASSET-001 — Asset catalogue

1. **Feature ID:** ASSET-001
2. **Feature name:** Asset catalogue
3. **Business objective:** Define the 20 tradable assets once, so pricing, wallet and trading all use the same codes, names and decimal places (D-020).
4. **Description:** On startup the 20 assets are seeded into `assets` (an upsert by `code` that never overwrites `enabled`). Toman is a fixed currency (`TMN`, 2 dp), not an asset document (A-07).
5. **User stories:**
   - As a user, I want to see each asset with its Persian name and unit so that I know what I am trading.
   - As the owner, I want an admin's enable/disable choice to survive restarts.
6. **Actors and permissions:** System (seed). Everyone reads through the price and wallet features. ADMIN toggles `enabled` (ADMIN-003).
7. **Preconditions:** Database reachable at startup.
8. **Functional requirements:**
   - FR-1 Seed exactly these codes, in this `sortOrder`: USDT, BTC, ETH, BNB, SOL, XRP, TON, TRX, DOGE, ADA, LTC, AVAX, DOT, LINK, SHIB, BCH, XLM, PEPE, GOLD, SILVER. Names, sources and symbols are in 09 §2.
   - FR-2 Fields per 05 §2.4. `decimals` = 8 for crypto (USDT included) and 3 for GOLD and SILVER (D-051). `unitFa` = `گرم` for metals (D-012, D-021).
   - FR-3 `providerSymbol` = `<CODE>USDT` for the 17 Binance cryptos. `priceSource` = `RATE` for USDT, `XAUS_GOLD` for GOLD, `XAUS_SILVER` for SILVER.
   - FR-4 `AssetsService` offers list-enabled (by `sortOrder`), get-by-code and is-enabled.
   - FR-5 An unknown code in any endpoint → `NOT_FOUND`. A disabled code in a trade → `ASSET_DISABLED` (D-059).
9. **Business rules:** D-012, D-020, D-021, D-051, D-059, A-07.
10. **Input validation:** Asset codes in requests are matched case-sensitively against the 20 upper-case codes. Anything else → `NOT_FOUND`.
11. **Success scenarios:** A fresh start → 20 assets, all enabled.
12. **Failure scenarios:** `NOT_FOUND`, `ASSET_DISABLED`.
13. **Edge cases:** A restart after an admin disabled BTC → BTC stays disabled. Adding new assets is not supported (P2).
14. **Security requirements:** No public write path. Only ADMIN-003 changes `enabled`.
15. **API dependencies:** Used by `GET /prices`, `GET /wallet`, `/trades/*`, `/admin/assets`.
16. **Database dependencies:** `assets`.
17. **Acceptance criteria:**
   - AC-1 An empty database → after startup, exactly 20 asset documents with the codes in FR-1.
   - AC-2 Disable BTC, restart → BTC `enabled` is still `false`.
   - AC-3 All 17 Binance cryptos have `providerSymbol` `<CODE>USDT`.
   - AC-4 `decimals` = 8 for all crypto and 3 for GOLD and SILVER.
18. **Testing requirements:** Integration: seed idempotency (AC-1, AC-2). Unit: the catalogue constants (AC-3, AC-4).
19. **Dependencies on other features:** None.
20. **Estimated implementation effort:** ≈ 0.15 h (part of T-04).

### PRICE-001 — Price ingestion

1. **Feature ID:** PRICE-001
2. **Feature name:** Price ingestion
3. **Business objective:** Keep real, current inputs for all prices from the three approved providers, without ever fabricating a price (B-004).
4. **Description:** Every 15 s the backend fetches Binance (17 crypto prices in USDT), xaus.com (gold and silver USD per ounce) and Wallex (USDT→Toman rate) in parallel. It validates and stores each successful result with its fetch time. A failed source keeps its last good data.
5. **User stories:**
   - As a user, I want prices to stay current within about 30 s.
   - As the owner, I want one provider outage not to break the others.
6. **Actors and permissions:** System (scheduler).
7. **Preconditions:** The backend is running outside test mode. The providers are reachable from the owner's computer (F-004, verified 2026-12-20).
8. **Functional requirements:**
   - FR-1 The schedule runs every 15 s (D-022, D-079). A tick is skipped if the previous one is still running.
   - FR-2 Requests (A-01), each with a 5-second timeout:
     - Binance `GET https://data-api.binance.vision/api/v3/ticker/price?symbols=[...]`: one call for all 17 pairs, field `price`.
     - xaus `GET https://xaus.com/api/v1/spot`: fields `spot_usd_oz` and `silver_usd_oz`.
     - Wallex `GET https://api.wallex.ir/v1/markets`: `result.symbols.USDTTMN.stats.lastPrice`.
   - FR-3 Validation: every required field is present and parses as a decimal > 0. If any is missing or invalid, the **whole source** counts as failed for this tick.
   - FR-4 A successful source → upsert `price_sources {_id, data, fetchedAt}` and replace that source in the in-memory snapshot.
   - FR-5 A failed source → keep its previous data and `fetchedAt`. Log one warning naming the source and the reason (NFR-OBS-01).
   - FR-6 Every 20th tick (5 min), trigger the metal snapshot (PRICE-003 FR-3).
   - FR-7 On startup, load `price_sources` into memory before the API accepts requests, then start the schedule (NFR-REL-06).
   - FR-8 In test mode the schedule is off and a fixed fake provider is used (D-090).
   - FR-9 No provider call ever happens inside a database transaction.
9. **Business rules:** D-013, D-014, D-015, D-017, D-022, D-079, D-090, A-01.
10. **Input validation:** Provider responses are untrusted input: they are parsed as strings into Decimal, never JSON numbers into JavaScript numbers.
11. **Success scenarios:** All three succeed → three `price_sources` documents with `fetchedAt` = tick time → PRICE-002 recalculates.
12. **Failure scenarios:** Timeout, non-2xx status, malformed JSON, missing symbol, value ≤ 0 → the source is kept stale-capable and a warning is logged. No API error is shown to users here; staleness shows up through PRICE-002.
13. **Edge cases:** A Binance answer missing one symbol → the whole Binance source fails for that tick (FR-3). Wallex rate "0" → failure. A slow provider (> 5 s) → failure for that tick. Cold start with an empty database → no prices until the first successful tick (PRICE-002 FR-5).
14. **Security requirements:** Fixed provider URLs only, never taken from user input. The response is size-checked through the HTTP client's default limits and parsed safely.
15. **API dependencies:** External only. Feeds `GET /prices`.
16. **Database dependencies:** `price_sources`, `metal_price_snapshots` (via PRICE-003).
17. **Acceptance criteria:**
   - AC-1 With mocked providers, one tick → 3 `price_sources` documents with `fetchedAt` = the tick time.
   - AC-2 Binance mock times out → the BINANCE document is unchanged, the other two are updated, and exactly one warning is logged.
   - AC-3 Exactly one HTTP request per provider per tick (NFR-PERF-04).
   - AC-4 Restart → `GET /prices` answers immediately with the stored values and their original `fetchedAt`.
   - AC-5 A provider value of `"0"`, `"-1"` or `"abc"` → that source counts as failed.
18. **Testing requirements:** Unit: each provider parser with real sample payloads (valid, missing field, bad value), the tick-skip rule. Integration: startup reload (AC-4).
19. **Dependencies on other features:** ASSET-001.
20. **Estimated implementation effort:** ≈ 0.45 h (part of T-04).

### PRICE-002 — Price calculation, staleness and public price board

1. **Feature ID:** PRICE-002
2. **Feature name:** Price calculation, staleness and public price board
3. **Business objective:** Turn provider inputs into Toman market, buy and sell prices, and never present stale data as live (B-004, D-017).
4. **Description:** For each enabled asset, the backend computes the USD price, market price, buy price (+1%) and sell price (−1%), with stale flags. The board is served from memory to the public price list and is used by trades and the wallet.
5. **User stories:**
   - As a visitor, I want to see every asset's buy and sell price in Toman, with the USD price underneath.
   - As a user, I want to see how old a price is and know when it is not live.
6. **Actors and permissions:** Visitor, USER and ADMIN read. The system computes.
7. **Preconditions:** PRICE-001 has run at least once for live values.
8. **Functional requirements:**
   - FR-1 `usdPrice`: crypto = the Binance pair price. USDT = 1. GOLD = `spot_usd_oz` ÷ 31.1034768 × 0.75 (USD per gram of 18k, D-012). SILVER = `silver_usd_oz` ÷ 31.1034768 (USD per gram of pure silver, D-021).
   - FR-2 `marketToman` = usdPrice × rate (the Wallex USDTTMN rate). `buyToman` = market × 1.01. `sellToman` = market × 0.99 (D-005, D-008). Every value is rounded half-up to 8 dp and sent as a string (A-02).
   - FR-3 A source is stale when now − `fetchedAt` > 300 s. An asset is stale when its source **or** the rate is stale. USDT depends only on the rate (D-017).
   - FR-4 An item's `updatedAt` = the older of its source's and the rate's `fetchedAt`.
   - FR-5 Before the first successful fetch of a source, its items have `null` prices and `stale: true`. Trades then fail with `PRICE_NOT_AVAILABLE`.
   - FR-6 `GET /prices` returns the PriceBoard of 06 §4: the rate, per-source status and enabled items in `sortOrder` (D-059). It is served from memory (NFR-PERF-02).
   - FR-7 `PricesService.getCurrent(code)` returns `{usdPrice, marketToman, buyToman, sellToman, stale, updatedAt}` for trades and the wallet, including disabled assets (the wallet needs them).
   - FR-8 The frontend shows Toman with 2 dp and USD per UI-005. A stale item is greyed out with its age label (D-017, D-023).
9. **Business rules:** D-005, D-008, D-012, D-016, D-017, D-021, D-023, D-059, A-01, A-02, A-10 (no 24 h change %).
10. **Input validation:** None (no input).
11. **Success scenarios:** With all sources fresh → 20 items, none stale. With the rate 290,000 and BTC $46,813.53 → BTC market 13,575,923,700, buy 13,711,682,937, sell 13,440,164,463.
12. **Failure scenarios:** None as errors. Stale data is reported with `stale: true`.
13. **Edge cases:** A stale rate → every item stale. A disabled asset → missing from the board but still priced for the wallet. During the first 15 s after a cold start on an empty database → all items null.
14. **Security requirements:** A public read-only endpoint under the global throttle.
15. **API dependencies:** `GET /prices`.
16. **Database dependencies:** None at request time (memory). `price_sources` at startup.
17. **Acceptance criteria:**
   - AC-1 Rate `290000`, BTCUSDT `46813.53` → `marketToman` `13575923700.00000000`, `buyToman` `13711682937.00000000`, `sellToman` `13440164463.00000000`.
   - AC-2 Gold `3657.75` → `usdPrice` `88.19954495`. Silver `42.906502` → `usdPrice` `1.37947607`.
   - AC-3 A source fetched 301 s ago → its items `stale: true`. The rate fetched 301 s ago → all items `stale: true`.
   - AC-4 A disabled asset is absent from `items`.
   - AC-5 Every numeric field in the response is a JSON string.
   - AC-6 The response arrives in < 50 ms locally.
18. **Testing requirements:** Unit: the calculator (AC-1, AC-2) and staleness with a controllable clock (AC-3). Integration: board shape and enable/disable (AC-4, AC-5).
19. **Dependencies on other features:** PRICE-001, ASSET-001.
20. **Estimated implementation effort:** ≈ 0.40 h (part of T-04).

### PRICE-003 — Price charts

1. **Feature ID:** PRICE-003
2. **Feature name:** Price charts
3. **Business objective:** Show each asset's recent price movement in USD (D-018), including a 24 h chart for metals (D-081, kept by D-091).
4. **Description:** A public endpoint returns USD price points for 24 h, 7 d or 30 d. Crypto comes from Binance klines. Gold and silver use itcoin's own 5-minute snapshots for 24 h and xaus.com daily history for 7 d and 30 d. The UI draws a Chart.js line chart.
5. **User stories:**
   - As a user, I want to see an asset's price chart for the last day, week or month before trading.
6. **Actors and permissions:** Visitor, USER, ADMIN (public endpoint).
7. **Preconditions:** The provider is reachable. For the metal 24 h chart, snapshots are collected (it fills during the first day).
8. **Functional requirements:**
   - FR-1 `GET /prices/:code/chart?range=24h|7d|30d` → `{code, range, unit: "USD", points: [{t, price}]}`, ordered by `t` ascending.
   - FR-2 Crypto: Binance `GET /api/v3/klines` on `data-api.binance.vision`, using each kline's close price: 24 h = interval 15m, limit 96. 7 d = 1h, limit 168. 30 d = 4h, limit 180.
   - FR-3 Metal snapshots: every 5 minutes (PRICE-001 FR-6), save the current GOLD and SILVER `usdPrice` (per gram, as in PRICE-002 FR-1) into `metal_price_snapshots`. The 24 h range returns the last 24 h of snapshots.
   - FR-4 Metals 7 d / 30 d: xaus.com daily history converted to USD per gram (× 0.75 for gold). The exact history endpoint must be confirmed against the xaus.com API docs in T-05. If silver daily history is not available, stop and ask the owner (F-008).
   - FR-5 USDT → 400 `CHART_NOT_AVAILABLE` (A-05). The UI shows a short note instead of a chart.
   - FR-6 In-memory cache per (code, range) for 60 s (NFR-PERF-05).
   - FR-7 Assumption (owner review): if the provider fails and there is no cached result, the endpoint returns 200 with `points: []` and `unavailable: true`, and the UI shows "chart unavailable".
   - FR-8 Assumption (owner review): a disabled asset's chart → `NOT_FOUND`.
   - FR-9 UI: tabs 24h / 7d / 30d on `/market/[code]`. The y-axis is USD. X-axis labels are Jalali with Latin digits (UI-005). No polling. With fewer than 2 points, the UI says the data is still being collected.
9. **Business rules:** D-018, D-074, D-081, D-091, A-05.
10. **Input validation:** `range` must be one of the three values, else `VALIDATION_ERROR`. `code` must be one of the 20, else `NOT_FOUND`.
11. **Success scenarios:** BTC 7 d → 168 hourly points → the chart renders.
12. **Failure scenarios:** `VALIDATION_ERROR`, `NOT_FOUND`, `CHART_NOT_AVAILABLE`, unavailable data (FR-7).
13. **Edge cases:** The metal 24 h chart in the first hour → few points (FR-9). Snapshots older than 48 h are removed by TTL. Kline gaps are drawn as returned.
14. **Security requirements:** Public read-only. `code` and `range` come from a fixed list and are never passed raw to a provider URL.
15. **API dependencies:** `GET /prices/:code/chart`.
16. **Database dependencies:** `metal_price_snapshots`.
17. **Acceptance criteria:**
   - AC-1 BTC `24h` (mocked klines) → 96 points in ascending `t`.
   - AC-2 Two identical requests within 60 s → one provider call.
   - AC-3 USDT → 400 `CHART_NOT_AVAILABLE`.
   - AC-4 GOLD `24h` returns only snapshots from the last 24 h, in USD per gram of 18k.
   - AC-5 `range=1y` → 400 `VALIDATION_ERROR`.
18. **Testing requirements:** Unit: the range-to-interval mapping, cache, metal unit conversion. Integration: AC-1 to AC-5 with a mocked HTTP client and seeded snapshots.
19. **Dependencies on other features:** PRICE-001, PRICE-002, UI-003.
20. **Estimated implementation effort:** ≈ 0.50 h backend (T-05). The chart UI is in T-12.

---

## Wallet

### WALLET-001 — Balances and ledger

1. **Feature ID:** WALLET-001
2. **Feature name:** Balances and ledger
3. **Business objective:** Make every money movement atomic, exact and provable, so balances always equal the ledger (D-041, D-047).
4. **Description:** One balance per user per asset (TMN + 20). Credits and debits happen only through `WalletService`, inside `runInTransaction`. Each one writes an append-only ledger entry with the balance afterwards. All arithmetic uses decimal.js and Decimal128 (D-043).
5. **User stories:**
   - As a user, I want my balances to be exact and never go negative.
   - As the owner, I want to prove every balance from its history.
6. **Actors and permissions:** USER reads their own wallet. The system writes, through deposits, trades and top-ups.
7. **Preconditions:** MongoDB is running as a replica set (D-042, D-078).
8. **Functional requirements:**
   - FR-1 `credit(session, userId, assetCode, amount, entryType, transactionId)`: upsert the balance with `$inc +amount`, get the new document back, insert a ledger entry `{amount, balanceAfter}`.
   - FR-2 `debit(...)`: one conditional update `{userId, assetCode, amount ≥ x}` with `$inc −x`. No match → `INSUFFICIENT_BALANCE` with `details {assetCode, available, required}`, and the transaction aborts. Insert a ledger entry with a negative amount.
   - FR-3 Both require a session. Calling without one throws a programming error.
   - FR-4 `runInTransaction(fn)` retries the whole function on `TransientTransactionError` (3 attempts in total) and retries only the commit on `UnknownTransactionCommitResult` (04 §5).
   - FR-5 A `Money` helper wraps decimal.js: parse from string, format to string with fixed dp, floor/ceil/half-up to dp, convert to and from Decimal128. JavaScript numbers are never used for money (D-043).
   - FR-6 `GET /wallet` returns TMN, every enabled asset (zero if no balance) and every disabled asset with a non-zero balance. Each row has `marketToman`, `valueToman` (null when stale) and `stale`. `totalValueToman` = TMN + the sum of non-stale values (06 §5).
   - FR-7 Amounts are formatted to their stored dp: TMN 2, crypto 8, metals 6 (D-051, D-095).
   - FR-8 No code path updates or deletes `ledger_entries` (D-041, NFR-REL-07).
9. **Business rules:** D-041, D-042, D-043, D-045, D-047, D-051, invariants INV-01 to INV-06 (05 §3).
10. **Input validation:** Service-level checks: amount > 0 and within the asset's dp. A violation is a programming error (500), since API inputs are validated earlier.
11. **Success scenarios:** A deposit credit → balance +x, one ledger entry, `balanceAfter` correct.
12. **Failure scenarios:** `INSUFFICIENT_BALANCE`. A transient conflict → retried. Retries exhausted → `INTERNAL_ERROR` with nothing written (NFR-REL-03).
13. **Edge cases:** The first credit creates the balance document. Two concurrent debits of the same balance → one waits or retries; the result is never negative. A balance of exactly the debit amount → 0, and the document stays.
14. **Security requirements:** Users read only their own wallet (`userId` from the session, never from input).
15. **API dependencies:** `GET /wallet`. Internal service for deposits, trades and top-ups.
16. **Database dependencies:** `balances`, `ledger_entries`.
17. **Acceptance criteria:**
   - AC-1 After the full integration suite, INV-01 to INV-06 hold for every user and asset (the reconciliation test, D-047).
   - AC-2 Two concurrent debits of 60 against a balance of 100 → exactly one succeeds, the other gets `INSUFFICIENT_BALANCE`, and the final balance is 40.
   - AC-3 An error thrown after a debit inside the transaction → balance and ledger unchanged.
   - AC-4 `GET /wallet` returns `"0.00"` for an empty TMN balance and `"0.00000000"` for an empty BTC balance.
   - AC-5 Code review: no `Number(`, `parseFloat` or arithmetic operators on money values outside the `Money` helper.
18. **Testing requirements:** Unit: the `Money` helper (rounding modes, dp, Decimal128 round-trip). Integration: AC-1 to AC-4 on the in-memory replica set.
19. **Dependencies on other features:** ASSET-001, PRICE-002 (valuation).
20. **Estimated implementation effort:** ≈ 0.60 h (T-06).

### WALLET-002 — Toman deposit via mock gateway

1. **Feature ID:** WALLET-002
2. **Feature name:** Toman deposit via mock gateway
3. **Business objective:** Fund wallets through a realistic payment flow in which the server, not the browser, confirms payment (D-038).
4. **Description:** A deposit creates a PENDING record and a gateway payment. The user pays, cancels or fails on the gateway page. The result page triggers a server-side verification, which credits Toman exactly once. Unpaid deposits expire after 30 minutes (D-039).
5. **User stories:**
   - As a user, I want to deposit Toman through a gateway page like a real bank's.
   - As a user, I want a clear result: success, cancelled, failed or expired.
6. **Actors and permissions:** USER (deposit, callback). Anyone holding the 32-character ref (gateway page, as with a real gateway).
7. **Preconditions:** Logged-in USER with status ACTIVE.
8. **Functional requirements:**
   - FR-1 `POST /deposits {amount}`: whole Toman, 100,000 to 1,000,000,000 (D-040), else `AMOUNT_OUT_OF_RANGE`. In one transaction, create a `transactions` record (type DEPOSIT, status PENDING, `toAsset` TMN, `toAmount`, `deposit {gatewayRef, expiresAt = now + 30 min}`) and a `mock_gateway_payments` record (`ref`, `amount`, `merchantOrderId`, status WAITING, the same `expiresAt`). → 201 `{depositId, status, amount, expiresAt, redirectUrl: "/mock-gateway/<ref>"}`.
   - FR-2 The gateway page (`/mock-gateway/[ref]`, styled as an external bank page) loads `GET /mock-gateway/payments/:ref` and shows the amount, merchant "itcoin", a countdown and the buttons **Pay**, **Cancel** and **Fail**.
   - FR-3 `POST /mock-gateway/payments/:ref/{pay|cancel|fail}`: allowed only from WAITING, else `PAYMENT_NOT_WAITING`. Pay after `expiresAt` → `DEPOSIT_EXPIRED`. Sets the status and `decidedAt` → `{status, returnUrl: "/wallet/deposit/result?ref=<ref>"}`.
   - FR-4 The result page calls `POST /deposits/callback {ref}`. The deposit must belong to the current user, else `NOT_FOUND`. The server calls `MockGatewayService.verify(ref)`:
     - PAID with a matching amount → in one transaction: conditional PENDING→SUCCESS, `completedAt`, `deposit.verifiedAt`, credit TMN with ledger DEPOSIT.
     - CANCELLED / FAILED → set that status.
     - WAITING before expiry → return PENDING.
     - WAITING after expiry → mark EXPIRED → 409 `DEPOSIT_EXPIRED`.
   - FR-5 A payment marked PAID before `expiresAt` is credited even if the callback arrives after `expiresAt` (confirmed, D-096).
   - FR-6 Repeated callbacks return the current status and never credit twice (D-044, NFR-REL-04).
   - FR-7 Expiry job (every minute): for each PENDING deposit past `expiresAt`, verify with the gateway first. Confirmed (D-096): PAID → complete as in FR-4 (the user closed the tab after paying); CANCELLED / FAILED → that status; WAITING → EXPIRED.
   - FR-8 No status is ever taken from the browser. `returnUrl` carries none (D-038).
   - FR-9 UI: a Deposit dialog on `/wallet` (whole Toman; Persian digits accepted). The result page shows the Persian outcome. SUCCESS invalidates the `wallet` and `transactions` queries.
9. **Business rules:** D-037, D-038, D-039, D-040, D-044.
10. **Input validation:** `amount` is a whole-number string (no decimals) within range. `ref` is 32 URL-safe characters.
11. **Success scenarios:** Deposit 500,000 → Pay → result page → SUCCESS → TMN +500,000.00.
12. **Failure scenarios:** `AMOUNT_OUT_OF_RANGE`, `VALIDATION_ERROR`, `NOT_FOUND`, `PAYMENT_NOT_WAITING`, `DEPOSIT_EXPIRED`. CANCELLED and FAILED are outcomes, not errors.
13. **Edge cases:** Pay clicked twice → the second gets `PAYMENT_NOT_WAITING`. Another user's ref at callback → `NOT_FOUND`. Callback before any gateway action → PENDING. Tab closed after Pay → the expiry job completes it (FR-7). `"100000.00"` → `VALIDATION_ERROR` (whole Toman only).
14. **Security requirements:** The ref is 32 cryptographically random characters. The callback needs the owner's session. The amount is re-checked against the deposit record. The browser's word is never trusted.
15. **API dependencies:** `POST /deposits`, `POST /deposits/callback`, `GET /deposits/:id`, `GET /mock-gateway/payments/:ref`, `POST /mock-gateway/payments/:ref/pay|cancel|fail`.
16. **Database dependencies:** `transactions`, `mock_gateway_payments`, `balances`, `ledger_entries`.
17. **Acceptance criteria:**
   - AC-1 Deposit `500000` → Pay → callback → status SUCCESS, TMN balance `+500000.00`, exactly one DEPOSIT ledger entry.
   - AC-2 The callback called 3 times → still exactly one ledger entry.
   - AC-3 Cancel → CANCELLED and Fail → FAILED, with no ledger entry in either case.
   - AC-4 `99999` and `1000000001` → 400 `AMOUNT_OUT_OF_RANGE`.
   - AC-5 WAITING past 30 min + the expiry job → EXPIRED. Pay after expiry → 409 `DEPOSIT_EXPIRED`.
   - AC-6 Opening the result URL with an added `&status=PAID` changes nothing.
18. **Testing requirements:** Integration: AC-1 to AC-6 with a controllable clock. E2E: the deposit flow (D-087, flow 2).
19. **Dependencies on other features:** WALLET-001, AUTH-006, UI-003.
20. **Estimated implementation effort:** ≈ 0.60 h backend (T-07). Pages in T-14.

### WALLET-003 — Transaction history

1. **Feature ID:** WALLET-003
2. **Feature name:** Transaction history
3. **Business objective:** Show users every money event on their account in one place (D-046), with filters (kept by D-091).
4. **Description:** A paginated list (20 per page, newest first) of deposits (every status), buys, sells, conversions and admin credits, filterable by type and asset.
5. **User stories:**
   - As a user, I want to see all my deposits and trades in one list so that I can check what happened.
   - As a user, I want to filter by type or asset.
6. **Actors and permissions:** USER (own records only).
7. **Preconditions:** Logged in.
8. **Functional requirements:**
   - FR-1 `GET /transactions?type&asset&page` returns the Transaction shape of 06 §5, sorted by `createdAt` descending, 20 per page.
   - FR-2 Included: DEPOSIT in every status. BUY, SELL and CONVERT (only successful ones exist, D-055). ADMIN_CREDIT with its `reason`.
   - FR-3 `type` filters on `type`. `asset` matches `assetCodes`. Assumption (owner review): the asset filter offers the 20 assets only, not TMN; Toman-only events are found with the type filter.
   - FR-4 Each row shows a Jalali date and time (UI-005), a Persian type label, the from/to/fee amounts with units, the executed price where present, and a status badge.
   - FR-5 UI: type and asset selects, pagination, a skeleton while loading and an empty state (D-073).
9. **Business rules:** D-046, D-055, D-072, D-091.
10. **Input validation:** `type` is one of the 5 types. `asset` is one of the 20 codes. `page` is an integer ≥ 1. Invalid → `VALIDATION_ERROR`.
11. **Success scenarios:** A user with 25 records → page 1 shows 20, page 2 shows 5.
12. **Failure scenarios:** `VALIDATION_ERROR`, `UNAUTHENTICATED`.
13. **Edge cases:** A page beyond the last → empty `items` with the correct `total`. An expired deposit appears with status EXPIRED.
14. **Security requirements:** The query is always scoped to the session's `userId`.
15. **API dependencies:** `GET /transactions`.
16. **Database dependencies:** `transactions` (indexes in 05 §2.9).
17. **Acceptance criteria:**
   - AC-1 25 transactions → page 1 = the newest 20, page 2 = 5.
   - AC-2 `type=BUY` → only BUY rows.
   - AC-3 `asset=BTC` → only rows whose `assetCodes` contain BTC.
   - AC-4 User A's request never returns user B's rows.
   - AC-5 A failed trade attempt never appears.
18. **Testing requirements:** Integration: AC-1 to AC-5. E2E: flow 3 checks that the buy and sell rows appear.
19. **Dependencies on other features:** WALLET-002, TRADE-001, TRADE-002, CONVERSION-001, ADMIN-002, UI-005.
20. **Estimated implementation effort:** ≈ 0.15 h backend (part of T-08). The page is in T-14.

---

## Trading

All three operations share one core: **preview → execute**, the order of checks, the price-change rule and the atomic write. TRADE-001 specifies the core in full. TRADE-002 and CONVERSION-001 list only what differs. Formulas are in 08 §6.

### TRADE-001 — Buy (includes the shared trade core)

1. **Feature ID:** TRADE-001
2. **Feature name:** Buy
3. **Business objective:** Let users spend Toman on an asset at the buy price (market + 1%), with the platform's spread recorded (D-005, D-045).
4. **Description:** The user types the Toman to spend (D-049). The server returns a quote with a single-use preview ID (A-03). On Confirm it re-checks everything. If any price changed, it returns the new quote for a second confirmation (D-048). Otherwise it executes atomically.
5. **User stories:**
   - As a user, I want to type how much Toman to spend and see exactly how much of the asset I will get before confirming.
   - As a user, I want to be told when the price changed and confirm again, rather than get a surprise.
6. **Actors and permissions:** USER only (ADMIN → `FORBIDDEN`, D-063).
7. **Preconditions:** Logged in. The asset is enabled. Prices are fresh. The TMN balance covers the amount.
8. **Functional requirements:**
   - FR-1 `POST /trades/preview {type: "BUY", assetCode, tomanAmount}`.
   - FR-2 Checks, in this order: the asset exists (`NOT_FOUND`) → enabled (`ASSET_DISABLED`) → a price is available (`PRICE_NOT_AVAILABLE`) → neither the price nor the rate is stale (`PRICE_STALE`) → `tomanAmount` ≥ 100,000 (`BELOW_MINIMUM`, D-052) → TMN balance ≥ `tomanAmount` (`INSUFFICIENT_BALANCE`).
   - FR-3 Quote: pay = `tomanAmount` TMN. Receive = floor(tomanAmount ÷ buyToman, asset dp). `executedPriceToman` = buyToman. `valueToman` = tomanAmount. `prices` = `{rate, fromMarketToman: null, toMarketToman: market, executedPriceToman}` (06 §7.1).
   - FR-4 A `trade_previews` document is saved (expires in 10 min) → 201 Quote with `previewId`.
   - FR-5 `POST /trades/execute {previewId, prices}`: an unknown preview or one owned by another user → `PREVIEW_NOT_FOUND`. Expired → `PREVIEW_EXPIRED`. Already consumed → 200 with the original Transaction (idempotent replay).
   - FR-6 Re-run FR-2 against current prices. If any field of the request's `prices` differs as an exact string from the current one → 409 `PRICE_CHANGED`, with `details` = a fresh Quote carrying the **same** `previewId`. Nothing is saved (D-048).
   - FR-7 In one transaction: consume the preview (conditional on `consumedAt: null`), debit TMN (`BUY_PAY`), credit the asset (`BUY_RECEIVE`), and create the `transactions` record (SUCCESS, `prices`, `previewId`, `spreadRevenueToman` = half-up(tomanAmount − receive × market, 2 dp)) → 201 Transaction.
   - FR-8 Any failure → nothing saved. Log one line (D-055).
   - FR-9 UI (Buy tab): an enabled-asset select, a Toman amount input, **Max** = TMN balance (D-053), **Review** → quote card → **Confirm**. On `PRICE_CHANGED`, show "the price changed" with the new numbers and require Confirm again. On success: a toast, and the `wallet` and `transactions` queries are invalidated.
9. **Business rules:** D-004, D-005, D-008, D-017, D-044, D-048, D-049, D-051, D-052, D-053, D-055, D-059, A-02, A-03.
10. **Input validation:** `tomanAmount` is a decimal string > 0 with ≤ 2 dp. `assetCode` is one of the 20. `previewId` is an ObjectId. `prices` has exactly the Quote's keys as strings or null.
11. **Success scenarios:** Rate 290,000, BTC $46,813.53, spend 5,000,000 → receive `0.00036465` BTC, TMN −5,000,000.00, spread revenue `49539.42`.
12. **Failure scenarios:** `VALIDATION_ERROR`, `NOT_FOUND`, `ASSET_DISABLED`, `PRICE_NOT_AVAILABLE`, `PRICE_STALE`, `BELOW_MINIMUM`, `INSUFFICIENT_BALANCE`, `PRICE_CHANGED`, `PREVIEW_EXPIRED`, `PREVIEW_NOT_FOUND`, `FORBIDDEN`.
13. **Edge cases:** A price tick between preview and execute (frequent; F-007) → `PRICE_CHANGED`. A double-click on Confirm → the second gets a 200 replay with the same transaction ID. The asset disabled between preview and execute → `ASSET_DISABLED`. The balance spent elsewhere in between → `INSUFFICIENT_BALANCE`. A preview older than 10 min → `PREVIEW_EXPIRED` → back to the form.
14. **Security requirements:** The server recomputes every amount. The client's `prices` are only compared, never used for maths. Previews are scoped to their owner.
15. **API dependencies:** `POST /trades/preview`, `POST /trades/execute`, `GET /wallet`.
16. **Database dependencies:** `trade_previews`, `transactions`, `balances`, `ledger_entries`.
17. **Acceptance criteria:**
   - AC-1 The FR-11 example produces `toAmount` `"0.00036465"`, a TMN debit of `5000000.00` and `spreadRevenueToman` `"49539.42"`.
   - AC-2 Executing with any one price string altered by 0.00000001 → 409 `PRICE_CHANGED`, and no ledger entry is created.
   - AC-3 Two concurrent executes of one preview → one transaction. Both responses carry the same transaction ID.
   - AC-4 `tomanAmount` `99999.99` → 400 `BELOW_MINIMUM`.
   - AC-5 A stale BTC price → 409 `PRICE_STALE`.
   - AC-6 TMN balance `4999999.99` with `tomanAmount` `5000000` → 409 `INSUFFICIENT_BALANCE`.
18. **Testing requirements:** Unit: the buy formula and rounding (AC-1). Integration: AC-2 to AC-6 with the fake price provider. E2E: flow 3, buy then sell (D-087).
19. **Dependencies on other features:** PRICE-002, WALLET-001, ASSET-001, UI-003.
20. **Estimated implementation effort:** ≈ 0.35 h backend, including the shared preview/execute core (part of T-08). The trade page is in T-13.

### TRADE-002 — Sell

1. **Feature ID:** TRADE-002
2. **Feature name:** Sell
3. **Business objective:** Let users turn an asset back into Toman at the sell price (market − 1%) (D-005).
4. **Description:** The user types the asset amount to sell (D-049). Same core as TRADE-001.
5. **User stories:**
   - As a user, I want to sell some or all of an asset and see exactly how much Toman I will receive.
6. **Actors and permissions:** USER only.
7. **Preconditions:** As TRADE-001, with an asset balance instead of TMN.
8. **Functional requirements:**
   - FR-1 `POST /trades/preview {type: "SELL", assetCode, assetAmount}`.
   - FR-2 Checks as in TRADE-001 FR-2, except: value = assetAmount × market ≥ 100,000 (`BELOW_MINIMUM`), and the asset balance ≥ assetAmount (`INSUFFICIENT_BALANCE`).
   - FR-3 Quote: pay = assetAmount of the asset. Receive = floor(assetAmount × sellToman, 2 dp) TMN. `executedPriceToman` = sellToman. `prices` = `{rate, fromMarketToman: market, toMarketToman: null, executedPriceToman}`.
   - FR-4 Execute as in TRADE-001 FR-5 to FR-8, with ledger entries `SELL_PAY` (−asset) and `SELL_RECEIVE` (+TMN), and `spreadRevenueToman` = half-up(assetAmount × market − receive, 2 dp).
   - FR-5 UI (Sell tab): an asset select, an amount input in the asset's dp, **Max** = the full asset balance (D-053), Review/Confirm as in TRADE-001.
9. **Business rules:** As TRADE-001.
10. **Input validation:** `assetAmount` > 0 with ≤ the asset's dp (8 crypto, 3 metals). More → `VALIDATION_ERROR`.
11. **Success scenarios:** Sell 0.01 BTC at sell price 13,440,164,463 → receive `134401644.63` TMN. Value 135,759,237.00. Spread revenue `1357592.37`.
12. **Failure scenarios:** As TRADE-001.
13. **Edge cases:** Selling the entire balance → balance `0.00000000`. Selling an amount worth just under 100,000 → `BELOW_MINIMUM` (a whole small balance may be unsellable; accepted).
14. **Security requirements:** As TRADE-001.
15. **API dependencies:** As TRADE-001.
16. **Database dependencies:** As TRADE-001.
17. **Acceptance criteria:**
   - AC-1 The FR-11 example gives exactly `toAmount` `"134401644.63"` and `spreadRevenueToman` `"1357592.37"`.
   - AC-2 A BTC amount with 9 dp, or a GOLD amount with 4 dp → 400 `VALIDATION_ERROR`.
   - AC-3 A sell worth 99,999.99 Toman at market → 400 `BELOW_MINIMUM`.
   - AC-4 After Max-sell, the asset balance is exactly zero and INV-01 holds.
18. **Testing requirements:** Unit: the sell formula. Integration: AC-2 to AC-4. E2E: flow 3.
19. **Dependencies on other features:** TRADE-001 (core), PRICE-002, WALLET-001.
20. **Estimated implementation effort:** ≈ 0.15 h backend (part of T-08).

### CONVERSION-001 — Convert

1. **Feature ID:** CONVERSION-001
2. **Feature name:** Convert
3. **Business objective:** Let users swap any asset for another directly, without selling and buying, for a 2% fee (B-011, D-007, D-054).
4. **Description:** The user picks source and target assets and the source amount. Market prices of both assets are used, with no spread. A fee of 2% of the source amount is charged in the source asset on top (D-050). Same preview/execute core as TRADE-001.
5. **User stories:**
   - As a user, I want to convert BTC into gold in one step and see the fee before confirming.
6. **Actors and permissions:** USER only.
7. **Preconditions:** Both assets are enabled with fresh prices. The source balance covers amount + fee.
8. **Functional requirements:**
   - FR-1 `POST /trades/preview {type: "CONVERT", fromAsset, toAsset, fromAmount}`.
   - FR-2 Extra checks: `fromAsset` = `toAsset` → `SAME_ASSET`. Either asset is `TMN` → `VALIDATION_ERROR` (Toman only through Buy/Sell, D-004). **Both** assets go through the existence, enabled, availability and staleness checks.
   - FR-3 Value = fromAmount × M_from ≥ 100,000 (`BELOW_MINIMUM`).
   - FR-4 Fee = ceil(fromAmount × 0.02, from dp). Source balance ≥ fromAmount + fee, else `INSUFFICIENT_BALANCE` with `required` = fromAmount + fee.
   - FR-5 Receive = floor(fromAmount × M_from ÷ M_to, to dp). Assumption (owner review): if receive rounds to 0 → `BELOW_MINIMUM`.
   - FR-6 Quote: pay, fee (source asset), receive. `prices` = `{rate, fromMarketToman, toMarketToman, executedPriceToman: null}`.
   - FR-7 Execute as TRADE-001, with ledger `CONVERT_PAY` (−fromAmount), `CONVERT_FEE` (−fee), `CONVERT_RECEIVE` (+receive), and `feeRevenueToman` = half-up(fee × M_from, 2 dp).
   - FR-8 **Max** = the largest `a` with a + ceil(a × 0.02) ≤ balance: start from floor(balance ÷ 1.02, dp) and step down one unit while the sum exceeds the balance (D-053).
   - FR-9 UI (Convert tab): from and to selects (20 assets, same asset not allowed), an amount input, Max, and a quote card showing the fee line. Review/Confirm as TRADE-001.
9. **Business rules:** B-011, D-004, D-007, D-050, D-051, D-052, D-053, D-054, plus all TRADE-001 rules.
10. **Input validation:** `fromAmount` > 0 with ≤ the source asset's dp. Codes are among the 20.
11. **Success scenarios:** 0.01 BTC → ETH (ETH $3,000; M_ETH 870,000,000) → fee `0.00020000` BTC, receive `0.15604510` ETH, BTC debited `0.01020000` in total, `feeRevenueToman` `2715184.74`.
12. **Failure scenarios:** TRADE-001's codes plus `SAME_ASSET`.
13. **Edge cases:** A balance of exactly 1 BTC → Max = `0.98039215` (fee `0.01960785`, total `1.00000000`). GOLD → SILVER uses 6 dp on both sides (D-095). Either price stale → `PRICE_STALE` with both codes listed if both are stale.
14. **Security requirements:** As TRADE-001.
15. **API dependencies:** As TRADE-001.
16. **Database dependencies:** As TRADE-001.
17. **Acceptance criteria:**
   - AC-1 The FR-11 example gives exactly the stated amounts and three ledger entries (`CONVERT_PAY`, `CONVERT_FEE`, `CONVERT_RECEIVE`).
   - AC-2 A BTC balance of `0.0101` converting `0.01` → `INSUFFICIENT_BALANCE` with `required` `"0.01020000"`.
   - AC-3 BTC → BTC → `SAME_ASSET`. BTC → TMN → `VALIDATION_ERROR`.
   - AC-4 The Max for a balance of 1 BTC is `0.98039215`, and executing it leaves a BTC balance of `0.00000000`.
18. **Testing requirements:** Unit: fee, receive and Max maths (AC-1, AC-4). Integration: AC-1 to AC-4 plus a price-change case. No E2E test: Convert is covered by integration tests instead (D-087).
19. **Dependencies on other features:** TRADE-001 (core), PRICE-002, WALLET-001.
20. **Estimated implementation effort:** ≈ 0.25 h backend (part of T-08).

---

## Admin

All admin endpoints require role ADMIN (AUTH-006). Every state change writes an audit record in the same transaction (ADMIN-005). There are no overview cards and no audit-log screen (D-086). Admins have no wallet (D-063).

### ADMIN-001 — User management

1. **Feature ID:** ADMIN-001
2. **Feature name:** User management
3. **Business objective:** Let the admin find users and stop misuse by blocking or removing accounts, without losing financial history (D-056, D-057).
4. **Description:** A searchable user list, a user detail page with balances, and Block, Unblock and soft-Delete actions. Admin accounts cannot be changed. No role changes exist.
5. **User stories:**
   - As an admin, I want to search users by email or username.
   - As an admin, I want to block a user so that they are logged out at once and cannot log in.
   - As an admin, I want to delete an account without breaking the ledger.
6. **Actors and permissions:** ADMIN.
7. **Preconditions:** Logged in as ADMIN.
8. **Functional requirements:**
   - FR-1 `GET /admin/users?search&status&page`: prefix match on `email` or `usernameLower`, case-insensitive. 20 per page, newest first. Assumption (owner review): DELETED users are hidden unless `status=DELETED` is requested.
   - FR-2 `GET /admin/users/:id`: the user plus balances in the same shape as `GET /wallet`.
   - FR-3 `POST /admin/users/:id/block`: status BLOCKED, `blockedAt` = now, every session of the user revoked, audit `USER_BLOCK`.
   - FR-4 `POST /admin/users/:id/unblock`: audit `USER_UNBLOCK`. Assumption (owner review): the status returns to ACTIVE if `emailVerifiedAt` is set, otherwise to PENDING_VERIFICATION.
   - FR-5 `DELETE /admin/users/:id`: soft delete: status DELETED, `deletedAt` = now, every session revoked. Balances, ledger and transactions are kept. Email and username stay taken. Audit `USER_DELETE` (D-057).
   - FR-6 Any action targeting a user with role ADMIN → 403 `CANNOT_MODIFY_ADMIN`. A DELETED user → `NOT_FOUND` for block, unblock and delete.
   - FR-7 No endpoint changes a role (D-056).
   - FR-8 The state change, the session revocations and the audit record happen in one transaction.
9. **Business rules:** D-056, D-057, D-062, D-086, A-09.
10. **Input validation:** `id` is an ObjectId. `search` is ≤ 254 chars and regex-escaped before use. `status` is one of the 4 statuses. `page` ≥ 1.
11. **Success scenarios:** The admin searches "ali" → opens the user → Block → the user's next request gets `ACCOUNT_BLOCKED`.
12. **Failure scenarios:** `NOT_FOUND`, `CANNOT_MODIFY_ADMIN`, `FORBIDDEN` (non-admin), `VALIDATION_ERROR`.
13. **Edge cases:** Blocking an already blocked user → 200, no change, no second audit record (Assumption, owner review). Deleting a blocked user → allowed. A deleted user tries to log in → `INVALID_CREDENTIALS` (AUTH-003).
14. **Security requirements:** Regex input is escaped (no ReDoS or injection). Revocation is immediate (A-09).
15. **API dependencies:** `GET /admin/users`, `GET /admin/users/:id`, `POST /admin/users/:id/block`, `POST /admin/users/:id/unblock`, `DELETE /admin/users/:id`.
16. **Database dependencies:** `users`, `sessions`, `balances`, `audit_logs`.
17. **Acceptance criteria:**
   - AC-1 Search `ALI` matches the email `ali@x.com` and the username `Ali_1`.
   - AC-2 After a block, every session of the user has `revokedAt` set and one `USER_BLOCK` audit record exists.
   - AC-3 After a delete, the user's ledger entry count is unchanged and INV-01 still holds.
   - AC-4 Blocking the admin account → 403 `CANNOT_MODIFY_ADMIN`.
   - AC-5 A USER calling any of these → 403 `FORBIDDEN`.
18. **Testing requirements:** Integration: AC-1 to AC-5.
19. **Dependencies on other features:** AUTH-006, WALLET-001, ADMIN-005, UI-004.
20. **Estimated implementation effort:** ≈ 0.20 h backend (part of T-09). Pages in T-15.

### ADMIN-002 — Toman top-up

1. **Feature ID:** ADMIN-002
2. **Feature name:** Toman top-up
3. **Business objective:** Let the admin add virtual Toman to a user, for example for class exercises, with a recorded reason (D-037, D-058).
4. **Description:** Credit only, never debit. A reason is required. At most 1,000,000,000 Toman per top-up. It creates an ADMIN_CREDIT transaction, a ledger entry and an audit record.
5. **User stories:**
   - As an admin, I want to give a student Toman, with a written reason, so that they can practise trading.
6. **Actors and permissions:** ADMIN.
7. **Preconditions:** The target is a USER whose status is not DELETED.
8. **Functional requirements:**
   - FR-1 `POST /admin/users/:id/credit {amount, reason}`.
   - FR-2 One transaction: a `transactions` record (type ADMIN_CREDIT, status SUCCESS, `toAsset` TMN, `toAmount`, `adminCredit {adminId, reason}`), a TMN credit with ledger `ADMIN_CREDIT`, and audit `ADMIN_CREDIT {amount, reason, transactionId}` → 201 Transaction.
   - FR-3 Allowed for ACTIVE and BLOCKED users only (06 §8, 08 §7). PENDING_VERIFICATION and DELETED → `NOT_FOUND`. An ADMIN target → `CANNOT_MODIFY_ADMIN`.
   - FR-4 The record appears in the user's history with its reason (WALLET-003).
   - FR-5 Assumption (owner review): there is no server-side duplicate protection (D-044 covers deposits and trades only). The UI disables the submit button while the request is pending.
   - FR-6 UI: a top-up dialog on the user detail page, with an amount (TMN, 2 dp, Persian digits accepted), a reason textarea, a confirmation step and a success toast.
9. **Business rules:** D-037, D-058, D-062.
10. **Input validation:** `amount` > 0, ≤ 1,000,000,000, ≤ 2 dp (`AMOUNT_OUT_OF_RANGE` / `VALIDATION_ERROR`). `reason` is 5–200 characters after trimming.
11. **Success scenarios:** A top-up of 10,000,000 with reason "تمرین کلاس" → the user's TMN +10,000,000.00.
12. **Failure scenarios:** `AMOUNT_OUT_OF_RANGE`, `VALIDATION_ERROR`, `NOT_FOUND`, `CANNOT_MODIFY_ADMIN`, `FORBIDDEN`.
13. **Edge cases:** Exactly 1,000,000,000 → allowed. 1,000,000,000.01 → `AMOUNT_OUT_OF_RANGE`. A blocked user can be credited but cannot log in to use it.
14. **Security requirements:** The admin ID comes from the session. Every top-up is traceable through the audit record and the ledger.
15. **API dependencies:** `POST /admin/users/:id/credit`.
16. **Database dependencies:** `transactions`, `balances`, `ledger_entries`, `audit_logs`.
17. **Acceptance criteria:**
   - AC-1 A valid top-up → TMN +amount, one `ADMIN_CREDIT` ledger entry, one audit record, all with the same `transactionId`.
   - AC-2 `1000000000.01` → 400 `AMOUNT_OUT_OF_RANGE`.
   - AC-3 A reason of 4 characters → 400 `VALIDATION_ERROR`.
   - AC-4 Forcing an error after the credit leaves no ledger entry and no audit record.
18. **Testing requirements:** Integration: AC-1 to AC-4, and INV-01 after top-ups.
19. **Dependencies on other features:** ADMIN-001, WALLET-001, ADMIN-005.
20. **Estimated implementation effort:** ≈ 0.15 h backend (part of T-09).

### ADMIN-003 — Asset enable/disable

1. **Feature ID:** ADMIN-003
2. **Feature name:** Asset enable/disable
3. **Business objective:** Let the admin take an asset out of trading, for example when its price source misbehaves, without touching anyone's balance (D-059).
4. **Description:** Toggle `enabled` per asset. A disabled asset is hidden from the price lists and cannot be traded. Balances stay visible in wallets.
5. **User stories:**
   - As an admin, I want to disable PEPE so that nobody can trade it until I enable it again.
6. **Actors and permissions:** ADMIN.
7. **Preconditions:** Logged in as ADMIN.
8. **Functional requirements:**
   - FR-1 `GET /admin/assets`: all 20 assets with `enabled` and current prices.
   - FR-2 `PATCH /admin/assets/:code {enabled}`: update and write audit `ASSET_ENABLE` or `ASSET_DISABLE` in one transaction. Assumption (owner review): setting the value it already has → 200 with no audit record.
   - FR-3 A disabled asset is absent from `GET /prices` and from the Market and Trade selects. Preview or execute → `ASSET_DISABLED`. The wallet still shows its balance and last price. Its chart → `NOT_FOUND` (PRICE-003 FR-8).
9. **Business rules:** D-059, D-062.
10. **Input validation:** `code` is one of the 20. `enabled` is a boolean.
11. **Success scenarios:** Disable PEPE → the price list no longer shows it → enable → it is back.
12. **Failure scenarios:** `NOT_FOUND`, `VALIDATION_ERROR`, `FORBIDDEN`.
13. **Edge cases:** A preview created before the disable and executed after → `ASSET_DISABLED`. Disabling USDT is allowed: USDT trading stops, and other assets are unaffected because the rate still comes from Wallex.
14. **Security requirements:** ADMIN only. Audited.
15. **API dependencies:** `GET /admin/assets`, `PATCH /admin/assets/:code`.
16. **Database dependencies:** `assets`, `audit_logs`.
17. **Acceptance criteria:**
   - AC-1 Disable BTC → `GET /prices` has 19 items, and a BTC preview → 409 `ASSET_DISABLED`.
   - AC-2 A user holding BTC still sees it in `GET /wallet` with `enabled: false`.
   - AC-3 One audit record per real change.
18. **Testing requirements:** Integration: AC-1 to AC-3.
19. **Dependencies on other features:** ASSET-001, PRICE-002, ADMIN-005, UI-004.
20. **Estimated implementation effort:** ≈ 0.08 h backend (part of T-09).

### ADMIN-004 — All-transactions monitoring

1. **Feature ID:** ADMIN-004
2. **Feature name:** All-transactions monitoring
3. **Business objective:** Let the admin see every user's activity and the simulated revenue per trade (D-045, D-061 as changed by D-086).
4. **Description:** One filterable, paginated list of all transactions across users, with user info and revenue fields. There are no overview cards (D-086).
5. **User stories:**
   - As an admin, I want to see all deposits and trades of one user, or of everyone on a given day.
6. **Actors and permissions:** ADMIN.
7. **Preconditions:** Logged in as ADMIN.
8. **Functional requirements:**
   - FR-1 `GET /admin/transactions?type&status&asset&userId&from&to&page` → Transaction + `user {id, username, email}` + `spreadRevenueToman` / `feeRevenueToman`, newest first, 20 per page.
   - FR-2 Assumption (owner review): the UI offers date presets (today, last 7 days, last 30 days, all; 11 §2.4) and sends `from` / `to` as UTC instants for Tehran-midnight boundaries. No date-picker library.
   - FR-3 The asset filter uses `assetCodes`. The user filter takes a user ID; it is set by the "view transactions" link on the user detail page.
9. **Business rules:** D-045, D-061, D-086, D-072.
10. **Input validation:** Enum checks on `type` and `status`. `asset` is one of the 20. `userId` is an ObjectId. `from` / `to` are ISO 8601, with `from` ≤ `to`.
11. **Success scenarios:** Filter by type=BUY and today → today's buys with their spread revenue.
12. **Failure scenarios:** `VALIDATION_ERROR`, `FORBIDDEN`.
13. **Edge cases:** No results → an empty state. Deleted users' transactions are still listed.
14. **Security requirements:** ADMIN only. Read-only.
15. **API dependencies:** `GET /admin/transactions`.
16. **Database dependencies:** `transactions`, `users`.
17. **Acceptance criteria:**
   - AC-1 Each filter alone and combined returns only matching rows.
   - AC-2 A BUY row includes `spreadRevenueToman`. A CONVERT row includes `feeRevenueToman`.
   - AC-3 Responds in < 300 ms with 10,000 seeded transactions (NFR-PERF-01).
18. **Testing requirements:** Integration: AC-1 to AC-3.
19. **Dependencies on other features:** WALLET-002, TRADE-001, TRADE-002, CONVERSION-001, ADMIN-002, UI-004.
20. **Estimated implementation effort:** ≈ 0.12 h backend (part of T-09).

### ADMIN-005 — Audit recording

1. **Feature ID:** ADMIN-005
2. **Feature name:** Audit recording
3. **Business objective:** Keep a permanent record of who did what in the admin panel (D-062). There is no screen for it (D-086).
4. **Description:** `AuditService.record` runs inside each admin action's transaction. Records are read only through the database.
5. **User stories:**
   - As the owner, I want every top-up, block, delete and asset change to be traceable to an admin and a time.
6. **Actors and permissions:** System, on behalf of an ADMIN.
7. **Preconditions:** An admin action from ADMIN-001 to ADMIN-003.
8. **Functional requirements:**
   - FR-1 `record(session, {adminId, action, targetType, targetId, details})` with the actions `USER_BLOCK`, `USER_UNBLOCK`, `USER_DELETE`, `ADMIN_CREDIT`, `ASSET_ENABLE`, `ASSET_DISABLE`.
   - FR-2 It is written in the same transaction as the action, so a failed action leaves no record.
   - FR-3 No endpoint and no screen read audit logs (D-086). No code path updates or deletes them.
9. **Business rules:** D-062, D-086.
10. **Input validation:** Internal: the action is from the enum and `targetId` is a string.
11. **Success scenarios:** Every successful admin action → exactly one record.
12. **Failure scenarios:** The action fails → no record.
13. **Edge cases:** A no-op action (ADMIN-001 §13, ADMIN-003 FR-2) → no record.
14. **Security requirements:** No public or admin read path in the MVP.
15. **API dependencies:** None.
16. **Database dependencies:** `audit_logs`.
17. **Acceptance criteria:**
   - AC-1 Each of the 6 actions creates exactly one record with the correct `adminId`, `action`, `targetId` and `createdAt`.
   - AC-2 A forced failure inside the action leaves no record.
18. **Testing requirements:** Integration: AC-1 and AC-2, as part of the ADMIN-001 to ADMIN-003 tests.
19. **Dependencies on other features:** ADMIN-001, ADMIN-002, ADMIN-003.
20. **Estimated implementation effort:** ≈ 0.05 h backend (part of T-09).

---

## Interface

Visual tokens, page layouts and copy are specified in `10-ui-ux-specification.md`. The features below define what must exist and how it is accepted.

### UI-001 — Design system, themes and layout

1. **Feature ID:** UI-001
2. **Feature name:** Design system, themes and layout
3. **Business objective:** A premium, consistent, glass-style Persian interface that works in dark and light themes and on phones (B-002, D-066 to D-070, D-091).
4. **Description:** Design tokens, glass surfaces, the Vazirmatn font, the RTL root, theme handling, the app shell (sidebar on desktop, bottom navigation on phones), shared UI states, and the API client with the shared refresh.
5. **User stories:**
   - As a user, I want the app to match my device's dark or light setting and let me switch.
   - As a phone user, I want easy bottom navigation.
6. **Actors and permissions:** All.
7. **Preconditions:** The frontend skeleton from T-01.
8. **Functional requirements:**
   - FR-1 Tokens (colours, radius, blur, spacing, typography) from 10, implemented as Tailwind theme values and CSS variables, with gold accents on deep navy (D-069).
   - FR-2 Vazirmatn as the only font (D-070). `<html lang="fa" dir="rtl">`.
   - FR-3 Theme: follows the system on first visit. A header toggle overrides it, and the choice is stored in localStorage (D-067).
   - FR-4 App shell: a right-hand sidebar at ≥ 768 px and a bottom navigation bar below 768 px (D-066). Polished at 375, 768 and 1280 px (NFR-COMP-02, D-091).
   - FR-5 Shared states: skeletons, empty states and toasts (D-073), built from shadcn/ui.
   - FR-6 The API client and refresh logic of 04 §11 (AUTH-004 FR-6, FR-7).
9. **Business rules:** D-066, D-067, D-068, D-069, D-070, D-073, D-091.
10. **Input validation:** None.
11. **Success scenarios:** A device in dark mode → the app opens dark → toggle to light → reload → still light.
12. **Failure scenarios:** None. If localStorage is unavailable, the system theme is used.
13. **Edge cases:** The system theme changes while the app is open and no override is stored → the app follows it.
14. **Security requirements:** Only the theme preference goes into localStorage. No tokens or personal data.
15. **API dependencies:** None (the client wrapper calls all of them).
16. **Database dependencies:** None.
17. **Acceptance criteria:**
   - AC-1 Body text on glass meets 4.5:1 contrast in both themes (NFR-A11Y-01).
   - AC-2 No horizontal page scroll at 375 px on any page.
   - AC-3 The theme choice survives a reload. With no choice stored, the system setting is followed.
   - AC-4 Below 768 px the bottom navigation is visible and the sidebar is not.
18. **Testing requirements:** Manual visual check at the 3 widths in both themes (T-20 checklist). Unit: the theme preference helper and the shared-refresh helper.
19. **Dependencies on other features:** None. All UI features depend on it.
20. **Estimated implementation effort:** ≈ 0.80 h (part of T-10).

### UI-002 — Public pages

1. **Feature ID:** UI-002
2. **Feature name:** Public pages
3. **Business objective:** Show visitors live prices and get them signed up (D-064, landing kept by D-091).
4. **Description:** Landing (`/`), public price list (`/prices`), Register (`/register`), Verify (`/verify`) and Login (`/login`).
5. **User stories:**
   - As a visitor, I want to see live prices before signing up.
   - As a visitor, I want a quick and clear sign-up.
6. **Actors and permissions:** Visitor. Logged-in users are redirected from the auth pages to their home page.
7. **Preconditions:** UI-001.
8. **Functional requirements:**
   - FR-1 Landing: a hero with the product name, a short description and Register/Login calls to action, a preview of the first 6 assets from `GET /prices`, and a short feature list. Assumption (owner review): the landing page and the footer state clearly that itcoin is a simulation using virtual money only.
   - FR-2 `/prices`: every enabled asset with Persian name, buy and sell prices in Toman, USD price and age label. Stale rows are greyed out (D-017). Refetched every 15 s (D-022).
   - FR-3 Register, Verify and Login forms with React Hook Form, matching the backend rules (AUTH-001 to AUTH-003). Server errors are shown as Persian messages next to the fields or as toasts.
   - FR-4 A Login answer of `EMAIL_NOT_VERIFIED` shows a link to `/verify` with a resend option.
9. **Business rules:** D-017, D-022, D-064, D-091, A-04.
10. **Input validation:** The client mirrors the AUTH-001 rules and converts Persian digits (UI-005).
11. **Success scenarios:** A visitor views prices → registers → verifies → logs in.
12. **Failure scenarios:** Each API error code has a Persian message (10).
13. **Edge cases:** Before the first price fetch → skeleton rows, then a "waiting for prices" note.
14. **Security requirements:** No tokens handled in page code (cookies only).
15. **API dependencies:** `GET /prices`, `/auth/*`.
16. **Database dependencies:** None.
17. **Acceptance criteria:**
   - AC-1 `/prices` shows 20 rows when all assets are enabled, refreshing every 15 s.
   - AC-2 A row whose `stale` is true is greyed out and shows its age.
   - AC-3 The full sign-up runs end to end (E2E flow 1).
18. **Testing requirements:** E2E flow 1. Manual check at 3 widths.
19. **Dependencies on other features:** UI-001, UI-005, AUTH-001 to AUTH-003, PRICE-002.
20. **Estimated implementation effort:** ≈ 0.70 h (T-11).

### UI-003 — User pages

1. **Feature ID:** UI-003
2. **Feature name:** User pages
3. **Business objective:** Give logged-in users everything they need in 5 pages (D-065).
4. **Description:** Dashboard, Market (with asset detail and chart), Trade (Buy, Sell and Convert tabs), Wallet (balances, deposit, result page and the gateway page) and History.
5. **User stories:**
   - As a user, I want to see my total portfolio value at a glance.
   - As a user, I want to trade and deposit with clear confirmations.
6. **Actors and permissions:** USER (ADMIN is redirected to `/admin`).
7. **Preconditions:** Logged in (`useMe`).
8. **Functional requirements:**
   - FR-1 Dashboard: the total value in Toman and a holdings list (amount, value). No portfolio chart (D-074).
   - FR-2 Market: the price list (like `/prices`) and `/market/[code]` with the asset's prices and the 24h/7d/30d chart (PRICE-003).
   - FR-3 Trade: Buy, Sell and Convert tabs (TRADE-001 FR-9, TRADE-002 FR-5, CONVERSION-001 FR-9), with Review → Confirm, re-confirmation on `PRICE_CHANGED`, and Max.
   - FR-4 Wallet: all balances (disabled assets marked), the Deposit dialog, `/wallet/deposit/result`, and the mock gateway page `/mock-gateway/[ref]` (WALLET-002).
   - FR-5 History: WALLET-003.
   - FR-6 `prices` and `wallet` queries refetch every 15 s while the page is visible (D-022). Mutations invalidate the `wallet` and `transactions` queries.
9. **Business rules:** D-022, D-048, D-053, D-065, D-073, D-074.
10. **Input validation:** Amount inputs accept Persian or Latin digits and at most the asset's dp (UI-005).
11. **Success scenarios:** Deposit → buy → sell → see both trades in History (E2E flows 2 and 3).
12. **Failure scenarios:** API errors become Persian toasts or field messages. `PRICE_CHANGED` shows the new quote and does not count as an error.
13. **Edge cases:** All prices stale → trade buttons disabled with an explanation. An empty wallet → an empty state with a Deposit call to action.
14. **Security requirements:** No client-side authority. The server rechecks everything.
15. **API dependencies:** `GET /wallet`, `GET /prices`, `GET /prices/:code/chart`, `/trades/*`, `/deposits/*`, `/mock-gateway/*`, `GET /transactions`.
16. **Database dependencies:** None.
17. **Acceptance criteria:**
   - AC-1 E2E flows 2 and 3 pass.
   - AC-2 On `PRICE_CHANGED`, the quote card updates and a second Confirm executes it.
   - AC-3 Max fills exactly the values defined in TRADE-001, TRADE-002 and CONVERSION-001.
   - AC-4 Every page has a skeleton, an empty state and an error state.
18. **Testing requirements:** E2E flows 2 and 3. Unit: the Max helpers and amount-input parsing. Manual check at 3 widths in both themes.
19. **Dependencies on other features:** UI-001, UI-005, WALLET-001 to WALLET-003, TRADE-001, TRADE-002, CONVERSION-001, PRICE-002, PRICE-003.
20. **Estimated implementation effort:** ≈ 1.60 h (T-12 0.55 + T-13 0.60 + T-14 0.45).

### UI-004 — Admin pages

1. **Feature ID:** UI-004
2. **Feature name:** Admin pages
3. **Business objective:** Give the admin simple screens for every admin feature (D-056 to D-063, D-086).
4. **Description:** `/admin` (the user list), `/admin/users/[id]` (detail, balances, actions, top-up), `/admin/assets` and `/admin/transactions`. There is no overview page and no audit screen.
5. **User stories:**
   - As an admin, I want to manage users, assets and transactions from one panel.
6. **Actors and permissions:** ADMIN (USER is redirected to `/dashboard`).
7. **Preconditions:** Logged in as ADMIN.
8. **Functional requirements:**
   - FR-1 The admin shell uses the same design system, with its own navigation: Users, Assets, Transactions.
   - FR-2 The user list has search, a status filter and pagination (ADMIN-001).
   - FR-3 User detail: profile, balances, Block/Unblock/Delete each behind a confirmation dialog, a Top-up dialog (ADMIN-002) and a link to that user's transactions.
   - FR-4 Assets: 20 rows, each with a switch (ADMIN-003).
   - FR-5 Transactions: the filters of ADMIN-004, with date presets (11 §2.4).
9. **Business rules:** D-056 to D-063, D-086.
10. **Input validation:** As the matching ADMIN features.
11. **Success scenarios:** The admin blocks a user, tops up another and disables an asset, all without leaving the panel.
12. **Failure scenarios:** API errors become Persian toasts.
13. **Edge cases:** Admin accounts in the list show no action buttons.
14. **Security requirements:** Server-side enforcement (AUTH-006). The UI only hides what the server would refuse anyway.
15. **API dependencies:** `/admin/*`.
16. **Database dependencies:** None.
17. **Acceptance criteria:**
   - AC-1 Every ADMIN-001 to ADMIN-004 action can be completed from the UI.
   - AC-2 Destructive actions (Block, Delete, Top-up) require a confirmation step.
   - AC-3 Usable at 375 px: tables scroll inside their own container (NFR-COMP-03).
18. **Testing requirements:** Manual check (no admin E2E, D-087). Backend behaviour is covered by integration tests.
19. **Dependencies on other features:** UI-001, UI-005, ADMIN-001 to ADMIN-004.
20. **Estimated implementation effort:** ≈ 0.55 h (T-15).

### UI-005 — Number and date formatting

1. **Feature ID:** UI-005
2. **Feature name:** Number and date formatting
3. **Business objective:** Show numbers and dates consistently and readably in an RTL Persian UI (D-023, D-071, D-072).
4. **Description:** Shared formatters and input parsers used by every page.
5. **User stories:**
   - As a user, I want prices with thousands separators and dates in the Persian calendar.
   - As a user, I want to type amounts with my Persian keyboard.
6. **Actors and permissions:** All.
7. **Preconditions:** None.
8. **Functional requirements:**
   - FR-1 Latin digits everywhere, with `,` thousands separators and `.` as the decimal point (D-071).
   - FR-2 Toman prices and amounts always show 2 dp, e.g. `13,711,682,937.00` followed by `تومان` (D-023).
   - FR-3 Crypto amounts show up to 8 dp with trailing zeros trimmed. Metals show up to 6 dp with trailing zeros trimmed, followed by `گرم` (D-095). USD shows 2 dp, or up to 8 dp with trailing zeros trimmed when the value is below $1 (D-023).
   - FR-4 Input parser: converts Persian (۰–۹) and Arabic-Indic (٠–٩) digits and the Persian decimal separator `٫` to Latin. Strips separators. Rejects more dp than the asset allows. Returns a decimal string, never a JavaScript number.
   - FR-5 Dates: Jalali calendar in Tehran time with Latin digits, via `Intl.DateTimeFormat('fa-IR-u-ca-persian-nu-latn', {timeZone: 'Asia/Tehran'})`, e.g. `1405/09/29 14:30` (D-072). No date library.
   - FR-6 Ages: Persian relative labels with Latin digits (e.g. `12 ثانیه پیش`).
   - FR-7 Numbers inside RTL text are wrapped in an LTR-isolated span so digits and signs never reorder.
9. **Business rules:** D-023, D-051, D-071, D-072.
10. **Input validation:** As FR-4.
11. **Success scenarios:** Typing `۱۲۳۴٫۵` in a Toman field → stored as `1234.5` and shown as `1,234.50`.
12. **Failure scenarios:** Invalid characters or too many decimals → an inline Persian error.
13. **Edge cases:** A pasted value with separators (`1,234,567`). An empty input. Negative signs are rejected (amounts are always positive).
14. **Security requirements:** None beyond input validation.
15. **API dependencies:** None.
16. **Database dependencies:** None.
17. **Acceptance criteria:**
   - AC-1 `formatToman("13711682937")` → `13,711,682,937.00`.
   - AC-2 `formatCrypto("0.00036465000")` → `0.00036465`. `formatCrypto("2.50000000")` → `2.5`.
   - AC-3 `parseAmount("۱۲۳۴٫۵", 2)` → `"1234.5"`. `parseAmount("1.234", 2)` → a too-many-decimals error.
   - AC-4 `formatDate("2026-12-20T11:00:00Z")` → `1405/09/29 14:30`.
18. **Testing requirements:** Unit tests for every formatter and parser (D-084).
19. **Dependencies on other features:** None. Used by every UI feature.
20. **Estimated implementation effort:** ≈ 0.20 h (part of T-10).
