<div align="center">

<img src="screenshots/banner.png" alt="NumStock — VIP number stock management" width="100%">

# NumStock

**Stock-management software for VIP mobile-number dealers in India**

[![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)](https://play.google.com/store/apps/details?id=com.slackroid.numstock)
[![Flutter](https://img.shields.io/badge/Flutter-Dart%203-02569B?logo=flutter&logoColor=white)](#tech-stack)
[![Backend](https://img.shields.io/badge/API-PHP%208%20%2B%20MySQL-777BB4?logo=php&logoColor=white)](#tech-stack)
[![Status](https://img.shields.io/badge/status-live%20in%20production-0E9F6E)](https://numstock.slackroid.com)
[![License](https://img.shields.io/badge/license-proprietary-lightgrey)](LICENSE)

[Website](https://numstock.slackroid.com) · [Google Play](https://play.google.com/store/apps/details?id=com.slackroid.numstock) · [Architecture](ARCHITECTURE.md)

</div>

> **About this repository:** NumStock is a commercial product, and its source code is proprietary.
> This repository is a project showcase. It describes the product, the architecture and the engineering
> decisions, with screenshots, and contains no source code.

---

## The problem

In India, "VIP" or "fancy" mobile numbers (easy-to-remember numbers such as `98989 98989` or `90000 90000`) are bought and resold by thousands of small dealers. Each dealer holds hundreds or thousands of numbers. A number can only be ported to a buyer's network **90 days after activation** (India's MNP rule), and it has to be recharged on time until then, or the dealer loses it.

Most dealers manage this in notebooks and spreadsheets: counting days on a calendar, guessing when recharges are due, and working out profit by hand. Missed dates cost real money.

## The solution

NumStock replaces the notebook with a mobile-first system that does the date arithmetic, the reminders and the accounting:

- **Automatic lifecycle:** each number moves from *NRTP* to *RTP* (ready to port) on the right day, with a configurable 90/120-day rule for prepaid and postpaid.
- **Reminders that reach the dealer:** recharges, postpaid bills, payment dues and RTP days are grouped into one message at set times and delivered by push, email or the dealer's **own WhatsApp**.
- **Real profit:** sale price minus purchase price, every dated recharge and extra cost; numbers that lapse are booked as loss.
- **Built for how dealers search:** pattern search (`98**98`), digit total and "sum" (a numerology value buyers ask for), and status, price and date filters.
- **Team use:** staff logins on the same stock, with a complete audit log.

It's live on Google Play, with monthly subscription plans and UPI Autopay through Razorpay.

## My role

I conceived, designed, built and operate NumStock end to end:

| Area | What I did |
|---|---|
| Product | Mapped how dealers actually work, then defined the domain model (number lifecycle, recharges, bills, sales), pricing and plans |
| Mobile | Flutter app (30+ screens), offline-tolerant session handling, native Android home-screen widgets in Kotlin |
| Backend | REST API in PHP 8 with no framework, MySQL schema, idempotent migrations, cron-driven reminder engine |
| Integrations | Razorpay subscriptions and webhooks, Firebase Cloud Messaging, transactional email, WhatsApp (self-linked gateway and Meta Cloud API), Google and Truecaller sign-in |
| Web | Marketing site, admin panel, programmatic SEO pages, social and Play Store creative |
| Operations | Deployment, backups, health checks, maintenance mode, release management |

## Screenshots

<table>
<tr>
<td><img src="screenshots/store/01-dashboard.png" width="220"></td>
<td><img src="screenshots/store/02-stock-status.png" width="220"></td>
<td><img src="screenshots/store/03-number-details.png" width="220"></td>
<td><img src="screenshots/store/04-whatsapp-reminders.png" width="220"></td>
</tr>
<tr>
<td><img src="screenshots/store/05-real-profit.png" width="220"></td>
<td><img src="screenshots/store/06-home-widgets.png" width="220"></td>
<td><img src="screenshots/store/07-reports-dark.png" width="220"></td>
<td><img src="screenshots/store/08-rewards.png" width="220"></td>
</tr>
</table>

<details>
<summary><b>Plain app screens</b> (light and dark)</summary>
<br>
<img src="screenshots/app/dashboard.png" width="180"> <img src="screenshots/app/dashboard_dark.png" width="180"> <img src="screenshots/app/stock.png" width="180"> <img src="screenshots/app/detail.png" width="180">
<img src="screenshots/app/sold.png" width="180"> <img src="screenshots/app/gallery.png" width="180"> <img src="screenshots/app/soon.png" width="180"> <img src="screenshots/app/rewards.png" width="180">
</details>

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    A[Flutter Android app<br/>+ 5 home-screen widgets]
    W[Marketing website<br/>+ free tools + SEO pages]
    D[Admin panel SPA]
  end
  subgraph Server["API · PHP 8 + MySQL"]
    R[Router + middleware<br/>JWT · rate limits · plan gates]
    C[Controllers<br/>stock · sales · reports · billing]
    Q[(Outbox queue)]
    CR[Cron: RTP switch · reminders<br/>bill roll-over · migrations]
  end
  A -->|REST / JSON| R
  W -->|public endpoints| R
  D -->|admin JWT| R
  R --> C --> DB[(MySQL)]
  CR --> DB
  CR --> Q
  C --> Q
  Q -->|push| FCM[Firebase Cloud Messaging]
  Q -->|email| EM[Resend · SMTP fallback]
  Q -->|WhatsApp| WA[Self-linked gateway · Meta Cloud API]
  C <-->|subscriptions, webhooks| RZ[Razorpay]
```

More detail (data model, reminder pipeline, subscription state machine, security) is in **[ARCHITECTURE.md](ARCHITECTURE.md)**.

## Engineering highlights

- **A date engine as the single source of truth.** RTP dates, recharge cycles and postpaid bill roll-overs are computed the same way on the server and in the app, and a cron job moves numbers between states, so dealers never have to "refresh" anything.
- **Reliable multi-channel notifications.** Each reminder is written to an outbox table and delivered by cron, with automatic retries. Messages are grouped per user at their chosen times, and every user picks which reminder types arrive on which channel. Email falls back from Resend to SMTP automatically.
- **A WhatsApp channel with no per-message cost.** A small Node.js gateway lets each dealer link their own WhatsApp account and receive alerts from themselves, with Meta's Cloud API as a switchable alternative.
- **Subscriptions as a state machine.** Trial → active → expiring → grace → read-only, driven by Razorpay Autopay mandates and verified webhooks. Data is never deleted, so renewing restores everything.
- **Everything configurable without a deploy.** Prices, plan limits, feature flags, reminder times, business rules, integrations and maintenance mode all live in admin-editable settings.
- **Zero-SSH upgrades.** Schema migrations are idempotent and versioned, and run automatically from cron, which suits low-cost shared hosting.
- **Security.** Short-lived JWT access tokens with refresh tokens and per-user token versioning (instant remote sign-out), rate limiting, secrets encrypted at rest, tokens kept in the Android Keystore, and role- and plan-based route guards.
- **Native widgets.** Five Android home-screen widgets built with `RemoteViews` in a frosted-glass style that follows the system light/dark theme, deep-linking into filtered views.
- **Graceful maintenance.** A full-screen maintenance state sits above every route, checks back on its own, and keeps the user signed in.
- **Data-driven SEO.** A generator turns 12,405 operator-store records into 227 state and district pages, publishing only aggregated statistics (no third-party contact data). It also produces structured data for search engines and an `llms.txt` summary for AI assistants.

## Tech stack

| Layer | Technologies |
|---|---|
| Mobile | Flutter, Dart 3, Provider, Dio, Firebase Cloud Messaging, Android `RemoteViews` widgets (Kotlin), in-app updates |
| Backend | PHP 8 (no framework, custom router and middleware), MySQL / MariaDB, cron |
| Integrations | Razorpay (subscriptions, Autopay, webhooks), Resend and SMTP, WhatsApp (Node.js gateway, Meta Cloud API), Google Sign-In, Truecaller |
| Web | HTML, CSS, vanilla JavaScript (admin SPA and website), schema.org JSON-LD, Python static-page generator |
| Ops | Shared hosting with CDN, HTTPS, scheduled jobs, versioned migrations, health checks, backups |

## Scale of the codebase

| Component | Lines of code |
|---|---:|
| Flutter app (Dart) | ~9,400 |
| REST API (PHP) | ~6,900 |
| Website and admin panel (JS/CSS/HTML) | ~1,750 |
| Android widgets (Kotlin + XML) | ~850 |
| Tooling (Python), WhatsApp gateway (Node.js), SQL | ~1,050 |
| **Total** | **~19,900** |

115 API endpoints · 25 database tables · 30+ app screens · 19 reports

## Roadmap

- White-label storefront: each dealer's own branded site for selling numbers
- UPI payment requests from inside the app, with automatic "sold" marking

## About

**Gaurav Bansal**, founder of [Slackroid](https://slackroid.com), Delhi, India.

Questions about the project are welcome through the [NumStock website](https://numstock.slackroid.com).

Related projects: [Updeshad](https://github.com/gaurav9968/updeshad) · [Slackroid Web](https://github.com/gaurav9968/slackroid-web) · [Slackroid Tools](https://github.com/gaurav9968/slackroid-tools) · [SlackPass](https://github.com/gaurav9968/slackpass) · [Slackroid Marketplace](https://github.com/gaurav9968/slackroid-marketplace) · [Slackway](https://github.com/gaurav9968/slackway)

## License

© 2026 Gaurav Bansal / Slackroid. **All rights reserved.** This repository is published for portfolio and evaluation purposes only. See [LICENSE](LICENSE).
