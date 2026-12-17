# JobFlow

[![CI](https://github.com/qqrayzqq/JobFlow/actions/workflows/ci.yml/badge.svg)](https://github.com/qqrayzqq/JobFlow/actions/workflows/ci.yml)

JobFlow is a job board built with Java 21 and Spring Boot. Companies publish vacancies and review applications. Candidates search jobs in Elasticsearch, subscribe to skills and apply for open positions. The job service stores applications in PostgreSQL and publishes events to Kafka after commit. A separate service sends confirmation emails through Mailtrap.

**Frontend:** [jobflow-frontend](https://github.com/qqrayzqq/jobflow-frontend)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.1.0 |
| API | Spring Web (REST) |
| Database | PostgreSQL + jOOQ (no JPA/Hibernate) |
| Migrations | Liquibase |
| Caching | Redis (Spring Data Redis) |
| Search | Elasticsearch (full-text + filters) |
| Messaging | Apache Kafka (producer + consumer) |
| Email | Mailtrap (SMTP sandbox) |
| Security | Spring Security + JWT (jjwt 0.12.6, stateless) |
| Docs | Springdoc OpenAPI 2.3.0 (Swagger UI) |
| Observability | Spring Boot Actuator + AOP logging (SLF4J/Logback) |
| Infrastructure | Docker Compose (Postgres, Redis, Kafka, Elasticsearch) |
| Testing | JUnit Jupiter, Mockito, MockMvc, Testcontainers |

The repositories use jOOQ to write SQL against Java classes generated from the PostgreSQL schema. Liquibase tracks schema changes in the application database.

---

## Services

| Service | Port | Responsibility |
|---|---|---|
| `jobflow-job-service` | 8080 | Core domain — auth, jobs, companies, applications, subscriptions, search, caching |
| `notification-service` | 8081 | Kafka consumer — sends email notifications on new applications |

The API can accept applications while the notification service is offline. The consumer can catch up on events retained in the `application-created` topic when it reconnects.

---

## Features

- **Auth** — registration and login return a JWT. Passwords are hashed with BCrypt
- **Role-based access** — Spring Security and `@PreAuthorize` restrict operations by role
- **Job lifecycle** — companies create, update, publish and close job postings
- **Applications** — candidates can apply to published jobs. A unique constraint on `(job_id, candidate_id)` prevents duplicate applications
- **Company management** — one company per owner, with unique company names
- **Skill subscriptions** — candidates subscribe to individual skills drawn from job postings
- **Redis caching** — published jobs and the skills list have a 10-minute TTL. Company records have a one-hour TTL
- **Rate limiting** — a Redis fixed window allows five login attempts per email every 15 minutes and five application attempts per candidate per minute
- **View counter** — Redis buffers job views and a scheduled task adds them to PostgreSQL every minute
- **Full-text search** — Elasticsearch `multi_match` over title/description/skills + dynamic `term`/`range` filters (city, status, salary)
- **Distinct skills endpoint** — returns the distinct skills from non-draft postings for the subscription UI
- **Event-driven email** — the consumer uses a seven-day Redis key per application to suppress duplicate notifications
- **Global error handling** — `ResourceNotFoundException → 404`, `DuplicateResourceException → 409`, validation → `400`, rate limit → `429`, catch-all → `500` (stack trace logged, generic message returned)
- **API documentation** — interactive Swagger UI (Springdoc OpenAPI) with Bearer-JWT auth, served publicly
- **Observability** — public `/actuator/health` (component details shown only when authorized) + an AOP `@Around` aspect logging every service call (entry/exit/duration) to a rotating file

---

## Architecture

```mermaid
graph TD
    Client -->|"HTTP + JWT Bearer"| Filter["JwtFilter<br/>validate token, set SecurityContext"]
    Filter --> Controller["REST Controllers<br/>@PreAuthorize + @Valid"]
    Controller -->|delegates| Service["Service Layer<br/>@Transactional business logic"]
    Service -->|"type-safe SQL"| Repository["Repository Layer<br/>jOOQ / DSLContext"]
    Repository --> PostgreSQL[("PostgreSQL<br/>schema via Liquibase")]
    Service -->|"@Cacheable / @CacheEvict"| Redis[("Redis<br/>cache + rate limit + views")]
    Service -->|"full-text search"| Elasticsearch[("Elasticsearch")]
    Service -->|"ApplicationCreatedEvent after commit"| Kafka[["Kafka topic<br/>application-created"]]
    Kafka --> Consumer["notification-service<br/>@KafkaListener"]
    Consumer -->|"reserve application ID"| Redis
    Consumer -->|"SMTP"| Email["Email via Mailtrap"]
    Client -->|"no auth"| Actuator["/actuator/health"]
```

---

## Job Status Transitions

The client supplies the initial status when creating a job. Updates follow these transitions.

```mermaid
stateDiagram-v2
    DRAFT --> PUBLISHED
    PUBLISHED --> CLOSED
    CLOSED --> [*]
```

## Application Status State Machine

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> REVIEWED
    REVIEWED --> ACCEPTED
    REVIEWED --> REJECTED
    PENDING --> REJECTED
    ACCEPTED --> [*]
    REJECTED --> [*]
```

---

## Request Flow — Applying to a Job

```mermaid
sequenceDiagram
    participant Client
    participant JwtFilter
    participant Controller
    participant Service
    participant Redis
    participant DB
    participant Kafka
    participant Notify as notification-service

    Client->>JwtFilter: POST /api/applications + Bearer token
    JwtFilter->>JwtFilter: validate JWT, set SecurityContext
    JwtFilter->>Controller: forward request
    Controller->>Controller: @PreAuthorize + @Valid
    Controller->>Service: createApplication(dto, candidateId)
    Service->>Redis: Check candidate rate limit
    Service->>DB: Check job status and duplicates, save application
    DB-->>Service: Transaction committed
    Service->>Kafka: Publish ApplicationCreatedEvent after commit
    Controller-->>Client: 201 Created
    Kafka-->>Notify: Consume event
    Notify->>Redis: Try to reserve application ID for seven days
    alt New reservation
        Notify->>Notify: Send confirmation via Mailtrap
    else Already reserved
        Notify->>Notify: Skip duplicate
    end
```

### Failure handling

- **Notifications.** A `201` confirms that the application was saved. If Kafka publication fails after commit, the producer logs the failure. If SMTP fails, the consumer releases the Redis key and logs the exception. The application does not schedule another attempt after either failure.
- **View counts.** The scheduled task reads and clears each Redis counter with `GETDEL` before updating PostgreSQL. A failure between those operations can lose that batch of views.

---

## Getting Started

Install JDK 21 and Docker with Compose. Running the notification service on the host also requires Maven. Make sure ports `5432`, `6379`, `9092`, `9200`, `8080` and `8081` are free. After cloning, run the commands from the repository root.

### 1. Configure the services

```bash
git clone https://github.com/qqrayzqq/JobFlow.git
cd JobFlow
cp .env.example .env
printf '\nspringdoc.override-with-generic-response=false\n' >> .env
```

Keep the `springdoc` line above in `.env` for both launch modes. With Springdoc 2.3.0 it disables automatic response generation from `@ControllerAdvice`, which otherwise causes `/v3/api-docs` to return HTTP 500 even when the Swagger UI page loads.

Fill in the other values in `.env` and keep the file out of Git.

| Variable | Local value |
|---|---|
| `DB_PASSWORD` | `jobflow` for the supplied Compose database |
| `JWT_SECRET` | A Base64-encoded signing key. Generate one with `openssl rand -base64 32` |
| `MAIL_USERNAME`, `MAIL_PASSWORD` | SMTP credentials for a Mailtrap sandbox, used only by the notification service |

### 2. Build the job service on a fresh checkout

The generated Java classes live in `jobflow-job-service/target/generated-sources/jooq/`. Git ignores `target/`, so a fresh clone has no generated classes. Maven regenerates them from a live PostgreSQL schema during the build. Liquibase creates tables **when the application starts**. For the first build, create a separate `jobflow_codegen` database in the local PostgreSQL container. This keeps the application database (`jobflow`) ready for Liquibase to apply and record its own migrations.

```bash
docker compose up -d --wait postgres
docker compose exec -T postgres createdb -U jobflow jobflow_codegen
cat jobflow-job-service/src/main/resources/db/changelog/[0-9]*.sql | \
  docker compose exec -T postgres psql -U jobflow -d jobflow_codegen -X -v ON_ERROR_STOP=1 -1 -f -

(
  cd jobflow-job-service &&
  ./mvnw clean package -DskipTests \
    -Djooq.codegen.propertyOverride=true \
    -Djooq.codegen.jdbc.url=jdbc:postgresql://localhost:5432/jobflow_codegen
)
```

Create and populate `jobflow_codegen` once per fresh PostgreSQL volume. If only the Maven build fails, retry the parenthesized build command. Keep the raw SQL out of `jobflow` so Liquibase can track all nine changesets on first startup.

**Existing installation:** If Liquibase has already migrated `jobflow`, start PostgreSQL and use `(cd jobflow-job-service && ./mvnw clean package -DskipTests)` instead of step 2. This also regenerates the sources after `clean`.

### 3. Start the services

Choose one of the following options. Running both at once would put the services on the same ports.

**Option A — Docker Compose** (`prod` profile)

```bash
docker compose up -d --build
```

The job-service image copies the JAR built in step 2. The notification-service image builds its own JAR. For later builds, with PostgreSQL running and the schema up to date, run `(cd jobflow-job-service && ./mvnw clean package -DskipTests)` before rebuilding the images.

**Option B — Run on the host** (`dev` profile)

```bash
docker compose up -d --wait postgres redis kafka elasticsearch
(cd jobflow-job-service && java -jar target/job-service-*.jar)
```

For email notifications, start the consumer in a second terminal from the repository root.

```bash
(cd notification-service && mvn spring-boot:run)
```

After the first successful startup, you can also run the API with `(cd jobflow-job-service && ./mvnw spring-boot:run)`.

### 4. Check the API

Wait for Spring Boot to finish starting. With Docker, follow the logs using `docker compose logs -f job-service` until you see `Started JobflowJobServiceApplication`, then press Ctrl+C to exit the log viewer.

```bash
curl -fsS http://localhost:8080/actuator/health
curl -fsS http://localhost:8080/api/jobs/skills
curl -fsS -o /dev/null -w 'OpenAPI HTTP %{http_code}\n' http://localhost:8080/v3/api-docs
```

The health response should report `UP`. On a fresh database the skills endpoint returns `[]`. The OpenAPI check should print `OpenAPI HTTP 200`. Explore the endpoints in [Swagger UI](http://localhost:8080/swagger-ui/index.html).

---

## REST API Overview

| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | public | Register, returns JWT |
| `POST` | `/api/auth/login` | public | Login, returns JWT |
| `POST` | `/api/jobs` | `COMPANY` | Create a job posting |
| `PUT` | `/api/jobs/{id}` | `COMPANY` | Update a job |
| `DELETE` | `/api/jobs/{id}` | `COMPANY`/`ADMIN` | Delete a job |
| `GET` | `/api/jobs/{id}` | public | Get a job (drafts are owner-only) |
| `GET` | `/api/jobs/search?q=&city=&status=&minSalary=&maxSalary=` | public | Full-text search (Elasticsearch) |
| `GET` | `/api/jobs/skills` | public | All distinct skills |
| `POST` | `/api/jobs/reindex` | `ADMIN` | Backfill Postgres → Elasticsearch |
| `POST` | `/api/applications` | `CANDIDATE` | Apply to a published job |
| `PATCH` | `/api/applications/{id}/status` | `COMPANY` | Update application status |
| `POST` | `/api/companies` | `COMPANY` | Create a company |
| `POST` | `/api/subscriptions` | `CANDIDATE` | Subscribe to a skill |

### Example — register

```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com","password":"secret123","role":"CANDIDATE"}'
# → { "token": "eyJhbGciOiJ..." }
```

### Example — search jobs

```bash
curl "http://localhost:8080/api/jobs/search?q=java&city=Praha&minSalary=1000"
```

---

## Security Model

Use `Authorization: Bearer <token>` for protected requests. Registration, login, Swagger UI, the OpenAPI specification, `/actuator/health` and `/actuator/info` are public. GET requests under `/api/jobs/**` and `/api/companies/**` allow anonymous access. The service checks ownership before returning a draft job by ID.

| Role | Access |
|---|---|
| `CANDIDATE` | Apply to jobs, manage own applications, subscribe to skills |
| `COMPANY` | Manage own companies and job postings, review applications |
| `ADMIN` | List users, companies and applications, delete jobs and trigger reindexing |

JWT is **stateless** — the token carries the identity and roles, signed with a secret; the server stores no session. `@PreAuthorize` enforces roles at the method level via Spring AOP.

---

## Testing

After the first startup, keep the Compose PostgreSQL service running for jOOQ code generation. The integration tests use separate Testcontainers instances of PostgreSQL, Redis, Kafka and Elasticsearch.

```bash
(cd jobflow-job-service && ./mvnw test)
(cd notification-service && mvn test)
```

| Scope | Coverage |
|---|---|
| Job service unit tests | Authentication, companies, jobs, applications, subscriptions, rate limits and view counters |
| Web tests (MockMvc) | Authentication and job endpoints, request validation and HTTP responses |
| Integration tests | Authentication, role checks and Elasticsearch search |
| Notification service unit tests | Redis reservation of new and duplicate application IDs |

[GitHub Actions](.github/workflows/ci.yml) applies the SQL files to a disposable PostgreSQL database for jOOQ and runs the job-service tests. Run the notification-service tests separately.

---

## Database Schema

Managed by Liquibase migrations.

```mermaid
erDiagram
    users ||--o| companies : owns
    users ||--o{ applications : submits
    users ||--o{ subscriptions : has
    companies ||--o{ jobs : posts
    jobs ||--o{ applications : receives

    users {
        bigint id PK
        string name
        string email UK
        string password
        string role "CANDIDATE / COMPANY / ADMIN"
        timestamp created_at
    }
    companies {
        bigint id PK
        string name UK
        string city
        string description
        bigint user_id FK, UK
    }
    jobs {
        bigint id PK
        string title
        string description
        string city
        int salary_min
        int salary_max
        string skills "comma-separated"
        string status "DRAFT / PUBLISHED / CLOSED"
        bigint company_id FK
        bigint views
        timestamp created_at
    }
    applications {
        bigint id PK
        bigint job_id FK
        bigint candidate_id FK
        string status "PENDING / REVIEWED / ACCEPTED / REJECTED"
        timestamp created_at
    }
    subscriptions {
        bigint id PK
        bigint user_id FK
        string skill "one skill per row"
    }
```

- **Users** — roles `CANDIDATE` / `COMPANY` / `ADMIN`
- **Jobs** — statuses `DRAFT` / `PUBLISHED` / `CLOSED`; skills stored as comma-separated text
- **Applications** — statuses `PENDING` / `REVIEWED` / `ACCEPTED` / `REJECTED`
- **Subscriptions** — one row per skill (not comma-separated)

---

## Roadmap

- [ ] Access + refresh token rotation with revocation
- [ ] Kafka type mapping (aliases) for future status events

---

## What I Learned Building This

- Writing type-safe SQL with jOOQ (code generation from the live schema, no ORM magic)
- Designing a stateless JWT security chain from scratch (filter → SecurityContext → method security)
- Publishing Kafka events after a database commit and using Redis to suppress duplicate emails
- Keeping Elasticsearch in sync with Postgres as a derived search index, and understanding the dual-write problem
- Using Redis for three distinct jobs: caching, rate limiting (fixed-window), and a write-buffered view counter
- Centralized error handling and cross-cutting logging via AOP (`@Around` proxy)
- Testing at multiple layers — unit (Mockito), web-slice (`@WebMvcTest` + MockMvc), and integration (`@SpringBootTest` + Testcontainers on real infrastructure) — and knowing what is worth testing vs. what is framework noise
- Automating the job-service build and tests on a clean GitHub Actions runner
