# VenueSync

VenueSync is a venue booking system for university spaces. Users can check venue availability, submit booking requests, and manage their reservations, while administrators review and approve bookings.

The application is built using **Python, Flask, and MySQL**, with a focus on backend development, database design, and booking management.

## Screenshots

| Login | Dashboard |
|-------|-----------|
| ![login](screenshots/login.png) | ![homepage](screenshots/homepage.png) |

## Features

- User registration and authentication
- Venue availability checking
- Venue booking and cancellation
- Admin approval workflow
- Role-based access control for users and administrators
- RESTful API endpoints for booking operations
- MySQL database with relational constraints

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Python, Flask |
| Database | MySQL |
| API | REST |

---

## Availability Checking

Venue availability is checked using an SQL query that excludes venues with existing bookings for the requested date and time.

```sql
SELECT v.id, v.name
FROM venues v
WHERE v.id NOT IN (
    SELECT b.venue_id
    FROM bookings b
    WHERE b.date = %s
      AND b.time = %s
      AND b.status != 'cancelled'
)
```

This ensures that venues with non-cancelled bookings for the selected date and time are excluded from the available results.

---

## API

| Method | Endpoint | Notes |
|--------|----------|-------|
| POST | `/api/auth/register` | Register user |
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/logout` | Logout |
| GET | `/api/venues/available` | `?date=&time=` |
| POST | `/api/bookings` | Create booking |
| GET | `/api/bookings` | Current user's bookings |
| DELETE | `/api/bookings/:id` | Cancel pending bookings |
| GET | `/api/bookings/pending` | Admin only |
| PATCH | `/api/bookings/:id/approve` | Admin only |

Authentication and authorization are handled using the `@login_required` and `@admin_required` decorators. Requests to administrator-only endpoints by non-admin users receive a **403 Forbidden** response before the route logic executes.

---

## Project Structure

```text
VenueSync/
├── public/
│   └── index.html
├── screenshots/
├── app.py
├── create_admin.py
├── database.sql
└── requirements.txt
```

---

## Author

- **GitHub:** https://github.com/MujthabaT
- **LinkedIn:** https://www.linkedin.com/in/mujthabat
