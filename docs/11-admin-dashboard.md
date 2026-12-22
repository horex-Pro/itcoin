# itcoin: Admin Dashboard

Admin panel rules and pages. Style, formatting and states follow `10-ui-ux-specification.md`. Endpoints come from `06-api-specification.md` §8.

## 1. Access rules

| Rule | Source |
|---|---|
| Only role ADMIN can open `/admin*`. The backend enforces it on every `/admin/*` endpoint; USER tokens get `FORBIDDEN`. | NFR-SEC-07 |
| Admins log in through the normal `/login` page and land on `/admin`. A USER who opens `/admin` is sent to `/dashboard`. | A-11 |
| Admins have **no wallet** and cannot deposit or trade. User routes redirect them to `/admin`; wallet and trade endpoints return `FORBIDDEN`. | D-063 |
| Admin accounts cannot be blocked, deleted or topped up from the panel (`CANNOT_MODIFY_ADMIN`). Their rows show the badge «مدیر» and no action buttons. | 06 §8 |
| The first and only admin is created from `.env` at startup. There is no way to promote a user. | D-035, D-056 |
| Every state-changing admin action writes an audit record in the same transaction. There is no audit screen. | D-062, D-086 |

**Layout:** the same glass shell as the user app (10 §4), with its own navigation: «کاربران» (`/admin`) · «دارایی‌ها» (`/admin/assets`) · «تراکنش‌ها» (`/admin/transactions`). On phones these three items form the bottom navigation bar. Header: logo with the label «پنل مدیریت», theme toggle, logout.

## 2. Pages

### 2.1 Users list: `/admin`

| Item | Spec |
|---|---|
| Data | `GET /admin/users?search=&status=&page=` |
| Search | One box for email or username. Prefix match, case-insensitive. Debounced by 300 ms. Resets to page 1. |
| Status filter | همه · فعال (ACTIVE) · در انتظار تأیید (PENDING_VERIFICATION) · مسدود (BLOCKED) · حذف‌شده (DELETED) |
| Columns | Username, email (LTR), status badge, role badge, registration date (Jalali) |
| Pagination | 20 per page, numbered |
| Row click | `/admin/users/[id]` |
| Empty | «کاربری پیدا نشد.» |

### 2.2 User detail: `/admin/users/[id]`

| Item | Spec |
|---|---|
| Data | `GET /admin/users/:id`: profile, status, dates and balances (same shape as `GET /wallet`) |
| Profile card | Username, email, role, status, registered, verified, blocked and deleted dates (Jalali) |
| Balances card | TMN and every non-zero asset: amount, value in Toman, age |
| Link | «مشاهده تراکنش‌ها» → `/admin/transactions?userId=<id>` |

**Actions** (shown according to status; none for admins or DELETED users):

| Action | Shown when | Dialog | Endpoint | After success |
|---|---|---|---|---|
| Block «مسدود کردن» | ACTIVE or PENDING_VERIFICATION | Confirm: «کاربر از همه دستگاه‌ها خارج می‌شود و تا رفع مسدودی نمی‌تواند وارد شود.» | `POST /admin/users/:id/block` | Toast; status badge BLOCKED |
| Unblock «رفع مسدودی» | BLOCKED | Simple confirm | `POST /admin/users/:id/unblock` | Toast; badge ACTIVE. Assumption (owner review): an unverified user who was blocked goes back to PENDING_VERIFICATION, not ACTIVE. |
| Delete «حذف» | Any non-admin status except DELETED | Destructive dialog explaining: «حساب پنهان و ورود غیرفعال می‌شود. موجودی‌ها و سوابق مالی حفظ می‌شوند و ایمیل و نام کاربری آزاد نمی‌شوند.» The admin must **type the username** to enable the button. | `DELETE /admin/users/:id` | Toast; badge DELETED; all actions hidden. No undo (D-057). |
| Toman top-up «شارژ تومانی» | ACTIVE or BLOCKED | Amount (`AmountInput`, TMN, up to 2 dp, > 0, ≤ 1,000,000,000) and reason (textarea, 5–200 characters), then a summary step «شارژ {amount} تومان برای {username}» | `POST /admin/users/:id/credit` | Toast; balances refresh. The user sees it in history as «شارژ توسط مدیر» with the reason (D-058). |

Errors: `AMOUNT_OUT_OF_RANGE` and `VALIDATION_ERROR` inline in the dialog; `CANNOT_MODIFY_ADMIN` and `NOT_FOUND` as a toast.

### 2.3 Assets: `/admin/assets`

| Item | Spec |
|---|---|
| Data | `GET /admin/assets`: all 20 assets with `enabled` and current prices |
| Columns | Order, Persian name and code, kind (رمزارز / فلز), market, buy and sell price (Toman), age or `StaleBadge`, **enabled switch** |
| Disable | Confirm dialog: «این دارایی از فهرست بازار حذف و معامله آن متوقف می‌شود. موجودی کاربران حفظ می‌شود و در کیف پول آن‌ها نمایش داده می‌شود.» → `PATCH /admin/assets/:code {enabled: false}` |
| Enable | No confirmation → `PATCH /admin/assets/:code {enabled: true}` |
| Effect | Disabled assets disappear from `GET /prices` and therefore from the landing page, prices, market and trade selects. Preview and execute return `ASSET_DISABLED` (D-059). |

### 2.4 Transactions: `/admin/transactions`

| Item | Spec |
|---|---|
| Data | `GET /admin/transactions?type=&status=&asset=&userId=&from=&to=&page=` |
| Filters | Type (all five types), status (all five statuses), asset (20 + TMN), user (search box that looks up `/admin/users?search=` and picks one; prefilled from the `userId` query), date range |
| Date range | Presets: امروز · 7 روز گذشته · 30 روز گذشته · همه. Each is converted to Tehran-midnight `from`/`to` ISO values. Assumption (owner review): presets instead of a Jalali date picker, to avoid a new library. |
| Columns | Jalali date and time, user (username, links to detail), type, status, paid, received, fee, **spread revenue (Toman)** for Buy/Sell, **fee revenue (Toman)** for Convert, reason for admin credits |
| Pagination | 20 per page, newest first |
| Not included | No totals, overview cards or charts (D-086) |
| Empty | «تراکنشی با این فیلترها پیدا نشد.» |

## 3. Audit recording (D-062, D-086)

Recorded in `audit_logs` in the same database transaction as the action (05 §2.12):

| Action | `action` value | `details` |
|---|---|---|
| Block / unblock | `USER_BLOCK` / `USER_UNBLOCK` | `{previousStatus}` |
| Soft delete | `USER_DELETE` | `{previousStatus}` |
| Toman top-up | `ADMIN_CREDIT` | `{amount, reason, transactionId}` |
| Enable / disable asset | `ASSET_ENABLE` / `ASSET_DISABLE` | `{code}` |

There is **no audit screen** in the MVP. The owner can read the collection with a MongoDB client if needed.

## 4. What admins cannot do in the MVP

- Edit the 1% spread or 2% Convert fee. They are fixed in backend config (D-060).
- Promote a user to admin, or create, block or delete admins (D-056).
- Debit or remove Toman or any asset. Top-up is credit only (D-058).
- Restore a deleted user (D-057).
- See an overview dashboard or the audit log in the panel (D-086).
- Reset a user's password (D-033).
- Deposit, trade or hold a wallet (D-063).

## 5. States

| State | Behaviour |
|---|---|
| Loading | Table and card skeletons (10 §6) |
| Empty | Messages above |
| Action pending | The dialog's confirm button shows a spinner and is disabled, so double submits are not possible |
| Errors | API `message` in a toast, or inline for dialog fields |
| Stale prices | `StaleBadge` on the assets page; value columns on user detail show «—» for stale assets |

## 6. Acceptance criteria

| Page | Criteria |
|---|---|
| Access | A USER calling any `/admin/*` endpoint gets 403 `FORBIDDEN`. A USER opening `/admin` in the browser is redirected to `/dashboard`. An ADMIN opening `/dashboard` is redirected to `/admin`. |
| Users list | Searching `ali` matches users whose email or username starts with `ali`, ignoring case. The status filter and pagination (20 per page) combine correctly. Admin rows show no actions. |
| Block | After blocking, the user's next API request with an existing access token returns `ACCOUNT_BLOCKED`, their refresh fails, and their login returns `ACCOUNT_BLOCKED`. One `USER_BLOCK` audit record exists. |
| Delete | After deleting, login returns `INVALID_CREDENTIALS`, all sessions are revoked, balances and ledger entries are unchanged, and registering again with the same email returns `EMAIL_TAKEN`. One `USER_DELETE` audit record exists. |
| Top-up | 1,000,000,000.00 is accepted. 1,000,000,000.01, 0 and 4-character reasons are rejected. A success creates exactly one ADMIN_CREDIT transaction, one ledger entry and one audit record, and the user's TMN balance rises by exactly the amount. |
| Assets | After disabling BTC, `GET /prices` has 19 items, BTC previews return `ASSET_DISABLED`, and users' BTC balances still appear in `GET /wallet` with `enabled: false`. Re-enabling restores all of this. |
| Transactions | Each filter and the date presets narrow the list correctly. Revenue columns show the stored `spreadRevenueToman` and `feeRevenueToman` values. 20 rows per page, newest first. |
