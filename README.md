# RailConnect — Railway Reservation Backend API

A clean, production-style railway ticket booking backend built with **FastAPI**, **SQLModel**, and **SQLite**. It supports JWT authentication with server-side logout revocation, role-based admin controls, live train search and seat availability checks, PNR-based ticket booking, and cancellation with automatic seat restoration.

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![SQLModel](https://img.shields.io/badge/SQLModel-SQLite-orange)](https://sqlmodel.tiangolo.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-lightgrey.svg)](LICENSE)

---

## Overview

RailConnect separates railway operations into two clear workflows:

- **Administrators** manage stations, add or update trains, toggle train availability, configure date-specific seat quotas and fares, and inspect all system bookings.
- **Passengers** register and log in with JWT tokens, search trains by route and travel date, check live seat availability, book tickets to receive a unique **10-character PNR (`RCXXXXXXXX`)**, and cancel tickets with immediate inventory restoration.

---

## Key Features

### Authentication & User Security
- **Password Hashing:** Salted `bcrypt` hashing via `bcrypt` directly (no plaintext passwords stored or returned).
- **JWT Authentication:** HS256-signed Bearer tokens powered by `python-jose`.
- **Token Revocation on Logout:** Active tokens are stored in a `TokenBlacklist` table on `/logout`, rejecting further requests with `401 Unauthorized`.
- **Single-Use Password Reset:** Generates cryptographically random, 15-minute expiring reset tokens (`secrets.token_urlsafe`) that are invalidated immediately after use.
- **Data Isolation:** Passengers can only access their own profile (`/users/me`), booking history (`/bookings/my-bookings`), and PNR records.

### Admin Controls (RBAC)
- Protected by `get_current_admin` dependency (`403 Forbidden` for non-admin accounts).
- Create and list railway stations (`code`, `name`, `city`, `state`).
- Add, update, activate, and deactivate trains.
- Create or override date-wise `TrainSchedule` entries (`total_seats`, `available_seats`, `fare`).
- View all bookings across all users ordered by booking timestamp.

### Train Search & Live Availability
- Search active trains by `source`, `destination`, and `journey_date`.
- Rejects identical source/destination stations and past travel dates with `400 Bad Request`.
- Computes remaining seats from `TrainSchedule` or confirmed `Booking` totals dynamically.

### Ticket Booking & Cancellation
- Generates collision-checked 10-character PNRs (`RC` + 8 digits) and assigns seat labels (`S1-<n>`).
- Validates seat count (`1–6` per booking) and blocks overbooking when requested seats exceed availability.
- Marks confirmed tickets as `PAID` and updates cancelled tickets to `CANCELLED` / `REFUNDED`.
- Prevents duplicate cancellations (`400 Bad Request`) and restores booked seats back to the schedule inventory.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.11+ |
| Web Framework | FastAPI |
| ASGI Server | Uvicorn |
| ORM & Database | SQLModel (SQLAlchemy) + SQLite |
| Auth & Security | `python-jose[cryptography]`, `bcrypt` |
| Config & Validation | Pydantic v2, `pydantic-settings` |
| Testing | Pytest, HTTPX (`TestClient`) |

---

## Project Structure

```text
-Railconnect/
├── app/
│   ├── routers/
│   │   ├── admin.py        # Admin station, train, schedule & booking endpoints
│   │   ├── auth.py         # Register, login, logout, forgot/reset password
│   │   ├── bookings.py     # Ticket booking, PNR lookup & cancellation
│   │   ├── trains.py       # Train listing, search & seat availability
│   │   └── users.py        # Authenticated user profile endpoints
│   ├── auth.py             # Password hashing, JWT helpers & auth dependencies
│   ├── config.py           # Environment configuration via pydantic-settings
│   ├── database.py         # SQLite engine & session management
│   ├── main.py             # FastAPI app, CORS middleware & router mounting
│   ├── models.py           # SQLModel database tables & enums
│   ├── schemas.py          # Pydantic request/response schemas
│   └── seed.py             # Sample stations, trains, schedules & demo accounts
├── tests/
│   ├── conftest.py         # In-memory SQLite fixtures & TestClient override
│   ├── test_admin.py       # RBAC & admin management tests
│   ├── test_auth.py        # Auth, logout revocation & password reset tests
│   ├── test_bookings.py    # Booking, privacy, overbooking & cancellation tests
│   └── test_trains.py      # Search validation & availability tests
├── .env.example
├── .gitignore
├── LICENSE
├── pytest.ini
├── README.md
└── requirements.txt
```

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/kavichauhan2007-sketch/-Railconnect.git
cd -Railconnect
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv

# Windows (PowerShell / CMD)
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

```bash
# macOS / Linux
cp .env.example .env

# Windows PowerShell
Copy-Item .env.example .env
```

> Make sure to set a strong `SECRET_KEY` in `.env` before deploying outside local development.

### 5. Seed Demo Data (Optional)

Populate sample Indian Railways stations (`NDLS`, `CNB`, `LKO`, `HWH`, `BCT`, `BSB`), 5 trains, 7-day schedules, and demo accounts:

```bash
python -m app.seed
```

**Seeded Demo Accounts:**
- **Admin:** `admin@railconnect.com` / `Admin@12345`
- **Passenger:** `passenger@railconnect.com` / `Passenger@12345`

### 6. Start the Server

```bash
uvicorn app.main:app --reload
```

Server runs at `http://127.0.0.1:8000` (auto-seeds on startup if database is empty):
- **Swagger UI:** [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)
- **ReDoc:** [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc)

---

## Quick Usage Example

```bash
# 1. Login and grab JWT token
curl -X POST http://127.0.0.1:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "passenger@railconnect.com", "password": "Passenger@12345"}'

# 2. Search trains (replace date with today or a future date)
curl "http://127.0.0.1:8000/api/v1/trains/search?source=NDLS&destination=CNB&journey_date=2026-12-01"

# 3. Book a ticket
curl -X POST http://127.0.0.1:8000/api/v1/bookings \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "train_id": 1,
    "journey_date": "2026-12-01",
    "passenger_name": "Rohan Sharma",
    "passenger_age": 26,
    "passenger_gender": "Male",
    "berth_preference": "LOWER",
    "seats_booked": 2
  }'

# 4. Cancel booking by PNR
curl -X POST http://127.0.0.1:8000/api/v1/bookings/<PNR>/cancel \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

---

## API Endpoints Reference

| Category | Method | Endpoint | Description | Auth |
|---|---|---|---|---|
| **System** | `GET` | `/` | API metadata & docs link | Public |
| **System** | `GET` | `/health` | Service health check | Public |
| **Auth** | `POST` | `/api/v1/auth/register` | Register a new account | Public |
| **Auth** | `POST` | `/api/v1/auth/login` | Authenticate & receive JWT | Public |
| **Auth** | `POST` | `/api/v1/auth/logout` | Blacklist active JWT token | Bearer |
| **Auth** | `POST` | `/api/v1/auth/forgot-password` | Generate reset token (15m TTL) | Public |
| **Auth** | `POST` | `/api/v1/auth/reset-password` | Reset password with token | Public |
| **Users** | `GET` | `/api/v1/users/me` | Get current user profile | User |
| **Users** | `PUT` | `/api/v1/users/me` | Update name or password | User |
| **Trains** | `GET` | `/api/v1/trains` | List active/all trains | Public |
| **Trains** | `GET` | `/api/v1/trains/search` | Search by source, destination & date | Public |
| **Trains** | `GET` | `/api/v1/trains/{train_id}` | Get train details by ID | Public |
| **Trains** | `GET` | `/api/v1/trains/{train_id}/availability` | Check seat count & fare for a date | Public |
| **Bookings** | `POST` | `/api/v1/bookings` | Book seats & generate PNR | User |
| **Bookings** | `GET` | `/api/v1/bookings/my-bookings` | List logged-in user's bookings | User |
| **Bookings** | `GET` | `/api/v1/bookings/{pnr}` | Fetch booking by PNR | Owner / Admin |
| **Bookings** | `POST` | `/api/v1/bookings/{pnr}/cancel` | Cancel booking & restore seats | Owner / Admin |
| **Admin** | `POST` | `/api/v1/admin/stations` | Add a new station | Admin |
| **Admin** | `GET` | `/api/v1/admin/stations` | List all stations | Admin |
| **Admin** | `POST` | `/api/v1/admin/trains` | Create a new train | Admin |
| **Admin** | `PUT` | `/api/v1/admin/trains/{train_id}` | Update train details | Admin |
| **Admin** | `PATCH` | `/api/v1/admin/trains/{train_id}/deactivate` | Deactivate a train | Admin |
| **Admin** | `PATCH` | `/api/v1/admin/trains/{train_id}/activate` | Reactivate a train | Admin |
| **Admin** | `POST` | `/api/v1/admin/schedules` | Set/update date schedule & seats | Admin |
| **Admin** | `GET` | `/api/v1/admin/bookings` | List all system bookings | Admin |

---

## Running Tests

The test suite uses an isolated in-memory SQLite database (`tests/conftest.py`) and covers 25 test cases across authentication, admin RBAC, train search, booking concurrency/overbooking guards, and cancellations:

```bash
pytest -v
```

---

## Developer

**Tushar Chauhan**  
Email: `kavichauhan2007@gmail.com`  
GitHub: [@kavichauhan2007-sketch](https://github.com/kavichauhan2007-sketch)

---

## License

This project is licensed under the [MIT License](LICENSE).
