# NumStock — Architecture

This document covers how NumStock is put together: the data model, the request path, the reminder pipeline, subscriptions, security and deployment. The source code itself is proprietary and isn't included.

## 1. System overview

NumStock has four parts that share one REST API:

| Part | Role |
|---|---|
| **Android app** (Flutter) | The dealer's daily tool: stock, sales, reports, reminders, settings. Also feeds data to five native home-screen widgets. |
| **REST API** (PHP 8 + MySQL) | Business rules, authentication, billing and the reminder engine. Built without a framework: a small custom router, middleware chain and data layer. |
| **Admin panel** (vanilla JS SPA) | Accounts, plans, payments, broadcasts, the delivery queue, feedback, wishlists, and every business setting. |
| **Website** (static HTML/JS) | Marketing, live pricing, free number tools, generated SEO pages and legal pages. |

Background work (state changes, reminders, retries, clean-up, schema migrations) runs from a single cron entry point every few minutes.

## 2. Data model

```mermaid
erDiagram
  ACCOUNTS ||--o{ USERS : "owner + staff"
  ACCOUNTS ||--o{ STOCK : holds
  ACCOUNTS ||--o{ PARTIES : "customers, dealers, retailers, websites"
  STOCK ||--o{ RECHARGES : "dated, additive"
  STOCK ||--o| SALES : "sold once (cancellable)"
  PARTIES ||--o{ SALES : buyer
  ACCOUNTS ||--o{ SUBSCRIPTIONS : "billing history"
  PLANS ||--o{ SUBSCRIPTIONS : ""
  ACCOUNTS ||--o{ PAYMENTS : ""
  ACCOUNTS ||--o{ NOTIFICATIONS : "in-app inbox"
  ACCOUNTS ||--o{ OUTBOX : "queued push / email / WhatsApp"
  USERS ||--o{ DEVICES : "push tokens"
  USERS ||--o{ SESSIONS : "refresh tokens"
  ACCOUNTS ||--o{ AUDIT_LOGS : "every action"
  ACCOUNTS ||--o{ FEEDBACK : "feature requests, bug reports"
  ACCOUNTS ||--o{ WISHLIST : "coming-soon sign-ups"
```

The other tables are `plans`, `settings` (every admin-editable rule and integration), `admins` and `admin_logs`, `broadcasts`, `otps`, `pincodes` (city/state lookup), `reminder_runs` (makes reminders idempotent), `rate_limits` and `wa_links` (WhatsApp sessions). That's 25 tables in total.

**A number's lifecycle**

```mermaid
stateDiagram-v2
  [*] --> NRTP: added / activated
  NRTP --> RTP: activation + 90 days (prepaid) / 120 (postpaid), done by cron
  JIO_PIN --> NRTP: PIN activated
  NRTP --> HOLD
  RTP --> HOLD
  HOLD --> RTP: released
  HOLD --> NRTP: released
  RTP --> SOLD: sale recorded
  NRTP --> SOLD
  SOLD --> RTP: sale cancelled
  NRTP --> DEAD
  RTP --> DEAD
  DEAD --> NRTP: restored
```

Derived values (digit total, single-digit "sum", RTP date, days left, next recharge, bill due date, expected and actual profit) are computed by one shared calculation module. The app mirrors it, so the form shows results while the dealer is typing.

## 3. Request path

1. **Router** matches the method and path, and records the route's middleware list (`auth`, `write`, `owner`, `feature:<name>`, `admin`, `super`).
2. **Middleware** checks maintenance mode, verifies the JWT and its per-user token version, loads the account, works out the subscription state, and applies role and plan feature gates. An expired account becomes read-only for writes but keeps full read access.
3. **Controller** validates input with small typed helpers that return field-level errors, runs the business logic, and writes an audit entry.
4. **Response** is always `{ ok, data }` or `{ ok:false, error:{ code, message, fields } }`, so the app maps errors to friendly messages, upgrade prompts or the maintenance screen.

## 4. Reminder pipeline

```mermaid
sequenceDiagram
  participant Cron
  participant DB as MySQL
  participant Outbox
  participant Ch as Push / Email / WhatsApp
  Cron->>DB: switch due NRTP→RTP, roll postpaid bill dates
  Cron->>DB: find numbers due (RTP, recharge, bill, payment) at configured times
  Cron->>DB: skip if this run was already done (reminder_runs)
  Cron->>Outbox: one grouped message per user and channel, using their preferences
  loop every run
    Cron->>Outbox: take pending rows
    Outbox->>Ch: deliver
    Ch-->>Outbox: sent / failed (retried up to 4 times)
  end
```

- Each user chooses, for every reminder type, which channels to use (push, email, WhatsApp).
- Email goes through Resend first and falls back to SMTP automatically.
- WhatsApp works in one of two modes, switchable from admin: a self-linked gateway (each dealer receives alerts from their own number, at no per-message cost) or Meta's WhatsApp Cloud API.

## 5. Subscriptions

```mermaid
stateDiagram-v2
  [*] --> Trial: sign-up
  Trial --> Active: autopay mandate / payment
  Active --> Expiring: N days before the end (renew banner)
  Expiring --> Active: renewed
  Expiring --> Grace: period ended
  Grace --> ReadOnly: grace days over
  ReadOnly --> Active: payment
```

- Razorpay handles subscriptions, UPI Autopay mandates and one-time payments. Webhooks are signature-verified and idempotent.
- Upgrades charge only the difference for the remaining days. Plans, prices, limits and features are all editable in admin and synced to Razorpay.
- Data is never deleted when a plan lapses.

## 6. Security

- **Authentication:** email + password (hashed), Google and Truecaller sign-in, and 6-digit email codes for verification and password reset.
- **Sessions:** short-lived access JWT plus a refresh token. A token-version counter per user allows instant sign-out on every device.
- **Authorization:** owner and staff roles, plan feature gates, and separate super-admin and support-admin roles for the admin panel.
- **Abuse protection:** per-key rate limiting in the database, and a honeypot plus rate limit on public forms.
- **Secrets:** integration keys are encrypted at rest. The app keeps its tokens in Android Keystore-backed secure storage.
- **Transport and hosting:** HTTPS only, HSTS, `nosniff`, frame-deny on the admin panel, `noindex` on admin pages, and server config and keys blocked from web access.

## 7. Mobile app

- Flutter with Provider for state and a single Dio client that refreshes tokens automatically.
- A glass-style design system with light and dark themes and custom page transitions.
- **Home-screen widgets:** five native `RemoteViews` layouts (Summary, Going RTP soon, RTP today, Money, Quick actions). The app pushes a snapshot after each dashboard load, and a tap deep-links into a filtered list.
- **Resilience:** offline-tolerant start-up, forced and optional updates through Google Play in-app updates, and a maintenance overlay that sits above the navigator, so the user's place is kept when service returns.

## 8. Web and SEO

- Static, fast pages. Live pricing and settings are read from the public API.
- Free tools: number total & sum calculator, VIP-pattern checker and RTP date calculator.
- **Programmatic SEO:** a generator aggregates 12,405 operator-store records into 227 state and district pages. It publishes counts, operator mix, pincodes and areas only, and makes a district page only where there is enough data for it to be useful.
- Structured data (Organization, Person, SoftwareApplication, FAQ, Breadcrumb), a sitemap, and `robots.txt` and `llms.txt` written for search engines and AI assistants.

## 9. Deployment and operations

- Shared hosting with a CDN. The API, website and admin panel are deployed as separate folders.
- Releases are versioned. Schema migrations run automatically and idempotently.
- A health endpoint reports database, storage and last cron run.
- Database and file backups are taken before each release.
- Maintenance mode, with an optional "back at" time, is switched from the admin panel. Users stay signed in throughout.
