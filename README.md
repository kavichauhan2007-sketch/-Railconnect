# RailConnect

A RESTful railway ticket reservation backend built with FastAPI, SQLModel, and SQLite.

## Features

- **Authentication & Accounts**: User registration, JWT-based login, server-side token revocation on logout, and single-use expiring password reset tokens.
- **Role-Based Access**: Separate permissions for passengers and admins (`passenger` vs `admin`).
- **Train & Station Management**: Admin endpoints to add stations, create/update/toggle trains, and manage date-wise seat quotas and fares.
- **Search & Availability**: Search active trains by source, destination, and journey date with live seat availability checks.
- **Booking & Cancellation**: Transactional seat booking with unique 10-character PNR generation (`RC...`), seat allocation, overbooking checks, and ticket cancellation with automatic seat restoration.

## Tech Stack

- Python 3.11+
- FastAPI & Uvicorn
- SQLModel (SQLAlchemy) + SQLite
- `python-jose` (HS256 JWT) & `bcrypt`
- Pydantic v2 & `pydantic-settings`
- Pytest & HTTPX

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/kavichauhan2007-sketch/-Railconnect.git
cd -Railconnect
```

### 2. Create a virtual environment and install dependencies

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure environment variables

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Update `SECRET_KEY` in `.env` before running in any non-local environment.

### 4. Seed sample data (optional)

Populates sample stations, trains, schedules for the next 7 days, and default test users:

```bash
python -m app.seed
```

Default seeded accounts:
- Admin: `admin@railconnect.com` / `Admin@12345`
- Passenger: `passenger@railconnect.com` / `Passenger@12345`

### 5. Run the server

```bash
uvicorn app.main:app --reload
```

API docs are available at:
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

## Running Tests

```bash
pytest -v
```

## API Overview

| Group | Method | Endpoint | Description | Auth |
|---|---|---|---|---|
| Health | `GET` | `/health` | Health check | Public |
| Auth | `POST` | `/api/v1/auth/register` | Register a new user | Public |
| Auth | `POST` | `/api/v1/auth/login` | Log in and get JWT token | Public |
| Auth | `POST` | `/api/v1/auth/logout` | Revoke current JWT token | Bearer |
| Auth | `POST` | `/api/v1/auth/forgot-password` | Generate password reset token | Public |
| Auth | `POST` | `/api/v1/auth/reset-password` | Reset password with token | Public |
| Users | `GET` | `/api/v1/users/me` | Get current user profile | User |
| Users | `PUT` | `/api/v1/users/me` | Update profile or password | User |
| Trains | `GET` | `/api/v1/trains` | List trains | Public |
| Trains | `GET` | `/api/v1/trains/search` | Search trains by route and date | Public |
| Trains | `GET` | `/api/v1/trains/{train_id}` | Get train details | Public |
| Trains | `GET` | `/api/v1/trains/{train_id}/availability` | Check seats and fare for a date | Public |
| Bookings | `POST` | `/api/v1/bookings` | Book tickets and get PNR | User |
| Bookings | `GET` | `/api/v1/bookings/my-bookings` | List current user's bookings | User |
| Bookings | `GET` | `/api/v1/bookings/{pnr}` | Get booking details by PNR | Owner / Admin |
| Bookings | `POST` | `/api/v1/bookings/{pnr}/cancel` | Cancel booking and restore seats | Owner / Admin |
| Admin | `POST` | `/api/v1/admin/stations` | Create a station | Admin |
| Admin | `GET` | `/api/v1/admin/stations` | List all stations | Admin |
| Admin | `POST` | `/api/v1/admin/trains` | Add a new train | Admin |
| Admin | `PUT` | `/api/v1/admin/trains/{train_id}` | Update train details | Admin |
| Admin | `PATCH` | `/api/v1/admin/trains/{train_id}/deactivate` | Deactivate a train | Admin |
| Admin | `PATCH` | `/api/v1/admin/trains/{train_id}/activate` | Activate a train | Admin |
| Admin | `POST` | `/api/v1/admin/schedules` | Create or update date schedule | Admin |
| Admin | `GET` | `/api/v1/admin/bookings` | View all bookings | Admin |

## Author

Tushar Chauhan (`kavichauhan2007@gmail.com`)

## License

This project is licensed under the [MIT License](LICENSE).
