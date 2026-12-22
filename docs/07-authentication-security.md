# itcoin: Authentication and Security

Rules come from D-024 to D-036, as changed by D-088 (no per-email lockout) and D-089 (no refresh-token reuse detection). Endpoints and error codes match `06-api-specification.md`. Collections match `05-database-design.md`.

## 1. Registration (AUTH-001)

| Field | Rule |
|---|---|
| `username` | 3–20 characters, `[A-Za-z0-9_]` only. Unique, compared case-insensitively through `usernameLower` (D-034). Stored as typed. |
| `email` | Trimmed and lowercased before validation and storage. Valid email format, max 254 chars. Unique (D-034). |
| `password` | 8–72 characters, with at least one letter and at least one digit (D-031). 72 is bcrypt's input limit. |

Flow:
1. Validate the body (`VALIDATION_ERROR`).
2. Check uniqueness: `EMAIL_TAKEN` (409), then `USERNAME_TAKEN` (409). The unique indexes are the final guard: a duplicate-key error maps to the same codes.
3. Hash the password with bcrypt (§9). Create the user with `role: USER`, `status: PENDING_VERIFICATION`.
4. Create an OTP (§2) and email it. Return 201 `{userId, email}`.
5. If sending the email fails, the user still exists. The response is still 201, and the error is logged. The user can use **resend**.

## 2. Email verification codes (AUTH-002)

| Rule | Value | Decision |
|---|---|---|
| Format | 6 digits, `000000`–`999999`, zero-padded, from a cryptographically secure random source (Node `crypto.randomInt`) | D-029 |
| Storage | Only `SHA-256(userId + ":" + code)` in `email_otps.codeHash`. The code itself is never stored | D-029, NFR-SEC-02 |
| Lifetime | 10 minutes from creation (`expiresAt`) | D-029 |
| Wrong tries | Each wrong code increments `failedAttempts`. At 5 the code is cancelled (`consumedAt` set); further tries answer `OTP_EXPIRED` | D-029 |
| Resend spacing | At least 60 s after the newest code for that user; otherwise `OTP_RESEND_TOO_SOON` with `retryAfterSeconds` | D-029 |
| Resend volume | At most 5 codes per user in any rolling hour, counted from `email_otps.createdAt`; otherwise `OTP_RESEND_LIMIT` | D-029 |
| Supersede | Creating a new code sets `consumedAt` on every older unconsumed code. Only the newest code can be used | D-029 |
| Cleanup | TTL index removes OTP documents 24 h after creation (05 §2.2) | – |

`POST /auth/verify-email {email, code}`:
1. Find the user by email. No user, or a BLOCKED or DELETED user → `NOT_FOUND`. A user who is already ACTIVE gets 200 `{verified: true}` with no change, so a repeated submit is harmless. Assumption (owner review), aligned with 02 AUTH-002.
2. Take the newest OTP for the user. None, consumed or expired → `OTP_EXPIRED`.
3. Compare hashes with a constant-time comparison. On mismatch: increment `failedAttempts`, then answer `OTP_INVALID` with `details.attemptsLeft` (or `OTP_EXPIRED` if this was the 5th wrong try).
4. On match: set `consumedAt`, set the user `ACTIVE` and `emailVerifiedAt`. Answer 200. The user then goes to Login (A-04; no automatic login).

`POST /auth/otp/resend {email}` always answers 200 `{sent: true}` for an unknown email or a user who is not PENDING_VERIFICATION, so it cannot be used to discover accounts. The spacing and volume limits apply only to real pending users.

### Email message (Nodemailer, D-024)

| Part | Content |
|---|---|
| From | `SMTP_FROM` from `.env` |
| Subject | `کد تأیید itcoin` |
| Body (plain text and simple HTML) | `کد تأیید شما: 123456` · `این کد تا 10 دقیقه معتبر است.` · `اگر شما در itcoin ثبت‌نام نکرده‌اید، این ایمیل را نادیده بگیرید.` (Latin digits, D-071) |

Modes:

| `NODE_ENV` | Behaviour |
|---|---|
| `development` | Sends through SMTP **and** logs one line: `[DEV] OTP for <email>: <code>`. This is the only place a code may appear in logs (NFR-OBS-02). |
| `test` | Nothing is sent. Messages go to an in-memory inbox that tests read (D-090). |
| `production` | Sends through SMTP only. Not used in the MVP (D-010), but the code path must not log codes. |

## 3. Login (AUTH-003)

`POST /auth/login {email, password}`, checked in this order:

| Check | Result |
|---|---|
| No user with that email, or status `DELETED` | `INVALID_CREDENTIALS` (401) |
| Password does not match (bcrypt compare) | `INVALID_CREDENTIALS` (401) |
| Status `PENDING_VERIFICATION` | `EMAIL_NOT_VERIFIED` (403). The UI offers resend (D-030). |
| Status `BLOCKED` | `ACCOUNT_BLOCKED` (403) |
| Status `ACTIVE` | Create a session (§4), set both cookies (§5), answer 200 `{user}` |

- The password is checked **before** the status. Status-specific answers therefore go only to someone who knows the password.
- For an unknown email, the server still runs one bcrypt compare against a fixed dummy hash, so response time does not reveal whether an account exists.
- There is **no per-email lockout** (D-088). Guessing is limited by the throttler (§8).

## 4. Tokens and sessions (AUTH-004)

| Token | Format | Lifetime | Stored server-side |
|---|---|---|---|
| Access | JWT signed with HS256 using `JWT_ACCESS_SECRET` (at least 32 characters; the app refuses to start otherwise). Claims: `sub` (user ID), `role`, `sid` (session ID), `iat`, `exp`. | 15 minutes (D-025) | No (stateless signature), but every request also checks the session (§6) |
| Refresh | Opaque: 32 random bytes from a secure source, base64url-encoded. Not a JWT. | Until the session expires (below) | `sessions.refreshTokenHash` = SHA-256 of the token (D-027) |

Session rules:
- Login creates one `sessions` document (`_id` = `sid`). Several sessions per user are allowed, one per device or browser (D-028).
- `sessions.expiresAt` = login time + 30 days. **Assumption (owner review), A-12:** the 30 days count from login and are **not** extended by refreshes, so every user logs in again at least once a month.
- A session is valid only if `revokedAt` is null and `expiresAt` is in the future. A TTL index removes expired sessions (05 §2.3).

### Refresh with rotation (D-027, D-089)

`POST /auth/refresh` (the browser sends the refresh cookie only to `/api/v1/auth/*`):
1. Hash the cookie value and find the session by `refreshTokenHash`.
2. Not found, revoked or expired → `INVALID_REFRESH` (401) and both cookies are cleared.
3. The user is not ACTIVE: BLOCKED → `ACCOUNT_BLOCKED`; DELETED → `INVALID_REFRESH`.
4. Generate a new refresh token. In **one conditional update**, replace the hash, but only if the stored hash still equals the old one. Set `lastRefreshedAt`. If no document matched, a parallel refresh won the race: answer `INVALID_REFRESH`.
5. Issue a new access token with the same `sid`. Set both cookies. Answer 204.

The old refresh token stops working immediately because its hash is gone. **There is no reuse detection (D-089):** presenting an old, rotated token is simply rejected with `INVALID_REFRESH`, and the session it came from is **not** ended.

The frontend shares one in-flight refresh promise, so parallel 401 responses trigger only one refresh (04 §4.2). This avoids losing the race in step 4.

## 5. Cookies (D-026)

| Cookie | Value | httpOnly | SameSite | Secure | Path | Max-Age |
|---|---|---|---|---|---|---|
| `access_token` | access JWT | yes | Lax | `false` on local `http://`; `true` whenever served over HTTPS (`COOKIE_SECURE` env) | `/` | 900 s (15 min) |
| `refresh_token` | opaque refresh token | yes | Lax | same as above | `/api/v1/auth` | seconds remaining until `sessions.expiresAt` |

- No `Domain` attribute, so the cookies are host-only for `localhost`. Pages on `localhost:3000` send them to `localhost:4000` because cookies ignore the port, and both are the same site.
- Clearing a cookie means setting it with the same name, path and flags and `Max-Age=0`.
- No token is ever placed in a response body, in localStorage or in a URL (NFR-SEC-03).

## 6. Logout and guards

### Logout (AUTH-005)
`POST /auth/logout`: set `revokedAt` on the current session (`sid` from the access token), clear both cookies, answer 204. Only this device's session ends (D-028). If the access token is missing or invalid, the server still clears the cookies, answers `UNAUTHENTICATED`, and the frontend treats the user as logged out.

### AuthGuard (every User and Admin endpoint)

| Step | Failure |
|---|---|
| 1. Read the `access_token` cookie | Missing → `UNAUTHENTICATED` |
| 2. Verify signature and algorithm (HS256 only) | Invalid → `UNAUTHENTICATED`; expired → `TOKEN_EXPIRED` |
| 3. Load the session `sid`: must belong to `sub`, not revoked, not expired | Otherwise → `UNAUTHENTICATED` |
| 4. Load the user `sub` | `BLOCKED` → `ACCOUNT_BLOCKED`; `DELETED` or missing → `UNAUTHENTICATED`; not `ACTIVE` → `UNAUTHENTICATED` |
| 5. Attach `{userId, role, sessionId}` to the request (`@CurrentUser()`) | – |

Steps 3 and 4 run on **every request** (A-09). Blocking, deleting and logging out therefore take effect at once, not after the 15-minute access lifetime. The cost is two indexed reads per request, which is acceptable locally (NFR-PERF-01).

### RolesGuard

| Endpoint group | Allowed role | Other role gets |
|---|---|---|
| `/wallet`, `/transactions`, `/deposits/*`, `/trades/*` | USER | `FORBIDDEN` (admins have no wallet, D-063) |
| `/admin/*` | ADMIN | `FORBIDDEN` |
| `/auth/me`, `/auth/logout` | USER or ADMIN | – |
| `/auth/register`, `/auth/verify-email`, `/auth/otp/resend`, `/auth/login`, `/auth/refresh`, `/prices*`, `/mock-gateway/*` | Public | – |

Every check is on the server. Hiding a page in the frontend is only for convenience (NFR-SEC-07).

## 7. Admin account (AUTH-006, D-035)

- At every startup, if no user has the email `ADMIN_EMAIL`, create one with `ADMIN_USERNAME`, a bcrypt hash of `ADMIN_PASSWORD`, `role: ADMIN`, `status: ACTIVE` and `emailVerifiedAt` set.
- If that email already exists, change **nothing**: no password reset, no role change.
- `ADMIN_PASSWORD` must meet the password rule (§1), or the app refuses to start.
- There is no public way to become an admin and no UI to promote users (D-056).
- Admins cannot be blocked or deleted through the API (`CANNOT_MODIFY_ADMIN`).

## 8. Rate limits (@nestjs/throttler, D-032, D-088)

In-memory, per client IP. Counters reset when the backend restarts, which is acceptable locally (D-032).

| Scope | Limit | Over the limit |
|---|---|---|
| Global default (every endpoint) | 120 requests / minute | `RATE_LIMITED` (429) |
| `POST /auth/register` | 5 / minute | `RATE_LIMITED` |
| `POST /auth/login` | 10 / minute | `RATE_LIMITED` |
| `POST /auth/verify-email` | 10 / minute | `RATE_LIMITED` |
| `POST /auth/otp/resend` | 5 / minute (in addition to the per-user rules in §2) | `RATE_LIMITED` |
| `POST /auth/refresh` | 30 / minute | `RATE_LIMITED` |

There is **no per-email login lockout** (D-088). In test mode the limits stay on, but tests that need many calls use a fresh IP key or a raised limit from test config.

## 9. Passwords (D-031)

- bcrypt with cost from `BCRYPT_ROUNDS`, default **12**. Tests may set 4 to stay fast. The app refuses values below 4 or above 15.
- Hashes are never returned by any endpoint or written to logs.
- Changing a password is not in the MVP. Neither is "forgot password" (D-033).

## 10. Block and delete (D-056, D-057)

| Action | Effect on the user | Effect on sessions |
|---|---|---|
| Block | `status: BLOCKED`, `blockedAt` set. Login answers `ACCOUNT_BLOCKED`. | All sessions get `revokedAt` in the same transaction. The next request fails at once (§6). |
| Unblock | `status: ACTIVE`, `blockedAt: null` | None. The user logs in again. |
| Soft delete | `status: DELETED`, `deletedAt` set. Login answers `INVALID_CREDENTIALS`. Email and username stay taken. Balances and ledger are kept. | All sessions revoked |

Each action writes an audit record (D-062, D-086).

## 11. CSRF, CORS and transport

| Measure | Why it is enough here |
|---|---|
| `SameSite=Lax` on both cookies | Browsers do not send them on cross-site POST, PATCH or DELETE requests, which blocks classic CSRF. |
| CORS allow-list = `FRONTEND_ORIGIN` only (`http://localhost:3000`), `credentials: true` | Other origins cannot read responses or send credentialed non-simple requests. |
| JSON-only bodies (`Content-Type: application/json` required; others → 415) | A plain HTML form cannot send JSON, and a cross-site JSON request needs a CORS preflight, which fails. |
| State changes only with POST, PATCH or DELETE | GET is always safe to repeat. |
| Local HTTP only (D-010) | `Secure` is false locally. If itcoin is ever served over HTTPS, `COOKIE_SECURE=true` is required. |

## 12. Threats and mitigations

| Threat | Mitigation |
|---|---|
| Password guessing | Throttler (§8); bcrypt cost 12; generic `INVALID_CREDENTIALS`. Accepted gap: no per-email lockout (D-088). |
| Account enumeration | Generic login error for an unknown email or a deleted account; dummy bcrypt compare; resend answers the same for unknown emails. Accepted gap: register reveals `EMAIL_TAKEN`, which is needed for usability. |
| OTP brute force | 6 digits, 5 tries per code, 10-minute lifetime, resend limits, throttler. |
| Stolen database dump | Only hashes of passwords (bcrypt), OTPs (SHA-256) and refresh tokens (SHA-256). |
| XSS stealing tokens | httpOnly cookies. No tokens in JavaScript-readable storage (D-026). |
| CSRF | SameSite=Lax, CORS allow-list, JSON-only (§11). |
| Stolen access token | 15-minute lifetime (D-025); session and status checked on every request (§6). |
| Stolen refresh token | Rotation makes a stolen token useless once the real user refreshes. Accepted gap: without reuse detection (D-089), whoever refreshes first keeps the session until logout, block or the 30-day expiry. |
| Blocked user keeps using a token | The guard checks status on every request (A-09). |
| Privilege escalation | Role from the database-backed guard; no promotion endpoint; admin seed never overwrites. |
| Mass assignment | Validation whitelist; unknown fields rejected (NFR-SEC-05). |
| Secrets in the repository | `.env` git-ignored; `.env.example` holds placeholders only (NFR-SEC-08). |
| Leaky errors | Error envelope only; no stack traces or hashes (NFR-SEC-09). |

## 13. Not in the MVP

| Item | Priority | Decision |
|---|---|---|
| Forgot / reset password | P2 | D-033 |
| Change password, change email | P2 | – |
| Per-email login lockout | Cut | D-088 |
| Refresh-token reuse detection | Cut | D-089 |
| "Log out everywhere" button, session list | P3 | D-028 |
| Two-factor authentication | P3 | – |
| Security headers library (for example helmet) | P3 | B-013 (no unapproved libraries) |
