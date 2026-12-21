# Event Ticketing API

Backend for an event ticketing platform built to fix the client's real problems:

| Client problem | Solution in this API |
| --- | --- |
| Sold 120 tickets for a 100-seat hall | Seats reserved with one atomic conditional `UPDATE` + DB `CHECK` constraints. Proven with 120 simultaneous requests (below). |
| People reserve and never pay | Reservations hold seats for **10 minutes**, then expire automatically (Celery task + Celery Beat sweep). |
| VIP / Regular tickets, promo codes with a usage limit | Ticket types per event; promo usage limit enforced atomically, even under concurrency. |
| Organizers want sales & earnings after the 10% fee | Per-event report + dashboard: sold, refunded, pending, gross, refunds, platform fee, net earnings. |
| Refunds are a mess | One clear, time-based refund policy, recorded refunds, seats returned to sale, double refunds impossible. |

## Tech stack

| Layer | Technology |
| --- | --- |
| API | FastAPI (Swagger UI at `/docs`) |
| Database | PostgreSQL 16, SQLAlchemy 2 (async, asyncpg) |
| Migrations | Alembic |
| Background jobs | Celery + Celery Beat, Redis as broker |
| Auth | JWT access + refresh tokens (PyJWT), bcrypt |
| Tests | pytest + httpx against real PostgreSQL |

## Architecture

```
HTTP request
  -> api/v1/*.py        thin routers: validation (Pydantic), auth dependencies
  -> services/*.py      business rules + transactions (one place per concern)
  -> models/*.py        SQLAlchemy ORM models + DB constraints
  -> PostgreSQL         single source of truth for seats, money and state

Celery worker/beat -> tasks/booking_tasks.py -> the same services
```

```
app/
  main.py            app, CORS, error handler
  core/              config, security (JWT/bcrypt), exceptions, celery app
  db/                Base, async engine/session
  models/            users, events, ticket_types, promo_codes, bookings,
                     booking_items, payments, refunds
  schemas/           request/response models
  api/v1/            auth, events, promos, bookings, organizer, health
  services/          auth, event, promo, inventory, booking, refund,
                     event_cancellation, revenue
  tasks/             booking expiry tasks + scheduling helper
scripts/             concurrent_booking.py (stress test), seed.py (demo data)
tests/               58 tests (unit + API + concurrency)
```

### Data model

```mermaid
erDiagram
    USERS ||--o{ EVENTS : organizes
    USERS ||--o{ BOOKINGS : makes
    EVENTS ||--o{ TICKET_TYPES : offers
    EVENTS ||--o{ PROMO_CODES : has
    EVENTS ||--o{ BOOKINGS : receives
    BOOKINGS ||--|{ BOOKING_ITEMS : contains
    TICKET_TYPES ||--o{ BOOKING_ITEMS : "booked as"
    PROMO_CODES ||--o{ BOOKINGS : "applied to"
    BOOKINGS ||--o{ PAYMENTS : "paid by"
    BOOKINGS ||--o| REFUNDS : "refunded by"
```

Key integrity rules enforced **by PostgreSQL**, not only by code:

- `ticket_types`: `available + reserved + sold = total`, each `>= 0`
- `promo_codes`: `reserved_uses + redeemed_uses <= usage_limit`
- `payments`: partial unique index, at most **one SUCCEEDED payment per booking**
- `refunds`: `booking_id` unique, so **a booking can be refunded at most once**
- `bookings` / `booking_items`: totals must match (`total = subtotal - discount`, `line_total = price * qty`)

### Booking lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING: POST /bookings (seats reserved)
    PENDING --> CONFIRMED: pay (seats sold)
    PENDING --> EXPIRED: 10 min passed (seats released)
    PENDING --> CANCELLED: customer cancels / event cancelled
    CONFIRMED --> REFUNDED: refund policy / event cancelled (seats back on sale)
```

Every transition locks the booking row (`SELECT ... FOR UPDATE`) and re-checks
the status, so payment, cancellation and the expiry worker can never both act
on the same booking (no double release, no "paid but expired").

## Setup

Prerequisites: Python 3.10+, Docker + Docker Compose. All commands run from `backend/`.

```bash
cd backend

# 1. PostgreSQL (host port 5433) + Redis (host port 6380)
docker compose up -d

# 2. Virtual environment + dependencies
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 3. Configuration
cp .env.example .env

# 4. Database schema + demo data
alembic upgrade head
python -m scripts.seed

# 5. API  ->  http://localhost:8000/docs
uvicorn app.main:app --reload

# 6. Background worker + scheduler (second terminal, venv active)
celery -A app.core.celery_app worker -B --loglevel=info
```

> Ports 5433/6380 are used so the containers don't clash with a locally
> installed PostgreSQL/Redis. In production run `worker` and `beat` as two
> separate processes; `-B` is a development shortcut.

Demo accounts created by the seed script (password `password123`):
`admin@ticketing.dev`, `organizer@ticketing.dev`, `customer@ticketing.dev`.

Customers and organizers sign up through `POST /auth/register`; **admins cannot**
(that would let anyone take over the platform). Create or promote admins from the server:

```bash
python -m scripts.create_admin ops@example.com "Ops Admin"   # asks for the password
python -m scripts.create_admin someone@example.com --promote # make an existing user an admin
```

An admin can manage every event (publish, cancel with refunds, promo codes), and
`/organizer/dashboard` shows platform-wide totals, including the platform's fee revenue.
Sample events use promo code `CONCERT20`.

### Environment variables (`.env.example`)

```dotenv
APP_NAME="Event Ticketing API"
ENVIRONMENT=development
CORS_ORIGINS=http://localhost:5173,http://127.0.0.1:5173

DATABASE_URL=postgresql+asyncpg://ticketing:ticketing@localhost:5433/ticketing
DATABASE_ECHO_SQL=false

REDIS_URL=redis://localhost:6380/0
CELERY_BROKER_URL=redis://localhost:6380/1
CELERY_RESULT_BACKEND=redis://localhost:6380/2

JWT_SECRET_KEY=change-me-in-production-use-a-long-random-string
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7
BCRYPT_ROUNDS=12

BOOKING_RESERVATION_MINUTES=10
PLATFORM_FEE_PERCENT=10
EXPIRY_SWEEP_INTERVAL_SECONDS=60
MAX_TICKETS_PER_BOOKING=10

TEST_DATABASE_URL=postgresql+asyncpg://ticketing:ticketing@localhost:5433/ticketing_test
```

## Using the API

Swagger: **http://localhost:8000/docs**. Click **Authorize** and log in with an
email + password (OAuth2 password flow); the token is then sent automatically.

**Money is always an integer in minor units (paisa)**: `250000` = 2,500.00 BDT.
This avoids floating-point rounding errors in prices, discounts, refunds and fees.

| Method | Endpoint | Who | Purpose |
| --- | --- | --- | --- |
| POST | `/api/v1/auth/register` | public | Register (CUSTOMER default, or ORGANIZER) |
| POST | `/api/v1/auth/login` | public | Get access + refresh tokens (form: `username`, `password`) |
| POST | `/api/v1/auth/refresh` | public | New token pair from a refresh token |
| GET | `/api/v1/auth/me` | any user | Current user |
| GET | `/api/v1/events` | public | Upcoming published events with live availability |
| GET | `/api/v1/events/{id}` | public | Event details |
| POST | `/api/v1/events` | organizer/admin | Create event (DRAFT), optionally with ticket types |
| PATCH | `/api/v1/events/{id}` | owner/admin | Edit event |
| POST | `/api/v1/events/{id}/publish` | owner/admin | Make bookable |
| POST | `/api/v1/events/{id}/cancel` | owner/admin | Cancel: refund all paid 100%, cancel pending |
| DELETE | `/api/v1/events/{id}` | owner/admin | Delete a DRAFT |
| POST | `/api/v1/events/{id}/ticket-types` | owner/admin | Add VIP/Regular/... |
| PATCH | `/api/v1/ticket-types/{id}` | owner/admin | Change price / capacity |
| POST | `/api/v1/events/{id}/promo-codes` | owner/admin | Create promo code |
| GET | `/api/v1/events/{id}/promo-codes` | owner/admin | List promo codes with usage |
| PATCH | `/api/v1/promo-codes/{id}` | owner/admin | Activate/deactivate, change limit |
| POST | `/api/v1/promo-codes/preview` | any user | Price preview for a cart + code |
| POST | `/api/v1/bookings` | customer | Reserve seats (10 min hold) |
| GET | `/api/v1/bookings/me` | customer | My bookings |
| GET | `/api/v1/bookings/{id}` | owner | Booking details |
| POST | `/api/v1/bookings/{id}/pay` | owner | Simulated payment (idempotent) |
| POST | `/api/v1/bookings/{id}/cancel` | owner | Cancel unpaid booking |
| GET | `/api/v1/bookings/{id}/refund-quote` | owner | What a refund would pay right now |
| POST | `/api/v1/bookings/{id}/refund` | owner | Refund per policy |
| GET | `/api/v1/organizer/events` | organizer/admin | My events (all statuses) |
| GET | `/api/v1/organizer/events/{id}/report` | owner/admin | Sales + revenue for one event |
| GET | `/api/v1/organizer/dashboard` | organizer/admin | Totals across my events |
| GET | `/api/v1/health` | public | DB + Redis connectivity |

Errors always look like `{"detail": "...", "code": "conflict"}`. Important status
codes: `401` not logged in, `403` wrong role / not your resource, `409` sold out,
promo limit reached, already paid/expired, `402` simulated payment declined,
`422` invalid input.

### Roles

| Role | Can |
| --- | --- |
| CUSTOMER | browse, book, pay, cancel, refund own bookings |
| ORGANIZER | create/manage **own** events, ticket types, promo codes; see own sales |
| ADMIN | everything an organizer can, for **all** events (created by seed script only) |

Authorization is checked on the server for every request (role dependency +
ownership check in the service), never only by hiding buttons in the UI.

## Proof: no overbooking

### How it works

```sql
UPDATE ticket_types
SET available_quantity = available_quantity - :qty,
    reserved_quantity  = reserved_quantity  + :qty
WHERE id = :ticket_type_id AND available_quantity >= :qty
RETURNING name, price;
```

The availability check and the decrement are **one statement**. PostgreSQL
row-locks the ticket type during the UPDATE, so concurrent bookings queue up
on that row and each re-checks `available_quantity >= qty` against the latest
committed value. If no row matches, the seats are gone and the API returns 409.
The whole booking (seats, promo use, booking rows) is one transaction, so a
failure anywhere rolls everything back.

### Stress script (real HTTP, real PostgreSQL, 4 uvicorn worker processes)

```bash
uvicorn app.main:app --workers 4          # terminal 1
python -m scripts.concurrent_booking      # terminal 2 (defaults: 100 seats, 120 requests)
python -m scripts.concurrent_booking --seats 10 --requests 50
```

Actual output: the client's exact incident, a 100-seat hall and 120 buyers at once:

```
====================================================
 CONCURRENT BOOKING TEST
====================================================
 Seats in hall               : 100
 Simultaneous requests       : 120 x 1 ticket(s)
 Duration                    : 2.63s
 201 Created (booked)        : 100
 409 Conflict (sold out)     : 20
 Other responses             : none
 Seats reserved/sold in DB   : 100 / 100
 Seats still available       : 0
----------------------------------------------------
 Overbooking prevented       : YES
 All sellable seats sold     : YES
====================================================
```

50 requests for 10 seats:

```
 201 Created (booked)        : 10
 409 Conflict (sold out)     : 40
 Seats reserved/sold in DB   : 10 / 10
 Overbooking prevented       : YES
```

**Does the test actually catch the bug?** Yes. I temporarily replaced the
atomic UPDATE with the naive "read row, check in Python, write new value"
approach and ran `test_50_concurrent_bookings_never_oversell`. Result:
`Counter({201: 50})`, meaning **50 bookings succeeded for 10 seats**, which is the
client's original bug (lost updates). With the atomic UPDATE: 10 succeed, 40 get 409.

### Automated tests

```bash
pytest -q          # 58 passed (needs the docker compose DB running)
```

The suite creates its own `ticketing_test` database. Highlights:

| Test | Proves |
| --- | --- |
| `test_50_concurrent_bookings_never_oversell` | 50 simultaneous requests, 10 seats -> exactly 10 x 201, 40 x 409 |
| `test_concurrent_multi_seat_bookings_fill_hall_exactly` | 60 x 3 seats into 100 -> exactly 33 win, 1 seat left |
| `test_concurrent_promo_use_respects_usage_limit` | 20 simultaneous uses of a 5-use code -> exactly 5 |
| `test_double_payment_race_charges_once` | 5 simultaneous payments -> 1 payment row |
| `test_pay_and_cancel_race_has_exactly_one_winner` | inventory consistent whichever wins |
| `test_expiry_is_idempotent` / `test_pay_and_expire_race_...` | seats never released twice |
| `test_payment_after_deadline_is_rejected` | late payment -> 409, seats released |
| refund tier tests | 100% / 50% / refused, event cancellation = 100% |
| revenue tests | fee and earnings math, refunds reduce fee |
| auth tests | 401 invalid token, 403 wrong role / other organizer's event |

## Reservation expiry

- `BOOKING_RESERVATION_MINUTES=10`: long enough to pay, short enough that
  abandoned carts don't block real buyers for long.
- **Layer 1:** when a booking is created, a Celery task is scheduled for its
  deadline (`expire_booking`).
- **Layer 2:** Celery Beat runs `expire_overdue_bookings` every 60 s and expires
  anything overdue (covers lost tasks after a worker restart or Redis blip).
  It uses `FOR UPDATE SKIP LOCKED` so it never waits on a booking that is
  being paid at that moment.
- **Layer 3:** the payment endpoint itself refuses (and expires) a booking whose
  deadline has passed, even if no worker ran yet.
- All three lock the booking and re-check `status = PENDING AND expires_at <= now`,
  so running them twice or at the same time is harmless (tested).

## Refund policy

| Time before the event starts | Refund |
| --- | --- |
| 48 hours or more | **100%** of the amount paid |
| 24 to 48 hours | **50%** |
| less than 24 hours | not refundable |
| organizer cancels the event | **100%**, always (automatic for every paid booking) |

- Refunds are for the **whole booking**, only for paid (CONFIRMED) bookings, at most once.
- The amount is based on what the customer actually paid (after promo discount).
- Refunded seats **go back on sale** immediately.
- `GET /bookings/{id}/refund-quote` shows the amount before the customer commits.

## Revenue and platform fee

```
gross revenue      = successful payments
retained revenue   = gross revenue - refunds
platform fee       = 10% of retained revenue   (integer, rounded half up)
organizer earnings = retained revenue - platform fee
```

Example: a 1,000 ticket is paid, then 50% refunded -> retained 500 -> fee 50 ->
organizer earns 450. Pending reservations are shown separately and never counted
as sold.

## Decisions

### Assumptions

- **No real payment gateway was specified**, so payment is simulated
  (`simulate_success` true/false). The confirmation logic is isolated so a real
  gateway webhook (SSLCommerz/Stripe) could call the same code.
- Refunds are processed instantly and simulated. With a real gateway the refund
  record would start as pending and be confirmed by the gateway.
- One currency (BDT); all amounts in paisa.
- Anyone can register as ORGANIZER (fine for a demo; production would need approval).
  ADMIN accounts cannot self-register.
- General admission per ticket type (no seat map / seat numbers).

### Key decisions and why

| Decision | Why |
| --- | --- |
| Inventory in PostgreSQL with an atomic conditional UPDATE | Removes the read-then-write race that caused 120 sales for 100 seats. No distributed lock needed. |
| `CHECK (available + reserved + sold = total)` and non-negative counters | A second safety net: even a bug elsewhere can't corrupt seat counts; the DB rejects the write. |
| Redis is **not** used for inventory | If Redis fails, expiry is delayed but overbooking is still impossible. One source of truth. |
| 10-minute reservation, 3 expiry layers | Per-booking task for promptness; Beat sweep for reliability; payment-time check for correctness. |
| Row lock on the booking for every state change | Pay / cancel / expire / refund serialize per booking: idempotent, no double release. |
| Idempotent payment + partial unique index | Double-clicking "Pay" or retrying never charges twice, enforced by the DB too. |
| **Promo use is reserved at booking, counted at payment, returned on expiry/cancel** | Abandoned carts don't burn limited codes, while the limit still holds under concurrency. |
| **Promo use is NOT restored on refund** | Otherwise "buy with code, refund, repeat" could recycle a limited promotion indefinitely. The customer still gets their (discounted) money back per policy. |
| Refund whole booking only, no manual approval | The policy is deterministic, so approval adds delay without adding judgment. Simpler and easier to audit. |
| Refund % based on time to event; under 24 h no refund | Late refunds leave seats that are hard to resell; clear tiers set customer expectations. |
| Event cancellation refunds 100% regardless of time | The customer didn't cause it. |
| Platform fee on **retained** revenue | When money is refunded, the platform shouldn't keep a fee on money it no longer has; matches the brief's 1000/500/450 example. |
| Integer minor units for money | No float rounding errors in discounts, refunds and fees. |
| Price/name snapshots on booking items | Later price edits never change what an existing booking costs. |
| Ticket types locked in id order within a booking | Prevents deadlocks between multi-item bookings. |
| Max 10 tickets per booking | Limits hoarding by a single request. |
| VARCHAR-backed enums | Adding a status later doesn't need an `ALTER TYPE` migration. |
| Service layer owns transactions; routers stay thin | Business rules live in one place and are reused by API and Celery tasks. |
