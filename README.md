# Angar Kitchen 

A restaurant platform for Bangladesh: a public React website, QR-code table ordering for guests, and a separate role-based workspace for restaurant staff. It covers the full dining flow: menu, ordering, kitchen, billing, payments, reviews, reservations, events, takeaway/delivery, inventory and reports. A local AI assistant ("Ask Angar") helps guests choose dishes without any cloud API. **Angar Kitchen is a sample brand**: replace images, location, prices, hours, event capacity and packages with your own restaurant's data. Feedback marked `Sample review` is demo data, not real guest reviews.

---

## Table of Contents

1. [Flow Diagram](#flow-diagram)
2. [How to Run](#how-to-run)
3. [Project Files](#project-files)
4. [Technologies Used](#technologies-used)
5. [Feature Overview and Version History](#feature-overview-and-version-history)
6. [Configuration Notes](#configuration-notes)
7. [Testing and Production Readiness](#testing-and-production-readiness)
8. [Troubleshooting](#troubleshooting)
9. [References](#references)

---

## Flow Diagram

### Class diagram: roles and system components

```mermaid
classDiagram
    direction LR

    class Guest {
        +scanQR()
        +browseMenu()
        +placeOrder()
        +requestChange()
        +payOnline()
        +leaveReview()
        +askAI()
    }
    class CustomerAccount {
        +login()
        +viewHistory()
        +earnPoints()
        +useCoupon()
    }
    class Admin {
        +manageMenu()
        +approveRefunds()
        +viewReports()
        +manageStaff()
        +configureSettings()
    }
    class Kitchen {
        +startCooking()
        +markReady()
        +setAvailability()
    }
    class Waiter {
        +markServed()
        +handleServiceRequests()
    }
    class Cashier {
        +finalizeBill()
        +recordPayment()
        +manageDrawer()
    }
    class ReactClient {
        +GuestPages
        +StaffWorkspace
    }
    class ExpressAPI {
        +RoleGates
        +OrderService
        +BillingService
        +InventoryService
        +ReservationService
        +EventService
    }
    class MongoDB {
        +menu
        +orders
        +bills
        +staff
        +reviews
    }
    class Ollama {
        +localModel qwen3:4b
    }
    class SSLCOMMERZ {
        +checkout()
        +IPN()
    }
    class CourierAndNotifications {
        +eCourier
        +SMTP
        +SMS
        +WebPush
    }

    Guest --> ReactClient : uses
    CustomerAccount --> ReactClient : uses
    Admin --> ReactClient : staff login
    Kitchen --> ReactClient : staff login
    Waiter --> ReactClient : staff login
    Cashier --> ReactClient : staff login
    ReactClient --> ExpressAPI : HTTPS / SSE
    ExpressAPI --> MongoDB : transactions
    ExpressAPI --> Ollama : local AI chat
    ExpressAPI --> SSLCOMMERZ : online payments
    ExpressAPI --> CourierAndNotifications : optional
    Guest <|-- CustomerAccount : optional login
```

### Order lifecycle

```mermaid
flowchart LR
    A[Guest scans table QR] --> B[Browse menu and add to cart]
    B --> C[Place order]
    C --> D{Admin accepts?}
    D -- Decline --> X[Order cancelled]
    D -- Send to kitchen --> E[Kitchen: start cooking]
    E --> F[Kitchen: mark ready]
    F --> G[Waiter: mark served]
    G --> H[Guest can leave feedback]
    G --> I[Cashier: finalize bill]
    I --> J[Record payment: counter or SSLCOMMERZ]
    J --> K[Receipt issued and table visit closed]
```

---

## How to Run

### Requirements

- **Node.js 24**
- **Docker Desktop with Compose** (skip if you use MongoDB Atlas or your own replica set)
- Internet access for the first install (dependencies and Docker images)

### Quick start (Windows CMD, Linux, macOS)

Open a terminal in the project folder (the one that contains `package.json`), make sure Docker Desktop is running, then run these commands in order:

```bash
npm ci
npm run setup
docker compose up -d --wait
npm run seed -- --demo
npm run build
npm start
```

| Command | What it does |
| --- | --- |
| `npm ci` | Installs React, Express and all dependencies exactly as in the lockfile |
| `npm run setup` | Creates `.env` and separate staff passwords; keeps existing non-empty values |
| `docker compose up -d --wait` | Starts a local MongoDB replica set and waits until it is primary |
| `npm run seed -- --demo` | Adds 6 dishes, 6 tables, 4 staff roles and clearly marked sample reviews |
| `npm run build` | Builds the React production bundle and local fonts |
| `npm start` | Starts the Express server (keep the terminal open) |

Then open:

- Website: <http://localhost:3000>
- Staff workspace: <http://localhost:3000/staff>

Stop and restart:

- Stop the server with `Ctrl+C`. Start again with `npm start` (seeding is only needed once).
- Stop the database but keep data: `docker compose stop`. Start again: `docker compose up -d --wait`.

> **Using MongoDB Atlas or your own database?** Skip the Docker step and set `MONGODB_URI` and `MONGODB_DB` in `.env`. MongoDB must run as a **replica set** because the app uses transactions. A standalone MongoDB (or just installing Compass) is not enough.

### Try your first order

In a new terminal in the same folder:

```bash
npm run tables -- T01
```

1. Open the printed T01 link in a browser. On the first demo seed T01/T02 are open; otherwise use **Staff → Tables → Open table**.
2. Open a dish, choose size/add-ons, add it to the cart, write a note and press **Place order**.
3. Log in at `/staff` as `admin` with `STAFF_ADMIN_PASSWORD` (from `.env`) → **Order desk → Send to kitchen**.
4. Log in as `kitchen` (`STAFF_KITCHEN_PASSWORD`) → **Start cooking → Mark ready**.
5. Log in as `waiter` (`STAFF_WAITER_PASSWORD`) → **Mark served**. The guest can now leave verified feedback.
6. Log in as `cashier` (`STAFF_CASHIER_PASSWORD`) → **Billing → Finalize bill**.
7. After receiving real money at the counter, choose the method and reference, tick the confirmation box and press **Record payment**. A receipt is issued and the table visit closes.

Tips: use a separate browser profile for each staff role if you run several stations at once. Guests do not need an account; guest orders are tied to a signed browser cookie. The staff UI is English-only; the guest UI is Bangla/English.

### Test from a phone (QR codes)

```bash
npm run tables -- --print          # all tables -> print-ready SVGs in qr-cards/
npm run tables -- --print T01      # a single table
```

For a phone on the same trusted Wi-Fi, set `HOST=0.0.0.0` and `APP_ORIGIN=http://<PC_LAN_IP>:3000` in `.env`, restart, and regenerate the QR codes. A phone's `localhost` does not point to your PC. For permanent QR codes use your own HTTPS domain. Never expose the MongoDB port to the internet. **Staff → Tables → Replace QR** invalidates old printed codes.

### Enable the AI assistant (optional)

The "Ask Angar" assistant runs on a local model, so no cloud API key is needed.

```bash
# 1. Install Ollama (https://ollama.com), then:
ollama pull qwen3:4b
# 2. Then:
npm run setup
npm run ai:check
npm run build
npm start
```

Default `.env` values: `OLLAMA_BASE_URL=http://127.0.0.1:11434` and `OLLAMA_MODEL=qwen3:4b`. If the model is not running, the assistant clearly shows "Basic menu help" instead. Admins can pause or enable it under **Admin → Customer AI assistant**.

### Upgrading from an earlier version

1. Stop the old app (`Ctrl+C`) and back up the old folder and database. Keep MongoDB running.
2. Extract the new ZIP into a **separate folder**.
3. Copy the old `.env` (keep the same `MONGODB_URI`, `MONGODB_DB`, `COOKIE_SECRET`, `APP_ORIGIN`, and any encryption/backup keys). Copy `data/reviews` or point to the same `UPLOAD_DIR`.
4. Run `npm ci` → `npm run setup` → `npm run build` → `npm start`.

Do **not** run the demo seed or any reset on an existing database, and do not start a second Compose database from the new folder (volume/port 27017 conflict). `setup` only adds missing values; new collections and indexes are created at startup.

### Development mode

```bash
npm run dev
```

Runs Vite development middleware and Node watch on the same Express server, so UI edits refresh live. Use it only for local development.

---

## Project Files

Important files and what each one does:

```text
angar-kitchen-react/
├── package.json                  # Scripts and dependencies
├── docker-compose.yml            # Local MongoDB replica set
├── .env                          # Local configuration (created by `npm run setup`)
├── client/                       # React frontend (Vite)
│   └── src/
│       ├── main.jsx              # React router and app root
│       ├── pages/                # Home, menu, orders/reviews, events, story, receipt, staff
│       ├── components/           # Navigation, cards, option modal, cart, menu matcher, shared UI
│       ├── lib/                  # API client, guest/cart/language state, polling
│       └── styles/               # Responsive guest/staff CSS, reduced-motion support
├── server/                       # Express 5 API
│   ├── app.js, features.js       # Routes, role gates, guest and staff features
│   ├── orders.js                 # Order validation and status flow
│   ├── order-changes.js          # Guest change/cancel requests and approvals
│   ├── billing.js                # Table/dish locks, exact totals, payments
│   ├── payments.js, bill-view.js, money.js   # Payment ledger, splits, exact paisa allocation
│   ├── gateway.js, commerce.js   # SSLCOMMERZ checkout, verification, IPN, bill ownership
│   ├── reservations.js           # Table booking, availability, waiting list, seating
│   ├── events.js                 # Event requests, quotes, expiring holds, deposit records
│   ├── inventory.js              # Ingredient stock, recipes, movements ledger
│   ├── refunds.js, invoices.js   # Approved refunds, credit notes, tax/invoice snapshots
│   ├── service-requests.js       # Waiter/bill request acknowledgements
│   ├── reports.js                # Sales reports and CSV export
│   ├── customer.js, rewards.js   # Customer sessions/history, coupons, loyalty points
│   ├── account-mail.js, staff-accounts.js    # Verification/recovery mail, staff accounts, session revocation
│   ├── security.js               # Password hashing, signed cookies, staff sessions
│   └── db.js, restaurant.js      # Collections/indexes, settings and defaults
├── scripts/                      # Setup, non-reset seed, font download, QR generation
├── public/assets/                # Local fonts and illustrative food/interior images
├── dist/                         # Production frontend build (rebuild after editing source)
├── test/
│   ├── workflow.test.js          # Core workflow integration tests
│   └── operations.test.js        # v2.1+ operations integration tests
└── *.md                          # UPGRADE_v2.x guides, ECOURIER_NATIVE.md, MONITORING.md, COURIER_ADAPTER.md
```

---

## Technologies Used

- **React + JavaScript + Vite:** Single-page frontend for guest website and staff workspace, with fast development and optimized production builds.
- **Custom responsive CSS:** Hand-written burgundy/gold design, mobile-first layouts, reduced-motion support, and local fonts instead of external CDNs.
- **Node.js 24 + Express 5:** One server hosts both the REST API and the built frontend on a single origin.
- **MongoDB (replica set):** Stores all business data; replica set enables multi-document transactions for safe concurrent orders and payments.
- **Docker Compose:** Starts a local single-node MongoDB replica set with one command and a persistent volume.
- **Server-Sent Events (SSE):** Pushes live order, reservation, takeaway and kitchen updates, with automatic polling fallback.
- **SSLCOMMERZ:** Online payments with provider verification, IPN callback, duplicate protection and staff reconciliation.
- **Ollama + qwen3:4b:** Local AI chatbot answering menu questions; no cloud key, and it never performs financial actions.
- **PWA (manifest, offline menu):** Installable app with offline menu and branch-specific cart drafts; private APIs are never cached.
- **Security features:** Hashed passwords, signed cookies, individual staff accounts, optional 2FA, role/permission limits and audit logs.
- **Backups and monitoring:** Encrypted backups with restore verification, optional S3 copy, and email incident alerts with watchdog.
- **Optional integrations:** SMTP email, SMS, Web Push, eCourier and a generic HTTPS courier adapter, all off until configured.
- **`npm test`:** Integration tests run against a temporary random MongoDB database that is deleted afterwards.

---

## Feature Overview and Version History

### Core features

| Area | What it includes |
| --- | --- |
| Brand website | Burgundy/gold design, animated hero, story, private dining, responsive layout, Bangla/English |
| Menu | Categories, search, price/rating sort, favourites, details, availability, variants and add-ons |
| QR and sessions | Physical table QR, staff open/close visit, QR rotation, print command |
| Ordering | Cart, notes, server-side price/option validation, retry deduplication, order history and progress |
| Kitchen and floor | Admin accept/decline, kitchen stages and timers, waiter serving, manual orders, service/bill requests, sound alerts |
| Billing | One bill per table visit, coupons/points, equal/customer/item/amount splits, partial receipts, printable receipt |
| Feedback | Verified per-dish feedback, stars, public/private consent, optional photo, moderation and replies |
| Events | Inquiry, spaces/packages, quote versions, expiring holds, overlap check, deposit record |
| Admin | Live overview, sales reports/CSV, menu editing, availability controls, ordering pause, settings |
| Menu guide | Budget, group size and spice matching from the current menu (no external AI) |

### Release history

| Version | Highlights |
| --- | --- |
| **v2.10** | **Local AI chatbot "Ask Angar"** (Ollama), grounded dish cards, private chat history, admin enable/pause, `npm run ai:check` |
| **v2.9** | Shared customer accounts and loyalty across branches, customer instant updates, kitchen station routing with multiple printers, staff attendance and payroll, automatic purchase suggestions |
| **v2.8** | Consolidated multi-branch dashboard, inter-branch stock transfer, native eCourier, technical monitoring, per-branch staff roles |
| **v2.7** | Event configuration, live updates (SSE), courier and GPS tracking, custom permissions, multi-branch management, installable PWA with offline drafts |
| **v2.6** | Physical stocktake, supplier returns and credit notes, expenses and operating result, kitchen tickets and thermal printer, automated staff alerts |
| **v2.5** | Audit dashboard, staff 2FA, off-site backups, cash drawer and shifts, ingredient batches and expiry, suppliers and purchases |
| **v2.4** | Automated backups and recovery, event/excess-payment refunds, order and reservation alerts, takeaway and delivery |
| **v2.3** | Email verification and recovery, full/partial refunds, staff accounts, ingredient inventory, Tax/VAT and invoices |
| **v2.2** | Split bills and partial payments, SSLCOMMERZ integration, customer accounts, coupons and loyalty, reservations and waiting list |
| **v2.1** | Waiter/bill requests, food availability, sales reports, kitchen timers and alerts, order changes and cancellation |


### Event flow

A guest requests a gathering via **Private dining → Plan a gathering** (future date/time, guests, space, package). This is *not* a booking confirmation. Admin sends a quote from **Gatherings**; the guest reviews and accepts total, menu, terms, deposit and expiry. If a deposit is required, staff verifies the reference at the counter and records it, and only then is the event confirmed. Overlap checks include a 30-minute cleanup buffer, and booking the whole dining room also blocks the family corner. Times are stored and shown in Bangladesh time (UTC+6). Capacity and package definitions live in `server/events.js`.

---

## Configuration Notes

### Online payments (SSLCOMMERZ)

The integration is implemented, but real charges need your own merchant account.

- Default mode is `sandbox`.
- Set `SSLCOMMERZ_STORE_ID`, `SSLCOMMERZ_STORE_PASSWORD` and `SSLCOMMERZ_PUBLIC_ORIGIN` in `.env`.
- For public browser testing, keep `APP_ORIGIN` on the same HTTPS origin.
- Set `/api/payments/sslcommerz/ipn` as the IPN URL in the merchant dashboard.
- Do a full sandbox acceptance test before going live. The bundled gateway tests use simulated provider responses only; no real charge was made.
- Counter payments (cash, bKash, Nagad, card) **record** money you actually received; they do not charge anything.

### Defaults and optional services

- Tax/VAT and service charge are configurable and default to 0 / disabled. Set your own legal rates and BIN.
- Pickup/delivery, automatic backups, direct printers, staff email digests, native courier, technical email alerts and purchase automation are **off** until configured.
- Email/SMS/push only send real messages once you supply credentials and users opt in. A local private outbox mode exists for testing email.
- PWA install and browser GPS require HTTPS (or localhost).
- Keep a separate secure copy of encryption, backup and MFA keys.

### Reports

Reports use Bangladesh time (Asia/Dhaka, UTC+6), inclusive date ranges up to 366 days, and `paidAt` as the date. "Collected" means food sales plus service charge. This is not a profit report: unpaid bills, cancelled orders and event deposits are excluded.

### Photos and QR codes

Photos are limited to 4 MB and 16 megapixels; the server re-encodes them as metadata-free WebP within 1200 px, and only approved public photos are served. QR links can be shared, so staff should match the table before accepting an order. Clearing browser data can remove a guest's history and review access.

---

## Testing and Production Readiness

```bash
npm test
```

A local MongoDB replica set must be running. Tests create a random temporary database and delete it afterwards. **Never run tests against a production connection.** Coverage includes workflow, access control, stale prices, concurrent retries, roles, shared bills, service charge, concurrent payments, receipts, reviews, ordering pause, QR replacement, event overlap and deposit verification.

Health check:

```bash
curl http://localhost:3000/healthz     # expected: {"status":"ok"}
```

(On Windows use `curl.exe`.)

Before real use you need: HTTPS (mandatory when `NODE_ENV=production`), authenticated MongoDB, persistent `data/reviews` storage, database and media backups, a secure environment, and separate staff access. Set `TRUST_PROXY` correctly behind a proxy. The local Compose database has no authentication and binds to localhost only, so it is not a public hosting setup. Acceptance-test your menu, fees, staff workflow, event terms, tax rules and real devices before the first sale. This is a runnable first product version; hosting, merchant onboarding and operational approval are separate tasks.

---

## Troubleshooting

| Problem | Solution |
| --- | --- |
| Missing configuration | Run `npm run setup` and check the URIs/origin in `.env` |
| MongoDB connection refused | Start Docker Desktop; check Compose health and port 27017 conflicts |
| Transaction error | Use a replica set or Atlas, not standalone MongoDB |
| Frontend build missing | Run `npm run build`, then `npm start` |
| Port 3000 busy | Set `PORT=3001` and `APP_ORIGIN=http://localhost:3001`; restart and regenerate QR codes |
| Table closed / QR invalid | Open the table in Staff; use the new link/card if the QR was rotated |
| Price or options changed | Refresh the menu and re-add the item with the correct options |
| Bill will not finalize | Serve or cancel any unfinished ticket from the same visit |
| Changed `.env` password but login fails | Existing passwords are hashed in the database; seeding does not reset existing accounts |

### Podman / old replica-set initialization issue

If the MongoDB container runs but is unhealthy and logs `no replset config has been received`, check the status first:

```bash
docker compose exec -T mongo mongosh --quiet --host 127.0.0.1 --eval 'rs.status()'
```

Only if the configuration is confirmed missing, initialize it once:

```bash
docker compose exec -T mongo mongosh --quiet --host 127.0.0.1 --eval 'rs.initiate({_id:"rs0",members:[{_id:0,host:"localhost:27017"}]})'
```

When you see `ok: 1`, confirm with `docker compose ps` that it is healthy. Already-initialized databases do not need this. Do not run any volume delete or reset commands.

---

## References

- [React](https://react.dev/)
- [Vite](https://vite.dev/guide/)
- [Express](https://expressjs.com/)
- [MongoDB transactions](https://www.mongodb.com/docs/manual/core/transactions/)
- [Node.js](https://nodejs.org/en/download)
- [Docker Desktop](https://docs.docker.com/desktop/)
- [Ollama](https://ollama.com/)
