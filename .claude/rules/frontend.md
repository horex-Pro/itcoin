---
paths:
  - "frontend/**"
---

# Frontend (docs/04 §11, docs/10)

- All API calls go through one `apiFetch` wrapper (`credentials: 'include'`, base URL from `NEXT_PUBLIC_API_BASE_URL`, typed errors from the error envelope).
- Query keys are centralised in a `queryKeys` object. `prices` and `wallet` poll every 15 s while the page is visible; charts don't poll.
- Mutations (trades, deposits, admin actions) invalidate `wallet`, `transactions` and the affected admin queries.
- Forms use React Hook Form with validation matching the backend; the server stays the authority.
- Protected layouts use `useMe()`: 401 → `/login`, wrong role → `/dashboard` or `/admin`.
- The UI is Persian, RTL, with a glass style in light and dark themes. Dates are Jalali on Tehran time. Formatting contract: `docs/10` §7. Money stays a string; never parse it into a JS `Number`.
