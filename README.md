# Cinema Booking — Go microservices

A cinema booking backend built as a set of Go microservices that talk to each other over **gRPC**,
with an HTTP **API gateway**, **PostgreSQL** per service, **Redis** cache and **RabbitMQ** events.

```mermaid
flowchart LR
    client([Client]) -- REST / JSON --> gw[API Gateway<br/>Gin, JWT, RBAC]
    gw -- gRPC --> us[User Service]
    gw -- gRPC --> ms[Movie Service]
    gw -- gRPC --> bs[Booking Service]
    gw -- booking created --> mq[(RabbitMQ)]
    mq -- confirm booking --> bs
    bs -- gRPC: user exists? --> us
    bs -- gRPC: movie exists? --> ms
    us --- udb[(Postgres users)]
    us --- redis[(Redis cache)]
    ms --- mdb[(Postgres movies)]
    bs --- bdb[(Postgres bookings)]
```

## Services

| Service | Repository | What it does |
| --- | --- | --- |
| API Gateway | [api-gateway](https://github.com/s-usmonalizoda25/api-gateway) | REST API, JWT auth, role-based access, Swagger, publishes booking events |
| User Service | [userServiceCinemaProject](https://github.com/s-usmonalizoda25/userServiceCinemaProject) | Registration, login, access/refresh tokens, bcrypt, Redis cache |
| Movie Service | [movieServiceCinemaProject](https://github.com/s-usmonalizoda25/movieServiceCinemaProject) | Movie catalogue CRUD with validation |
| Booking Service | [bookingServiceCinemaProject](https://github.com/s-usmonalizoda25/bookingServiceCinemaProject) | Bookings, checks user and movie over gRPC, consumes RabbitMQ events |
| Proto | [protoCinemaService](https://github.com/s-usmonalizoda25/protoCinemaService) | Shared `.proto` contracts and generated Go code |

Each service is a git submodule of this repository and has its own database (database-per-service).

## Tech stack

Go · gRPC / Protocol Buffers · Gin · PostgreSQL (pgx, golang-migrate) · Redis · RabbitMQ · JWT ·
bcrypt · zap · Docker Compose · Swagger · GitHub Actions

## Run locally

Requirements: Docker with Docker Compose.

```bash
git clone --recursive https://github.com/s-usmonalizoda25/CinemaProject.git
cd CinemaProject
cp .env.example .env      # then change the values
docker compose up --build
```

Already cloned without `--recursive`? Run `git submodule update --init`.

- API: http://localhost:8080/api
- Swagger UI: http://localhost:8080/swagger/index.html
- RabbitMQ UI: http://localhost:15672 (guest / guest, local only)

Migrations are applied automatically when each service starts.

## API

| Method | Path | Access |
| --- | --- | --- |
| POST | `/api/user/register` | public |
| POST | `/api/user/login` | public |
| POST | `/api/user/refresh` | public (refresh token in body) |
| GET | `/api/movies`, `/api/movies/:id` | public |
| GET / PUT | `/api/user/me` | user |
| POST | `/api/booking/create` | user |
| GET | `/api/booking/me` | user |
| DELETE | `/api/booking/:booking_id` | owner or admin |
| GET | `/api/user/:user_id` | admin |
| POST / PUT / DELETE | `/api/movies`, `/api/movies/:id` | admin |
| GET | `/api/booking/:booking_id`, `/api/booking/user/:user_id` | admin |

Protected endpoints need the header `Authorization: Bearer <access_token>`.

## How it works

- **Auth.** Login returns a 15-minute access token and a 7-day refresh token. The gateway accepts only
  access tokens on protected routes; `/api/user/refresh` issues a new access token with the role read
  from the database. User Service checks the token again, so a user can read or change only their own
  profile (admins — any).
- **Roles.** New users get the `USER` role. To make an admin for local testing:
  `UPDATE users SET role = 2 WHERE email = '...';` in the `db-user` database.
- **Booking flow.** A booking is created as `PENDING`; the gateway publishes an event to RabbitMQ and
  Booking Service confirms it. A late event never confirms a booking that was already cancelled.
- **Errors.** Services return proper gRPC codes (`NotFound`, `InvalidArgument`, `PermissionDenied`…),
  and the gateway maps them to HTTP statuses.

## Tests

Every service has unit tests and a GitHub Actions workflow (`gofmt`, `go build`, `go vet`, `go test -race`).
Run them inside a service directory with `go test ./...`.

## Roadmap

- Showtimes and seats, with a unique constraint so a seat can't be booked twice
- Dead-letter queue for booking events that fail processing
- Integration tests with testcontainers
