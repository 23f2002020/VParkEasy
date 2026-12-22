# VParkEasy: Vehicle Parking Management System

VParkEasy is a parking booking platform with a second service built on top of it: on-demand **ride captains and valet drivers**. People can find a lot, pick an exact slot on a map, book it, pay, extend the stay and check in and out. They can also request a ride or valet pickup for their car, choosing the pickup and drop-off points on a real map with the price shown upfront.

One Flask backend and one Vue 2 app serve four different screens from the same code and the same database: a public landing page, a parking customer dashboard, a lot owner (admin) console, and a driver partner dashboard.

This README explains what is built, how the pieces fit together, and how the database tables link.

<!-- Add 3 or 4 screenshots here, for example:
![Landing page](docs/screenshots/landing.png)
![Slot map](docs/screenshots/slot-map.png)
![Admin dashboard](docs/screenshots/admin.png)
![Driver dashboard](docs/screenshots/driver.png)
-->

## Contents

1. [Who uses it](#1-who-uses-it)
2. [Tech stack](#2-tech-stack)
3. [Architecture](#3-architecture)
4. [The four screens and how they connect](#4-the-four-screens-and-how-they-connect)
5. [Workflows](#5-workflows)
6. [Database and how the tables link](#6-database-and-how-the-tables-link)
7. [Business rules](#7-business-rules)
8. [API reference](#8-api-reference)
9. [Configuration](#9-configuration)
10. [Background jobs: Redis and Celery](#10-background-jobs-redis-and-celery)
11. [Tests](#11-tests)
12. [Docker](#12-docker)
13. [Project layout](#13-project-layout)
14. [Troubleshooting](#14-troubleshooting)
15. [Limitations and future work](#15-limitations-and-future-work)
16. [What I learned](#16-what-i-learned)
17. [Author and license](#17-author-and-license)

---

## 1. Who uses it

| User | Signs in at | Lands on | What they can do |
|---|---|---|---|
| **Visitor** | none | `/` | Sees a landing page with live numbers (lots, bookings, driver partners) read from the database, and links to sign in or register |
| **Parking customer** | `/login` (User tile) | `/app` | Finds lots and amenities, opens the slot map, books a slot for an exact date and time, adds extras such as EV charging or a car wash, pays, extends the stay, checks in and out, pays overstay fines, sees every payment, buys a subscription plan, and books a ride or valet with pickup and drop-off pins on a real map |
| **Lot owner (admin)** | `/login` (Lot owner tile) | `/admin` | Sees KPIs and charts, creates and edits lots (rows × columns × floors, and slots are generated), watches a live slot board, runs a front desk (check in, check out, collect or waive fines, cancel), manages users, transactions and plans, and reviews driver partners, rides and valet jobs |
| **Driver partner** (ride captain or valet driver) | `/partner/login` | `/partner` | Registers, submits KYC (and a vehicle if a ride captain), goes online, accepts nearby jobs, navigates on the same map the rider used, runs the job step by step, captures handover photos (valet), and sees earnings, ratings and notifications |

**Two sign-in pages, one account system.** Customers and lot owners use `/login`. Ride captains and valet drivers use `/partner/login`. Both call the same `POST /api/login` endpoint. The only difference is a `login_as` field (`user`, `admin` or `driver`) and the role the account is checked against. Inside the database the driver partner role is simply called `driver`, but every screen says "driver partner", "ride captain" or "valet driver" so it never gets confused with the parking customer.

## 2. Tech stack

| Layer | Technology | Why I used it |
|---|---|---|
| Backend | Python, **Flask 3**, **Flask-RESTful** | One small `Resource` class per group of endpoints, so it is easy to follow a request from the URL to the response |
| Login and roles | **Flask-Security-Too** with token auth (`Authentication-Token` header) | Password hashing, roles and CSRF handling already exist, and tokens suit a JSON API used by a single-page app |
| Database | **SQLite** in WAL mode, through **SQLAlchemy 2** and Flask-SQLAlchemy | Nothing to install, and reads keep working while a write is in progress, which matters when riders and drivers poll at the same time |
| Background jobs | **Celery** and **Redis**, with a built-in fallback | Reminders and overstay checks use Celery when Redis is running, and a thread inside the app when it is not |
| Email | Flask-Mail, or a file outbox in `instance/outbox/` | No SMTP account needed, and every email can still be read as a text file |
| Frontend | **Vue 2** (Options API) loaded with a plain `<script>`, no build step | Edit a `.js` file and refresh. No Webpack, Vite or `npm run build` |
| Routing | **Vue Router 3** in history mode, with lazy-loaded views | Each dashboard only downloads when you open it |
| Charts | **Chart.js** | KPI graphs on the admin pages |
| Maps | **Leaflet** with **OpenStreetMap** tiles | Real pickup and drop-off pins. The only feature that needs the internet |
| Icons | **Bootstrap Icons** | Used across all screens |
| Libraries | Stored locally in `static/vendor/` | The whole UI is served by the app, not from a CDN |
| Tests | **pytest**, Flask's test client, in-memory SQLite | Fast, with no network |

## 3. Architecture

### 3.1 The big picture

```mermaid
flowchart TB
    subgraph Browser["Browser"]
        SPA["Vue 2 app<br/>landing, user, admin, partner views"]
        Router["Vue Router<br/>role-based navigation guard"]
        Session["session.js<br/>token and user in localStorage"]
        Client["api.js<br/>fetch wrapper, adds the token header"]
        SPA --> Router
        SPA --> Client
        Client --> Session
    end

    subgraph Server["Flask app"]
        Routes["routes.py<br/>serves the app shell for non-API URLs"]
        Api["Flask-RESTful API<br/>resources/*.py"]
        Security["Flask-Security-Too<br/>tokens, hashing, roles"]
        Services["Service layer<br/>booking, driver, pricing, availability, payments"]
        Models["SQLAlchemy models<br/>models.py"]
    end

    DB[("SQLite<br/>WAL mode")]
    Redis[("Redis<br/>optional")]
    Worker["Celery worker and beat<br/>reminders, overstay scan, housekeeping"]
    Fallback["In-app thread and scheduler<br/>used when Redis is down"]
    Tiles["OpenStreetMap tiles<br/>the only external call"]
    Outbox["instance/outbox/*.txt<br/>used when no SMTP is set"]

    Client -- "JSON and token" --> Api
    Router -. "page navigation" .-> Routes
    Api --> Security
    Api --> Services
    Services --> Models
    Models --> DB
    Services -- "queue a job" --> Redis
    Redis --> Worker
    Worker --> Models
    Services -. "Redis unreachable" .-> Fallback
    Fallback --> Models
    Worker -.-> Outbox
    Fallback -.-> Outbox
    SPA -- "map images only" --> Tiles
```

### 3.2 Three backend layers

Each layer has one job.

1. **Resources (`Applications/resources/*.py`).** One class per group of endpoints (`bookings.py`, `mobility.py`, `driver.py`, `admin.py` and so on). A resource reads the request, calls one service function and returns JSON. It contains no business rules.
2. **Services (`booking_service.py`, `driver_service.py`, `pricing.py`, `availability.py`, `payments.py`, `subscriptions.py`).** Every rule lives here: validation, state changes, money calculations and conflict checks. The tests call these both directly and through the HTTP layer, so the same logic is checked twice.
3. **Models (`models.py`).** SQLAlchemy tables, plus a few small derived properties such as `Reservation.display_status` and `Driver.can_go_online`.

`Applications/factory.py` has `create_app()`, which wires everything together. It builds the Flask app, sets up Flask-Security, registers the API, connects the database, starts Celery or the built-in scheduler depending on whether Redis answers, and loads demo data. On every start it also runs a **legacy schema guard**. It compares the columns every model expects with what is actually in the database file, and if a column is missing it moves the old database aside as `*.legacy-backup` and creates a fresh one, instead of crashing on the first request.

### 3.3 The frontend

There is no build step. `templates/index.html` loads Vue, Vue Router, Chart.js and Leaflet with plain `<script>` tags, then loads `static/js/main.js` as an ES module. Each page is one `.js` file that exports a Vue component whose `template` is a normal string, which Vue compiles in the browser.

- **`main.js`** starts the Vue app and installs a global handler that sends you back to `/login` whenever a token is rejected.
- **`router.js`** defines three role-protected groups (`/app`, `/admin`, `/partner`) plus the public pages. One navigation guard checks each route's role and sends you to the right login page or dashboard.
- **`session.js`** keeps the token and user in `localStorage`, so a refresh does not sign you out.
- **`api.js`** is the single `fetch()` wrapper. It adds the token header, turns errors into messages from the server, and clears the session on an expired token.
- **Shared libraries.** `partnerLib.js` holds the job card, photo picker, map components and status helpers once, and `mobilityLib.js` re-exports them for the rider pages. That is why riders and drivers always see the same map and the same status wording.
- **"Live" pages poll.** The driver job list, the admin front desk and a job's status ask the server again every few seconds. There are no WebSockets.

### 3.4 Identity and permissions

There is one `User` table, a `Role` table and a `user_roles` join table. A user can have the `user`, `admin` or `driver` role. A driver partner is an ordinary user who also has a one-to-one `Driver` row holding the KYC, vehicle and availability. No second login system was needed.

The router guard only controls which pages you see. **The API enforces permissions.** Base classes in `resources/base.py` (`UserResource`, `AdminResource`, `DriverResource`) check the role once, and the service functions check that a booking, ride or driver profile really belongs to the caller.

### 3.5 Background jobs

`TASK_MODE` (default `auto`) decides how a job runs. At start-up the app pings Redis once. If Redis answers, reminders, overstay scans and housekeeping run as Celery tasks on the schedule in `CELERY["beat_schedule"]`. If not, a scheduler thread inside the web process runs the same functions on the same schedule. Dispatching a job returns straight away either way, so a booking never waits on Redis. `GET /api/health` and the admin **System** page show which mode is active.

### 3.6 Maps

Everything else in the app is local or simulated. KYC documents are approved by a human admin, payments go through a dummy gateway, and fares come from a fixed formula. Real map tiles are the one exception, so a rider can drop a genuine pickup pin on a street map and a driver can see the same map. Leaflet itself is stored locally, and only the tile images come from OpenStreetMap. If they cannot load, the map turns grey and the rest still works. There is no turn-by-turn routing. The path is a straight line between two coordinates, scaled by `ROAD_DISTANCE_FACTOR` to roughly match road distance.

## 4. The four screens and how they connect

```mermaid
flowchart LR
    Visitor(("Visitor")) --> Landing["Landing page /"]
    Landing -->|"sign in or register"| Login["/login"]
    Landing -->|"partner sign in or register"| PLogin["/partner/login"]

    Login -->|"login_as user"| UserApp["User dashboard /app"]
    Login -->|"login_as admin"| AdminApp["Admin dashboard /admin"]
    PLogin -->|"login_as driver"| PartnerApp["Partner dashboard /partner"]

    UserApp <-->|"book, pay, extend, check in and out"| Booking[("Reservation and<br/>PaymentTransaction")]
    UserApp <-->|"request a ride or valet, pay"| Mobility[("Ride or ValetRequest and<br/>PaymentTransaction")]
    Mobility -.->|"optional link"| Booking
    PartnerApp <-->|"accept, advance, complete jobs"| Mobility
    AdminApp -->|"lots, slots, front desk, users, plans"| Booking
    AdminApp -->|"KYC review, job monitor, revenue"| PartnerApp
    AdminApp -->|"platform-wide overview"| Mobility
```

**Landing page (`views/landing/Landing.js`).** A marketing page that still calls `GET /api/public/overview` for live counts. Its header and footer are the only places that link to both sign-in pages.

**User dashboard (`/app`).** `UserLayout.js` is the shell. The views run in order: `FindParking`, then `BookingWizard` (date and time, slot map, extras, pay), then `MyBookings` and `BookingDetail` (extend, check in and out, cancel, pay a fine), then `Payments`, `Plans`, and the ride and valet pages `Mobility`, `RequestMobility` and `MobilityDetail`. A booking's detail page offers "Need a ride or valet?", which opens the request form already filled with that lot.

**Admin dashboard (`/admin`).** `AdminLayout.js` is the shell, with these views:
- `AdminOverview` and `AdminReports` for KPIs and charts
- `AdminLots` and `AdminSlotBoard` to create lots and watch every slot live
- `AdminOperations` for the front desk
- `AdminUsers`, `AdminTransactions` and `AdminPlans`
- `AdminSystem` for Redis, Celery and mail status
- `AdminDrivers` and `AdminDriverDetail` for the driver directory and KYC and vehicle review
- `AdminMobility` for every ride and valet job on the platform
- `AdminDriverRevenue` for platform commission against driver payouts

Any lot admin can view the driver directory. Only the account named in `PLATFORM_ADMIN_EMAIL` can approve KYC or vehicles or see the revenue report, and that is enforced on the server, not just hidden in the UI.

**Partner dashboard (`/partner`).** `PartnerLayout.js` is the shell, with `PartnerKyc` and `PartnerVehicle` for documents, an online toggle that only works once KYC (and a vehicle, for ride captains) is approved, `PartnerJobs` and `PartnerJobDetail` for the job pool and each job, and `PartnerEarnings`, `PartnerRatings` and `PartnerNotifications`. A ride captain only ever sees rides, and a valet driver only ever sees valet jobs. The server filters this, not just the browser.

**How they connect.**
- One login endpoint sends each role to its own dashboard.
- A ride or valet request can link to a parking booking through `reservation_id`, which pre-fills the lot name. This is the only direct data link between the parking side and the driver side.
- Every kind of charge is one row in `payment_transaction`.
- One admin console oversees both sides.
- Map components and status labels are written once and imported by both rider and driver pages.

## 5. Workflows

### 5.1 Booking a parking slot

```mermaid
sequenceDiagram
    actor U as Customer
    participant V as Vue app
    participant A as Flask API
    participant S as booking_service
    participant D as SQLite

    U->>V: Find parking, pick a lot, pick date and time
    V->>A: GET slot map for that lot and time
    A->>S: availability.slot_map
    S->>D: Look up overlapping bookings and buffers
    D-->>S: Rows
    S-->>V: Each slot is available, booked, buffer or blocked
    U->>V: Pick a slot, add extras, choose card or UPI
    V->>A: POST bookings quote
    A-->>V: Itemised price
    U->>V: Confirm
    V->>A: POST bookings
    A->>S: booking_service.create
    S->>D: Re-check the slot is still free
    S->>D: Insert reservation and add-ons
    S->>D: Insert payment transaction
    D-->>S: Committed
    S-->>V: 201 and the booking
    V-->>U: Opens the booking detail page
```

The server checks the slot again just before saving, so two people cannot book the same slot at the same moment. A declined payment creates no booking, because the whole thing runs as one transaction.

### 5.2 Requesting a ride

```mermaid
sequenceDiagram
    actor R as Rider
    participant V as Vue app
    participant A as Flask API
    participant S as driver_service
    participant D as SQLite
    actor C as Ride captain

    R->>V: Drops a pickup pin and a drop pin on the map
    V->>A: POST rides quote
    A->>S: estimate_ride_fare
    S-->>V: Distance and a low to high price band
    R->>V: Taps Request ride
    V->>A: POST rides
    A->>S: request_ride, which measures the distance again itself
    S->>D: Insert ride as REQUESTED plus status history
    C->>A: GET available rides, polled every few seconds
    A-->>C: Pool of unassigned rides
    C->>A: POST accept
    A->>S: accept_ride, which locks the row and checks it is still free
    S->>D: Set driver and status ACCEPTED, driver becomes BUSY
    C->>A: arriving, arrived, start
    R->>V: Watches the same map, with a marker moving to the drop
    C->>A: POST complete
    S->>D: Insert RideFare from the real elapsed time, ride completed
    R->>A: POST pay
    S->>D: Insert payment with purpose ride_fare
```

The final fare is worked out when the ride ends, from the real time taken, so it can differ from the estimate shown upfront.

### 5.3 Job steps

| Job | Steps the driver moves through |
|---|---|
| Ride | accept, arriving, arrived, start, complete (or reject or cancel) |
| Valet | accept, go to pickup, record pickup (with photo), in transit, record drop-off (with photo), complete (or cancel) |

A driver can never set themselves to `BUSY`. The server does that when they accept a job.

## 6. Database and how the tables link

Every table is a SQLAlchemy model in `Applications/models.py`, with no raw SQL and no second schema file. There are about 24 tables, split here into the parking side and the driver side. They are almost independent. Only `user` and `payment_transaction` are shared.

### 6.1 Accounts, lots and bookings

```mermaid
erDiagram
    USER ||--o{ USER_ROLES : has
    ROLE ||--o{ USER_ROLES : grants
    USER ||--o{ PARKING_LOT : owns
    USER ||--o{ RESERVATION : books
    USER ||--o{ PAYMENT_TRANSACTION : pays
    USER ||--o{ SUBSCRIPTION : purchases

    PARKING_LOT ||--o{ PARKING_SPOT : contains
    PARKING_LOT ||--o{ LOT_AMENITY : offers
    AMENITY ||--o{ LOT_AMENITY : "priced as"
    PARKING_LOT ||--o{ RESERVATION : "booked at"
    PARKING_SPOT ||--o{ RESERVATION : "reserved on"

    RESERVATION ||--o{ RESERVATION_ADDON : includes
    AMENITY ||--o{ RESERVATION_ADDON : "billed as"
    RESERVATION ||--o{ BOOKING_EVENT : logs
    RESERVATION ||--o{ PAYMENT_TRANSACTION : "paid by"

    SUBSCRIPTION_PLAN ||--o{ SUBSCRIPTION : "sold as"
    SUBSCRIPTION ||--o{ PAYMENT_TRANSACTION : "paid by"
```

| Table | Key columns | Notes |
|---|---|---|
| `user` | `id`, `username`, `email`, `password` (hashed), `fs_uniquifier`, `phone`, `free_minutes_allowed`, `free_minutes_used` | The one table for every kind of account |
| `role`, `user_roles` | `name` (`user`, `admin`, `driver`) | Flask-Security's tables. `user_roles` is the many-to-many join |
| `parking_lot` | `admin_id` → `user.id`, `rows`, `columns`, `floors`, `price_per_hour`, `buffer_minutes` | One admin can own several lots |
| `parking_spot` | `lot_id` → `parking_lot.id`, `floor`, `row_idx`, `col_idx`, `label`, `slot_type`, `retired` | Created and retired automatically when a lot's size changes. Never deleted, so booking history stays valid |
| `amenity`, `lot_amenity` | `code`, `category` (`bookable` or `onsite`), `price` | A catalogue (EV charging, car wash and more) plus a per-lot price |
| `reservation` | `user_id`, `lot_id`, `slot_id`, `start_time`, `end_time`, `state`, `fine_amount`, `hourly_rate` | The core booking. It saves the price at booking time, so a later price change never rewrites history |
| `reservation_addon` | `reservation_id`, `amenity_id`, `unit_price`, `total` | One row per extra bought with a booking |
| `booking_event` | `reservation_id`, `kind`, `message` | Append-only timeline shown on the booking page |
| `subscription_plan`, `subscription` | `plan_type` (`user` or `admin`), `max_lots`, `free_parkings`, `free_washes`, `end_date` | A plan, and a user's purchase of it |
| `payment_transaction` | `user_id`, `amount`, `method`, `purpose`, and one of `reservation_id`, `subscription_id`, `ride_id`, `valet_id` | The one ledger for every charge |

### 6.2 Driver partners, rides and valet jobs

```mermaid
erDiagram
    USER ||--o| DRIVER : "can have a profile"
    USER ||--o{ RIDE : requests
    USER ||--o{ VALET_REQUEST : requests

    DRIVER ||--o{ DRIVER_KYC : submits
    DRIVER ||--o{ DRIVER_VEHICLE : registers
    DRIVER ||--|| DRIVER_AVAILABILITY : has
    DRIVER ||--o{ RIDE : accepts
    DRIVER ||--o{ VALET_REQUEST : accepts
    DRIVER ||--o{ DRIVER_RATING : receives
    DRIVER ||--o{ DRIVER_NOTIFICATION : receives

    RESERVATION ||--o{ RIDE : "optionally linked"
    RESERVATION ||--o{ VALET_REQUEST : "optionally linked"
    PARKING_LOT ||--o{ VALET_REQUEST : "optionally at"

    RIDE ||--o{ RIDE_STATUS_HISTORY : logs
    RIDE ||--|| RIDE_FARE : "priced by"
    RIDE ||--o| DRIVER_RATING : "rated by"
    RIDE ||--o{ PAYMENT_TRANSACTION : "paid by"

    VALET_REQUEST ||--o{ VALET_STATUS_HISTORY : logs
    VALET_REQUEST ||--o{ VEHICLE_HANDOVER : "proven by"
    VALET_REQUEST ||--o| DRIVER_RATING : "rated by"
    VALET_REQUEST ||--o{ PAYMENT_TRANSACTION : "paid by"
```

| Table | Key columns | Notes |
|---|---|---|
| `driver` | `user_id` → `user.id` (unique), `driver_type` (`ride_captain` or `valet_driver`), `licence_number`, `account_status` | The profile row that makes a user a driver partner |
| `driver_kyc` | `driver_id`, `status` (`PENDING`, `APPROVED`, `REJECTED`, `EXPIRED`), `reviewed_by_id` → `user.id` | A new row for every submission or decision. Nothing is edited in place |
| `driver_vehicle` | `driver_id`, `reg_number`, `vehicle_type`, `status` | Ride captains only, because valet drivers use the rider's own car |
| `driver_availability` | `driver_id` (unique), `status` (`AVAILABLE`, `OFFLINE`, `BUSY`) | One row per driver |
| `ride` | `rider_id`, `driver_id` (empty until accepted), `reservation_id` (optional), pickup and drop labels and lat/lng, `distance_km`, `status` | The trip record. Distance is measured on the server from the pins, never trusted from the browser |
| `ride_status_history` | `ride_id`, `status`, `note` | Append-only timeline shown to rider and captain |
| `ride_fare` | `ride_id` (unique), `base_fare`, `distance_fare`, `time_fare`, `waiting_fee`, `surge_multiplier`, `total`, `platform_fee`, `driver_earning`, `paid` | Created once when the ride completes, from the real elapsed time |
| `valet_request` | `rider_id`, `driver_id`, `reservation_id` and `lot_id` (optional), `request_type`, `vehicle_number`, pickup and drop fields, `distance_km`, `status`, `fee`, `paid` | The valet job, with the same map fields as a ride |
| `valet_status_history` | `valet_id`, `status`, `note` | Append-only timeline |
| `vehicle_handover` | `valet_id`, `stage` (`pickup` or `dropoff`), `photo`, `condition_notes`, `fuel_level_percent` | Proof captured at each end of a valet job |
| `driver_rating` | `driver_id`, exactly one of `ride_id` or `valet_id`, `rider_id`, `stars`, `review` | A rating belongs to one completed job |
| `driver_notification` | `driver_id`, `kind`, `title`, `message`, optional `ride_id` or `valet_id`, `read_at` | In-app messages such as a new job or a KYC decision |

### 6.3 Design choices

- **One account table.** A driver partner is a normal user with an extra `driver` row.
- **One payment table.** `purpose` says what was paid for (`booking`, `extension`, `fine`, `subscription`, `refund`, `ride_fare`, `valet_fee`). At most one of `reservation_id`, `subscription_id`, `ride_id` and `valet_id` is set. A plain booking charge leaves all four empty. The admin transactions page, a driver's earnings and a rider's payments are all simple filters on this one table.
- **Slots are never deleted.** They are marked `retired`.
- **Prices are saved at booking time.** A later rate change does not touch old bookings.
- **Histories only grow.** Booking events, ride and valet status history and KYC decisions are added to, never edited.

## 7. Business rules

All of these are enforced on the server.

- **Time.** Every timestamp is stored in UTC and sent as ISO-8601 with an offset. The browser converts local time to UTC before sending and back for display. It also corrects for a wrong computer clock using the server's time.
- **Booking length.** Minimum 30 minutes, maximum 72 hours, and at most 30 days ahead. Billing is per started 15-minute block at the lot's hourly rate.
- **45-minute buffer.** After every booking a slot rests for the lot's turnaround gap on both sides (default 45 minutes, editable per lot). A slot inside the gap shows as `buffer` on the map and cannot be booked.
- **Extending.** Any time before your end, in 15-minute steps, at the same hourly rate, and only if the slot is free up to the next booking minus its buffer.
- **Overstay fine.** 1.5 times the hourly rate per started 15 minutes past your end time, capped at 24 hours, until you check out. It blocks new bookings until it is paid, waived, or paid at the counter.
- **Check-in and cancelling.** Check-in opens 15 minutes before the start. Cancelling at least 60 minutes before the start refunds 100%, otherwise 50%.
- **Rides and valet.** Fare is `base + distance_km × per_km_rate + minutes × per_min_rate`, plus a peak-hour surge, plus a waiting fee after a free grace period, plus a cancellation fee only once a driver has actually reached the rider or vehicle. The upfront estimate uses the same formula with an assumed average speed, shown as a low to high band, because the real fare depends on wait time and the surge when a captain accepts.
- **Dummy payments.** Card `4111 1111 1111 1111` (any future expiry and CVV) succeeds. `4000 0000 0000 0002` is declined and `4000 0000 0000 9995` is insufficient funds. Any UPI id works except one starting with `fail`. No real money moves.

## 8. API reference

Every endpoint returns JSON. Send the token from `POST /api/login` in the `Authentication-Token` header.

**Public or any signed-in account**
`/api/health` · `/api/time` · `/api/public/overview` · `/api/register` · `/api/login` · `/api/logout` · `/api/me` · `/api/profile` · `/api/demo/clock` · `/api/plans` · `/api/subscription`

**Parking customer**
`/api/lots` · `/api/lots/<id>` · `/api/lots/<id>/slot-map?start&end` · `/api/bookings/quote` · `/api/bookings` · `/api/bookings/<id>` · `/api/bookings/<id>/{extend-quote,extend,check-in,check-out,pay-fine,cancel}` · `/api/payments`

**Rider-side rides and valet**
`/api/rides/quote` · `/api/rides` · `/api/rides/<id>` · `/api/rides/<id>/{cancel,pay,rate}` · `/api/valet/quote` · `/api/valet` · `/api/valet/<id>` · `/api/valet/<id>/{cancel,pay,rate}`

**Driver partner (role `driver`)**
`/api/driver/register` · `/api/driver/me` · `/api/driver/kyc` · `/api/driver/vehicle` · `/api/driver/availability` · `/api/driver/rides?scope=available|mine` · `/api/driver/rides/<id>/{accept,reject,arriving,arrived,start,complete,cancel}` · `/api/driver/valet?scope=available|mine` · `/api/driver/valet/<id>/{accept,go-to-pickup,record-pickup,in-transit,record-dropoff,complete,cancel}` · `/api/driver/earnings` · `/api/driver/ratings` · `/api/driver/notifications`

**Admin (lot owner)**
`/api/admin/{overview,reports,lots,slots,bookings,users,transactions,plans,system}`

**Admin: driver partner oversight.** The directory is open to any lot admin. KYC and vehicle decisions, the rides and valet monitor and the revenue report are for the platform admin only.
`/api/admin/drivers` · `/api/admin/drivers/<id>` · `/api/admin/drivers/<id>/kyc` · `/api/admin/drivers/<id>/status` · `/api/admin/driver-vehicles/<id>/review` · `/api/admin/rides` · `/api/admin/valet` · `/api/admin/driver-revenue`

## 9. Configuration

Copy `.env.example` to `.env` and change what you need. It is loaded automatically, and every setting is optional.

| Variable | Default | Meaning |
|---|---|---|
| `SECRET_KEY`, `SECURITY_PASSWORD_SALT` | development values | Set both before deploying and before the first start. The salt is part of every password hash |
| `DATABASE_URL` | `sqlite:///vehicle_Parking.sqlite3` | Any SQLAlchemy URL |
| `REDIS_URL` | `redis://localhost:6379/0` | Celery broker and result backend |
| `TASK_MODE` | `auto` | `auto`, `celery` (fail loudly) or `inline` (never touch Redis) |
| `MAIL_SERVER`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` | empty | Leave empty and emails go to `instance/outbox/` |
| `BUFFER_MINUTES_DEFAULT` | `45` | Gap between two bookings on a slot |
| `FINE_MULTIPLIER` | `1.5` | Overstay fine multiplier on the hourly rate |
| `WELCOME_FREE_MINUTES` | `60` | One-time free parking for a new user (0 turns it off) |
| `RIDE_BASE_FARE`, `RIDE_PER_KM_RATE`, `RIDE_PER_MIN_RATE`, `VALET_BASE_FEE`, `VALET_PER_KM_RATE` | see `config.py` | Fare and fee formula constants |
| `ROAD_DISTANCE_FACTOR`, `RIDE_AVG_SPEED_KMPH` | `1.3`, `25.0` | Turn a straight-line distance into a road-like distance and an upfront time guess |
| `PLATFORM_ADMIN_EMAIL` | `user@admin.com` | The one admin who can review driver KYC and see the revenue report |
| `APP_TIMEZONE` | `Asia/Kolkata` | Used in emails, daily reports and peak-hour surge |
| `DEMO_MODE`, `SEED_DEMO_DATA` | `true` | Demo clock and demo data. Turn both off in production |
| `APP_ENV` | `development` | `production` turns debug, demo mode and demo data off by default |
| `HOST`, `PORT` | `127.0.0.1`, `5000` | Where `python app.py` listens |

## 10. Background jobs: Redis and Celery

The app works without Redis. For the full setup, run these three in separate terminals:

```bash
redis-server                  # Windows: WSL, Memurai, or docker run -p 6379:6379 redis:7-alpine
celery -A Applications.celery_worker.celery worker -l info     # Windows: add --pool=solo
celery -A Applications.celery_worker.celery beat -l info       # reminders every 5 minutes, housekeeping hourly
```

Helper scripts are in `scripts/run_worker.(sh|bat)` and `scripts/run_beat.(sh|bat)`. Check the active mode at any time with `GET /api/health` or the admin System page.

## 11. Tests

```bash
python -m pytest tests -q
```

There are 77 tests and they take about 35 seconds, with no network needed. I also tried the API by hand with Postman.

| File | Tests | What it covers |
|---|---|---|
| `tests/test_booking_flow.py` | 37 | Login and roles, slot generation, the 45-minute buffer, time zones, extensions, overstay fines, cancellation refunds, payments, plans and JSON error handling |
| `tests/test_driver_domain.py` | 38 | Driver registration, KYC and vehicle approval, the ride and valet step rules, the fare and fee split, the shared job pool, cancellation fee timing, reservation linking, platform-admin-only endpoints, the upfront quote endpoints, and that the server measures distance itself from map pins |
| `tests/test_db_migration_guard.py` | 2 | The legacy schema guard fixes an old database instead of crashing |

## 12. Docker

```bash
docker compose up --build
```

This starts Redis, the web app on http://localhost:5000, a Celery worker and Celery beat, sharing one SQLite volume.

## 13. Project layout

```
app.py                      entry point (python app.py)
Applications/
  factory.py                create_app(): config, security, API, Celery, database, demo data, schema guard
  config.py                 every setting, read from the environment
  models.py                 every table
  pricing.py                parking money maths: billing blocks, fines, refunds, add-ons
  availability.py           slot availability, 45-minute buffer, slot maps
  booking_service.py        create, extend, check in, check out, cancel, fines
  driver_service.py         driver partner rules: KYC, vehicle review, online and offline,
                            ride and valet steps, fare and fee quotes, commission split,
                            handover photos, ratings, earnings, notifications
  payments.py, dummy_gateway.py, subscriptions.py
  utils.py                  clock, ISO time, money rounding, error type, distance maths
  task.py, celery_app.py, celery_worker.py     Celery tasks, dispatcher, built-in scheduler
  mailer.py, notifications.py                  emails (SMTP or the outbox folder)
  resources/                one file per group of endpoints: auth, public, lots, bookings,
                            plans, admin, driver, mobility
  routes.py                 serves the app shell for every non-API URL
templates/index.html        app shell, loads the libraries then static/js/main.js
static/js/                  Vue app: main.js, router.js, session.js, api.js, views, components
static/css/                 base, landing, user, admin and partner styles
static/vendor/              Vue, Vue Router, Chart.js, Leaflet, Bootstrap Icons (stored locally)
tests/                      pytest suite
scripts/                    setup and run helpers for Windows and macOS/Linux
Dockerfile, docker-compose.yml, .env.example
```

## 14. Troubleshooting

| Problem | Fix |
|---|---|
| `Unexpected token '<'` or a blank page after an API call | You are running an old copy. Start this project with `python app.py`. Every `/api/*` answer is JSON |
| Refreshing `/app/bookings` shows "Not found" | Start with `python app.py` or `flask --app app run`. The server returns the app shell for every non-API URL |
| Port 5000 is already in use (common on a Mac) | Run `PORT=5001 python app.py` |
| `No module named pkg_resources` | `pip install "setuptools<81"` (already pinned in `requirements.txt`) |
| Celery on Windows: `ValueError: not enough values to unpack` | Add `--pool=solo` to the worker command |
| `Error 111` or `10061` connecting to `localhost:6379` | Redis is not running. Start it, or ignore it, because the app falls back to in-app jobs |
| Old database from an earlier version | On the first start it is renamed to `*.legacy-backup` and a new one is created |
| No emails arrive | Without `MAIL_SERVER` they are saved as text files in `instance/outbox/` |
| The map area is grey | The map tiles need internet. Everything else still works without it |
| Times look wrong | Check your computer's time zone. The System page shows server time |
| Logged out after changing `SECRET_KEY` | Log in again, because tokens signed with the old key stop working |
| Demo logins stop working after changing `SECURITY_PASSWORD_SALT` | The salt is part of the password hash. Stop the app, delete `instance/vehicle_Parking.sqlite3` and start again |

## 15. Limitations and future work

- Payments use a dummy gateway. A real gateway would replace it.
- Maps show a straight line, not real road routing.
- Live pages poll every few seconds. WebSockets would make them instant.
- KYC and vehicle documents are approved by a person, with no automatic verification.
- SQLite suits a single server. A larger deployment would move to PostgreSQL through `DATABASE_URL`.

## 16. What I learned

This was part of my IIT Madras **MAD 2** project. I learned a lot while building it:

- **Celery and Redis.** I learned how to run background jobs, such as booking reminders and overstay checks, on a schedule with Celery beat. I also learned why the app should keep working when Redis is down, so I added a fallback that runs the same jobs inside the app.
- **Testing the API with Postman.** I used Postman to try the endpoints by hand, including logging in, sending the token header, checking what each role can and cannot do, and reading the error responses.
- **Automated tests with pytest.** I wrote tests for the booking rules, the fines, the refunds and the ride and valet steps, so I could change code without breaking them.
- **Token login and roles.** I used Flask-Security-Too and learned that permissions must be checked on the server, not only hidden in the browser.
- **Database design.** I learned how to link tables so one account table and one payment table could serve both the parking side and the driver side.
- **Time zones.** I store every time in UTC and convert it for display, which fixed bookings showing on the wrong date.
- **A Vue app with no build step**, and how a single-page app talks to a REST API.

## 17. Author and license

**Mohammed Sharukh**

Released under the [MIT License](LICENSE). Copyright (c) 2026 Mohammed Sharukh.
