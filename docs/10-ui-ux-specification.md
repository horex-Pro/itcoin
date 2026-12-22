# itcoin: UI/UX Specification

Covers the user-facing app, public pages and the mock gateway page. Admin pages: `11-admin-dashboard.md`. Routes match `04-system-architecture.md` §2 and §11. Endpoints and error codes match `06-api-specification.md`.

## 1. Principles

1. **Persian, right-to-left.** The root element has `lang="fa"` and `dir="rtl"` (NFR-L10N-01). Every user-facing string is Persian.
2. **Premium and minimal.** Glass surfaces on a deep navy background with gold accents (D-069). Few colours, lots of space, one primary action per screen.
3. **Numbers first.** Prices and balances are the largest, clearest text on each screen. They use tabular digits so they don't jump when they update.
4. **Honest data.** Every price shows its age. Stale prices are greyed and can't be traded (D-017).
5. **Teaching-friendly components.** shadcn/ui primitives plus a small set of named custom components (§10). No one-off styling inside pages; pages compose components.

## 2. Style guide (D-068, D-069)

### 2.1 Colour tokens

Defined once as CSS variables and mapped into Tailwind. Components use tokens only, never raw hex values.

| Token | Dark theme | Light theme | Use |
|---|---|---|---|
| `bg` | `#0B1226` | `#F4F6FB` | Page background |
| `bg-glow` | radial gold glow, `rgba(212,168,75,0.12)`, top-start corner | radial gold glow, `rgba(212,168,75,0.10)` | Decorative layer behind content |
| `glass` | `rgba(255,255,255,0.06)` | `rgba(255,255,255,0.65)` | Cards, nav, tables |
| `glass-strong` | `rgba(255,255,255,0.10)` | `rgba(255,255,255,0.85)` | Dialogs, menus, toasts |
| `glass-border` | `rgba(255,255,255,0.12)` | `rgba(11,18,38,0.08)` | 1 px border on glass |
| `text-primary` | `#F5F7FA` | `#0B1226` | Body text, numbers |
| `text-secondary` | `#A9B4C8` | `#4A5570` | Labels, captions |
| `accent` (gold) | `#D4A84B` | `#B8892E` | Primary buttons, active nav, focus ring, chart line |
| `accent-hover` | `#E5BE66` | `#A0761F` | Hover/pressed primary |
| `accent-foreground` | `#0B1226` | `#0B1226` | Text on gold |
| `success` | `#22C55E` | `#15803D` | SUCCESS status, buy actions |
| `danger` | `#EF4444` | `#B91C1C` | Errors, sell actions, destructive admin actions |
| `warning` | `#F59E0B` | `#B45309` | Stale banner, PENDING status |
| `stale` | `#64748B` | `#94A3B8` | Stale badge; stale rows also drop to 60% opacity |

**Contrast rule (NFR-A11Y-01):** body text on glass must reach 4.5:1 in both themes. Check against the *effective* colour (glass over `bg`). If a pair fails, darken or lighten the text token, never the surface.

### 2.2 Glass, radius, spacing and shadow

| Property | Value |
|---|---|
| Backdrop blur | Cards 16 px, navigation 20 px, dialogs 24 px |
| Blur fallback | When `backdrop-filter` is unsupported (`@supports not`), glass becomes opaque: dark `#131B33`, light `#FFFFFF` |
| Border | 1 px `glass-border` on every glass surface |
| Radius | Cards and dialogs 16 px · inputs and buttons 12 px · badges full pill |
| Spacing | 4 px scale (4, 8, 12, 16, 24, 32, 48). Card padding 24 px on desktop, 16 px on phones |
| Shadow | Dark `0 8px 32px rgba(0,0,0,0.35)` · light `0 8px 24px rgba(11,18,38,0.08)` |
| Focus ring | 2 px `accent`, 2 px offset, always visible on keyboard focus |

### 2.3 Typography (D-070)

Font: **Vazirmatn** (Google Fonts, variable). Fallback: `Tahoma, sans-serif`.

| Style | Size (desktop / phone) | Weight | Line height |
|---|---|---|---|
| Hero (landing) | 40 / 28 px | 700 | 1.3 |
| H1 | 32 / 24 px | 700 | 1.3 |
| H2 | 24 / 20 px | 700 | 1.3 |
| H3 | 20 / 18 px | 500 | 1.4 |
| Body | 16 px | 400 | 1.6 |
| Body small | 14 px | 400 | 1.6 |
| Caption | 12 px | 400 | 1.5 |
| Price (large) | 24 / 20 px | 700, tabular numbers | 1.2 |

All numeric text uses `font-variant-numeric: tabular-nums`.

### 2.4 Motion

- Transitions 150–200 ms, ease-out: hover, press, dialog fade and scale (0.98 → 1), tab underline.
- Skeleton shimmer at 1.5 s per cycle.
- No price-flash animation on updates.
- With `prefers-reduced-motion: reduce`, transitions and shimmer are turned off. Skeletons stay as static blocks.

## 3. Theme (D-067)

1. On first visit the theme **follows the device setting** (`prefers-color-scheme`).
2. A **toggle in the header** (sun/moon icon, label «حالت روشن» / «حالت تیره») overrides it.
3. The choice is **remembered** in `localStorage`. Every read and write is wrapped in try/catch; if storage fails, the theme follows the device.
4. **No flash on load:** the theme class is set before first paint, by next-themes (D-098) or an equivalent inline script in the root layout.
5. The mock gateway page ignores the theme and is always light (§5.11).

## 4. Routes and navigation

| Route | Access | Page |
|---|---|---|
| `/` | Public | Landing (D-064) |
| `/prices` | Public | Public price list |
| `/login` · `/register` · `/verify` | Public | Auth pages |
| `/dashboard` | User | Portfolio |
| `/market` · `/market/[code]` | User | Market list · asset detail with chart |
| `/trade` | User | Buy / Sell / Convert tabs (query `?type=BUY\|SELL\|CONVERT&asset=<code>` pre-selects) |
| `/wallet` · `/wallet/deposit/result` | User | Balances and deposit · deposit result |
| `/history` | User | Transaction history |
| `/mock-gateway/[ref]` | Public | Mock payment gateway (outside the app shell) |
| `/admin` · `/admin/users/[id]` · `/admin/assets` · `/admin/transactions` | Admin | See 11. No overview page and no audit page (D-086). |

**Redirect rules:** unauthenticated → `/login`. Logged-in visitors on `/login` or `/register` → their home. USER on `/admin*` → `/dashboard`. ADMIN on user routes → `/admin` (D-063, A-11).

**Layout (D-066, NFR-COMP-02):**

| Width | Navigation |
|---|---|
| ≥ 1024 px | Glass sidebar on the right (start side in RTL) with logo, 5 items and the user menu |
| 768–1023 px | Icon-only sidebar with tooltips. Assumption (owner review): D-066 only names desktop and phone. |
| < 768 px | Fixed bottom navigation bar with 5 icons and labels; header keeps the logo, theme toggle and user menu |

User nav items, in order: داشبورد · بازار · معامله · کیف پول · تاریخچه.
Public header: logo «itcoin», «قیمت‌ها», «ورود», «ثبت‌نام» (primary), theme toggle.
Layouts are polished at 375, 768 and 1280 px. The page never scrolls sideways; wide tables scroll inside their own card (NFR-COMP-03).

## 5. Pages

Every data page has the four states from §6: loading (skeleton), empty, error and data.

### 5.1 Landing `/` (D-064)

- **Hero:** headline and one line explaining that itcoin is a practice exchange with virtual money (no real money, D-002). Primary CTA «ثبت‌نام» and secondary «مشاهده قیمت‌ها».
- **Live mini price list:** the first 6 enabled assets by sort order, from `GET /prices`, refetched every 15 s (D-022). Columns: name, buy price, sell price, age. Assumption (owner review): 6 assets.
- **Three short feature cards:** live prices, Buy/Sell/Convert, safe practice. Footer note: «itcoin یک صرافی آزمایشی است و با پول واقعی کار نمی‌کند.»

### 5.2 Public prices `/prices`

The same table as the market list (§5.5), without trade buttons. A banner offers «برای معامله ثبت‌نام کنید» with a link to `/register`.

### 5.3 Register `/register` and Login `/login`

| Page | Fields | Behaviour |
|---|---|---|
| Register | Username (3–20, `[A-Za-z0-9_]`, LTR input), email (LTR), password (≥ 8, at least one letter and one digit, show/hide toggle) (D-031, D-034) | `POST /auth/register` → `/verify?email=…`. Field errors inline; `EMAIL_TAKEN` and `USERNAME_TAKEN` on their fields. |
| Login | Email, password | `POST /auth/login` → `/dashboard` (USER) or `/admin` (ADMIN). `EMAIL_NOT_VERIFIED` shows a link to `/verify` that also triggers a resend. `ACCOUNT_BLOCKED` shows its message with no retry button. |

No "forgot password" link (D-033).

### 5.4 Verify email `/verify`

- Shows the email address and **6 single-digit boxes** in LTR order: auto-advance, backspace to the previous box, paste of a full code, Persian digits converted to Latin.
- Submits automatically when all 6 are filled: `POST /auth/verify-email`.
- Resend button «ارسال دوباره کد» is disabled for 60 seconds with a visible countdown (D-029). It calls `POST /auth/otp/resend`.
- Errors: `OTP_INVALID` shows the attempts left; `OTP_EXPIRED` asks for a new code; `OTP_RESEND_TOO_SOON` resets the countdown to `retryAfterSeconds`; `OTP_RESEND_LIMIT` disables resend with its message.
- On success: go to `/login` with a success toast (A-04).

### 5.5 Market `/market`

- Data: `GET /prices`, every 15 s. Enabled assets only (D-059).
- Columns: asset (icon placeholder, Persian name, code), **buy price** (Toman), **sell price** (Toman), **USD price**, **age** («به‌روزرسانی: 12 ثانیه پیش»). No 24-hour change (A-10).
- Stale rows: 60% opacity, `StaleBadge` «قیمت به‌روز نیست» and no trade buttons (D-017).
- If the rate is stale, a warning banner at the top: «نرخ تبدیل به‌روز نیست؛ معاملات موقتاً متوقف است.»
- Row click → `/market/[code]`. On phones the table becomes a card list.

### 5.6 Asset detail `/market/[code]`

- Header: name, code, unit (گرم for metals), buy, sell and USD price, age, and buttons «خرید» / «فروش» linking to `/trade?type=…&asset=…`.
- **Chart (D-018):** Chart.js line chart of the USD price, with tabs «24 ساعت» · «7 روز» · «30 روز». Data from `GET /prices/:code/chart?range=`. Gold line colour. x-axis labels in Jalali date/time; tooltip shows the Jalali time and the USD value.
- Gold and silver 24 h: a caption «نمودار 24 ساعته طلا و نقره در روز اول راه‌اندازی کامل می‌شود.» while fewer than 288 points exist (D-081).
- USDT: no chart. A note «قیمت تتر همیشه 1 دلار است؛ برای آن نمودار نمایش داده نمی‌شود.» (A-05, `CHART_NOT_AVAILABLE`).

### 5.7 Dashboard `/dashboard`

- **Total value** in Toman, large, from `GET /wallet` `totalValueToman`. If any non-zero holding is stale, a caption: «ارزش برخی دارایی‌ها به‌دلیل به‌روز نبودن قیمت محاسبه نشد.»
- **Holdings:** non-zero balances only, including TMN, with amount, value in Toman and age.
- **Quick actions:** «واریز» → `/wallet`, «خرید» → `/trade?type=BUY`, «تبدیل» → `/trade?type=CONVERT`.
- Empty state (no holdings): «هنوز دارایی ندارید. با واریز تومان شروع کنید.» with a deposit button.
- No portfolio chart (D-074).

### 5.8 Trade `/trade`

Three tabs: «خرید» · «فروش» · «تبدیل» (D-004). Forms use React Hook Form with client-side rules that match the server. The server is always the final authority.

| Tab | Inputs (D-049) | Max button (D-053) |
|---|---|---|
| Buy | Asset (enabled, non-stale assets), Toman to spend | TMN balance |
| Sell | Asset, asset amount | Asset balance |
| Convert | From asset, to asset (cannot be the same), from amount | Largest `a` with `a + ceil(a × 0.02) ≤ balance`, per 08 §6.5 |

Each form shows: available balance, current buy, sell or market prices with their age, the hint «حداقل ارزش معامله: 100,000 تومان» (D-052), and for Convert the line «کارمزد 2% از دارایی مبدأ، علاوه بر مقدار تبدیل» (D-050).

**Flow:**
1. «بررسی» (Review) → `POST /trades/preview`. Errors (`BELOW_MINIMUM`, `INSUFFICIENT_BALANCE`, `PRICE_STALE`, `ASSET_DISABLED`, `SAME_ASSET`) appear inline under the relevant field.
2. A **review dialog** shows you pay, fee (Convert), you receive, the price used and the value in Toman. Buttons «تأیید» / «انصراف». No countdown: the preview is not a price lock (D-048).
3. «تأیید» → `POST /trades/execute` with `previewId` and the exact `prices` from the quote shown. The button is disabled while the request runs.
4. **`PRICE_CHANGED`:** the dialog switches to a "price changed" view showing **old vs new** price and **old vs new** amount received, with «تأیید با قیمت جدید» and «انصراف». Confirming sends execute again with the new prices. This can repeat (D-048, F-007).
5. **Success:** success toast, the dialog closes, the form resets, and `wallet` and `transactions` queries are invalidated.
6. `PREVIEW_EXPIRED` or `PREVIEW_NOT_FOUND`: close the dialog, show a toast and keep the form values.

Stale or disabled: if the selected asset (or the rate) becomes stale, the Review button is disabled and a warning shows above the form. Disabled assets never appear in the selects.

### 5.9 Wallet `/wallet`

- **Balances** (`GET /wallet`): TMN first, then assets by sort order. Amount, value in Toman, age. Zero balances shown muted. A disabled asset with a balance shows the badge «غیرفعال».
- **Deposit card:** whole-Toman amount input with live thousands separators, allowed range 100,000 to 1,000,000,000 (D-040). «پرداخت» → `POST /deposits` → `window.location` to `redirectUrl`.
- Errors: `AMOUNT_OUT_OF_RANGE` inline.

### 5.10 Deposit result `/wallet/deposit/result?ref=…`

- On load, calls `POST /deposits/callback {ref}` once. The status is always taken from this response, never from the URL (D-038).
- Shows a result card:

| Status | Message |
|---|---|
| SUCCESS | «واریز موفق بود.» plus the amount credited and a button to the wallet |
| FAILED | «پرداخت ناموفق بود. مبلغی از حساب شما کم نشد.» |
| CANCELLED | «پرداخت را لغو کردید.» |
| EXPIRED | «مهلت پرداخت (30 دقیقه) تمام شد.» (D-039) |
| PENDING | «پرداخت هنوز انجام نشده است.» with a link back to the gateway page |

- Reloading the page is safe: the callback is idempotent (D-044).

### 5.11 Mock gateway `/mock-gateway/[ref]`

- **Outside the app shell**, always light, in a neutral, plain style that does not resemble itcoin or any real bank.
- Title «درگاه پرداخت آزمایشی» with the notice «این درگاه واقعی نیست و فقط برای آزمایش است.»
- Shows the merchant «itcoin», the amount in Toman and a countdown to `expiresAt`, from `GET /mock-gateway/payments/:ref`.
- Three buttons: «پرداخت» (Pay), «انصراف» (Cancel) and «پرداخت ناموفق» (Fail, for testing). Each calls its endpoint and then navigates to `returnUrl`.
- If the payment is not WAITING (already decided or expired), the buttons are disabled and a link goes to the result page.

### 5.12 History `/history` (D-046)

- `GET /transactions` with filters: type (all, واریز, خرید, فروش, تبدیل, شارژ توسط مدیر) and asset (all, or one of the 20). 20 rows per page with numbered pagination.
- Columns: Jalali date and time, type, status badge, paid (amount + asset), received, fee (Convert), price used. Admin credits also show the reason. On phones each row is a card.
- Empty state: «هنوز تراکنشی ندارید.»; with filters: «تراکنشی با این فیلترها پیدا نشد.» plus a clear-filters button.

## 6. UI states (D-073)

| State | Rule |
|---|---|
| Loading | Skeleton blocks shaped like the final content (rows, cards, chart area). No full-page spinners. Buttons show an inline spinner while their request runs. |
| Empty | Short friendly Persian text plus the next action (see each page). |
| Field errors | Inline under the field, in `danger`, from client validation or the error `details.fields`. |
| Action errors | Toast (sonner, via shadcn) with the API `message` (§8.2). |
| Success | Toast for deposits, trades and resend. |
| Stale | `StaleBadge` per price. A page banner when the rate or a whole source is stale (from `GET /prices` `sources`). |
| Offline / API down | When a request fails at the network level: banner «ارتباط با سرور برقرار نیست.» and a retry button. Cached data stays visible but is marked stale. |
| Session expired | Refresh happens silently (04 §11). If it fails: toast «نشست شما منقضی شد.» and redirect to `/login`. |

## 7. Formatting (D-071, D-072)

| Item | Rule | Example |
|---|---|---|
| Digits | **Latin digits everywhere**, with thousands separators | `1,250,000` |
| Toman prices | 2 dp + « تومان» (D-023) | `13,711,682,937.00 تومان` · `0.94 تومان` |
| Toman balances and amounts | 2 dp | `5,000,000.00 تومان` |
| Deposit input | Whole Toman | `500,000` |
| Crypto amounts | Up to 8 dp; trailing zeros trimmed **for display only** | `0.00036465 BTC` |
| Metal amounts | up to 6 dp, trailing zeros trimmed, + « گرم» (D-095) | `1.25 گرم`, `0.003912 گرم` |
| USD | `$` + 2 dp. Below $1: up to 8 significant digits. | `$46,813.53` · `$0.00000322` |
| Numbers inside RTL text | Wrapped in an LTR span (`dir="ltr"`, `unicode-bidi: isolate`) so signs and separators stay in order | |
| Inputs | Persian (۰–۹) and Arabic-Indic (٠–٩) digits converted to Latin as the user types; separators added live; pasted separators removed | |
| Dates | Jalali, Tehran time, Latin digits: `Intl.DateTimeFormat('fa-IR-u-ca-persian-nu-latn', { timeZone: 'Asia/Tehran', … })` | `1405/10/01 14:30` |
| Relative age | Latin digits | «همین حالا» (< 5 s) · «12 ثانیه پیش» · «2 دقیقه پیش» |

Formatting lives in `frontend/src/lib/format.ts`, with unit tests (D-084). Display rounding never changes the values sent back to the API.

## 8. Persian copy

### 8.1 Key labels

| English | Persian | English | Persian |
|---|---|---|---|
| Dashboard | داشبورد | Buy | خرید |
| Market | بازار | Sell | فروش |
| Trade | معامله | Convert | تبدیل |
| Wallet | کیف پول | Review | بررسی |
| History | تاریخچه | Confirm | تأیید |
| Prices | قیمت‌ها | Cancel | انصراف |
| Login | ورود | Max | حداکثر |
| Register | ثبت‌نام | Deposit | واریز |
| Logout | خروج | Pay | پرداخت |
| Buy price | قیمت خرید | Sell price | قیمت فروش |
| You pay | پرداخت می‌کنید | You receive | دریافت می‌کنید |
| Fee | کارمزد | Available balance | موجودی قابل استفاده |
| Total value | ارزش کل دارایی | Toman | تومان |
| Gram | گرم | Resend code | ارسال دوباره کد |
| Price is not up to date | قیمت به‌روز نیست | Disabled | غیرفعال |
| Status: PENDING / SUCCESS / FAILED / CANCELLED / EXPIRED | در انتظار / موفق / ناموفق / لغو شده / منقضی شده | | |
| Type: DEPOSIT / BUY / SELL / CONVERT / ADMIN_CREDIT | واریز / خرید / فروش / تبدیل / شارژ توسط مدیر | | |

### 8.2 Error messages

The backend returns these exact texts in `error.message` (NFR-L10N-04). `{…}` values come from `details` and are formatted per §7.

| Code | Message |
|---|---|
| `VALIDATION_ERROR` | اطلاعات واردشده معتبر نیست. |
| `UNAUTHENTICATED` | لطفاً وارد حساب خود شوید. |
| `TOKEN_EXPIRED` | نشست شما منقضی شد. (normally handled silently by refresh) |
| `INVALID_REFRESH` | نشست شما منقضی شد. لطفاً دوباره وارد شوید. |
| `INVALID_CREDENTIALS` | ایمیل یا رمز عبور اشتباه است. |
| `EMAIL_NOT_VERIFIED` | ایمیل شما هنوز تأیید نشده است. |
| `ACCOUNT_BLOCKED` | حساب شما مسدود شده است. |
| `FORBIDDEN` | به این بخش دسترسی ندارید. |
| `NOT_FOUND` | مورد درخواستی پیدا نشد. |
| `EMAIL_TAKEN` | این ایمیل قبلاً ثبت شده است. |
| `USERNAME_TAKEN` | این نام کاربری قبلاً گرفته شده است. |
| `OTP_INVALID` | کد اشتباه است. {attemptsLeft} تلاش دیگر باقی مانده است. |
| `OTP_EXPIRED` | کد منقضی شده است. کد جدید درخواست کنید. |
| `OTP_RESEND_TOO_SOON` | لطفاً {retryAfterSeconds} ثانیه دیگر دوباره تلاش کنید. |
| `OTP_RESEND_LIMIT` | در یک ساعت گذشته بیش از حد مجاز کد درخواست کرده‌اید. |
| `RATE_LIMITED` | تعداد درخواست‌ها زیاد است. کمی بعد دوباره تلاش کنید. |
| `AMOUNT_OUT_OF_RANGE` | مبلغ باید بین {min} و {max} تومان باشد. |
| `BELOW_MINIMUM` | حداقل ارزش هر معامله {minimumToman} تومان است. |
| `SAME_ASSET` | دارایی مبدأ و مقصد نمی‌توانند یکسان باشند. |
| `ASSET_DISABLED` | معامله این دارایی در حال حاضر غیرفعال است. |
| `PRICE_STALE` | قیمت به‌روز نیست. معامله موقتاً ممکن نیست. |
| `PRICE_NOT_AVAILABLE` | هنوز قیمتی دریافت نشده است. چند لحظه دیگر تلاش کنید. |
| `INSUFFICIENT_BALANCE` | موجودی کافی نیست. موجودی شما: {available} |
| `PRICE_CHANGED` | قیمت تغییر کرد. لطفاً دوباره تأیید کنید. |
| `PREVIEW_EXPIRED` | زمان این پیش‌نمایش تمام شد. دوباره تلاش کنید. |
| `PREVIEW_NOT_FOUND` | این معامله پیدا نشد. دوباره تلاش کنید. |
| `DEPOSIT_EXPIRED` | مهلت پرداخت تمام شده است. |
| `PAYMENT_NOT_WAITING` | وضعیت این پرداخت قبلاً مشخص شده است. |
| `CHART_NOT_AVAILABLE` | نمودار برای این دارایی در دسترس نیست. |
| `CANNOT_MODIFY_ADMIN` | تغییر حساب مدیر امکان‌پذیر نیست. |
| `INTERNAL_ERROR` | خطای غیرمنتظره‌ای رخ داد. دوباره تلاش کنید. |

## 9. Accessibility checklist (NFR-A11Y-01 to 03)

- [ ] Text contrast ≥ 4.5:1 (≥ 3:1 for 24 px+ bold) in both themes, measured on glass over `bg`.
- [ ] Every input has a visible `<label>`. Errors are linked with `aria-describedby`.
- [ ] Every action works with the keyboard in a logical RTL tab order. Focus is always visible (§2.2).
- [ ] Dialogs trap focus, close on Esc and return focus to the trigger.
- [ ] Toasts are announced through a live region (sonner provides it).
- [ ] Status and stale information is never shown by colour alone: a text badge is always present.
- [ ] The OTP boxes have one accessible label («کد تأیید 6 رقمی») and accept a paste.
- [ ] Icon-only buttons (theme toggle, icon sidebar, bottom nav) have `aria-label`s.
- [ ] Charts have a text summary (latest price and range) for screen readers.
- [ ] Reduced motion respected (§2.4).

## 10. Component inventory

**shadcn/ui primitives:** button, card, input, label, tabs, table, dialog, dropdown-menu, badge, skeleton, sonner (toasts), form (React Hook Form integration), select, switch (admin), textarea (admin).

**Custom components:**

| Component | Purpose |
|---|---|
| `GlassCard` | Card with glass background, blur, border, radius and fallback (§2.2) |
| `PriceRow` | One asset row or card: name, buy, sell, USD, age, stale state |
| `AmountInput` | LTR numeric input with digit conversion, live separators, dp limit per asset and an optional Max button |
| `StaleBadge` | «قیمت به‌روز نیست» badge with tooltip showing the last update time |
| `ThemeToggle` | Header theme switch (§3) |
| `Sidebar` / `BottomNav` | Navigation per breakpoint (§4) |
| `PriceChart` | Chart.js line chart with range tabs, loading and empty states |
| `StatusBadge` | Transaction status with colour and text |
| `ConfirmTradeDialog` | Review, confirm and price-changed views (§5.8) |
| `OtpInput` | Six-box code input (§5.4) |

## 11. Acceptance criteria (UI)

1. At 375, 768 and 1280 px, every page in §4 renders without page-level horizontal scroll, and navigation matches §4.
2. Switching the theme changes every surface with no unthemed element, and the choice survives a reload. A first visit with a dark device setting shows the dark theme with no light flash.
3. Every price on screen has an age label. Making a source stale (test mode) greys its rows within 15 s and disables trading for them.
4. All numbers use Latin digits with separators, and all dates are Jalali in Tehran time (spot-checked on history and admin transactions).
5. Typing `۱۲۳۴۵۶` into any amount input produces `123,456`.
6. Forcing a `PRICE_CHANGED` (test mode) shows old and new prices and amounts, and confirming completes the trade.
7. Each API error code in §8.2 shows its Persian message somewhere it can occur.
