# Hotel Booking API

A REST API for a hotel booking system, built with Spring Boot. Users can register, log in, browse rooms and book them. Admins manage the rooms. Authentication uses JWT, and the data is stored in MySQL.

## Tech Stack

- Java 21
- Spring Boot, Spring Web, Spring Data JPA (Hibernate)
- Spring Security with JWT (jjwt)
- MySQL
- Maven

## Features

- User registration and login with BCrypt-hashed passwords
- JWT authentication through a custom request filter
- Role-based access control (USER and ADMIN)
- Room management (admin only for adding rooms)
- Room bookings linked to a user and a room
- Double-booking prevention for overlapping dates
- Date validation (check-out after check-in, no past dates)
- Users can view and cancel only their own bookings
- Clean JSON error messages through a global exception handler
- Email uniqueness, and passwords are never returned in responses

## API Endpoints

| Method | Endpoint | Access | Description |
|---|---|---|---|
| POST | `/api/users/register` | Public | Register a new user (always created as USER) |
| POST | `/api/users/login` | Public | Log in and receive a JWT |
| GET | `/api/users/me` | Logged in | Show the current user |
| POST | `/api/rooms/add` | ADMIN | Add a room |
| GET | `/api/rooms/all` | Logged in | List all rooms |
| GET | `/api/rooms/available` | Logged in | List available rooms |
| POST | `/api/bookings/create` | Logged in | Create a booking |
| GET | `/api/bookings/all` | Logged in | List all bookings |
| GET | `/api/bookings/my` | Logged in | List the current user's bookings |
| PUT | `/api/bookings/cancel/{id}` | Logged in | Cancel your own booking |

Protected endpoints need this header:

```
Authorization: Bearer <your-token>
```

## Example Requests

**Register**
```json
POST /api/users/register
{
  "name": "Test User",
  "email": "test@gmail.com",
  "password": "123456"
}
```

**Login**
```json
POST /api/users/login
{
  "email": "test@gmail.com",
  "password": "123456"
}
```

**Create booking**
```json
POST /api/bookings/create
{
  "user": { "id": 1 },
  "room": { "id": 1 },
  "checkInDate": "2026-12-10",
  "checkOutDate": "2026-12-15"
}
```

## Run Locally

1. Install Java 21 and MySQL.
2. Create the database:
   ```sql
   CREATE DATABASE hotel_booking;
   ```
3. Update the database username and password in `src/main/resources/application.properties`, or set the environment variables below.
4. Start the app:
   ```
   ./mvnw spring-boot:run
   ```
5. The API runs at `http://localhost:8080`.

## Environment Variables

| Variable | Purpose |
|---|---|
| `DB_URL` | JDBC URL of the MySQL database |
| `DB_USERNAME` | Database username |
| `DB_PASSWORD` | Database password |
| `JWT_SECRET` | Secret used to sign tokens (32+ characters) |

## Creating an Admin

New users are always created as `USER`. To make an admin, register normally and then run:

```sql
UPDATE users SET role = 'ADMIN' WHERE id = <user-id>;
```

Log in again afterwards, because the role is stored inside the token.

## Deployment

Deployed on Railway with a managed MySQL database.

Live URL: _add your Railway link here after deploying_

## Author

Aurthita Acharya
