# Flight Booking Backend

Personal portfolio project. Java 21, Gradle Wrapper 8.10, Spring Boot 3.5.16,
package `com.flightbooking.backend`, artifact `flight-booking-backend`.
Only application/bootstrap configuration and a PostgreSQL context smoke test exist.
There are no entities, repositories, services, controllers, migrations, or booking rules yet.

## Included dependencies

- Spring Web, Spring Data JPA, Validation.
- PostgreSQL JDBC driver and development-only Spring Boot DevTools.
- Spring Boot Test, Spring Boot Testcontainers, Testcontainers JUnit Jupiter/PostgreSQL.
- springdoc OpenAPI WebMVC UI 2.10.1.
- Spring Boot BOM manages dependency versions except the explicit springdoc version.

## Local setup

1. In IntelliJ open this folder and import its Gradle project.
2. Set Project SDK and Gradle JVM to Java 21. On this Mac it was found at
   `/Users/mohamedadel/Library/Java/JavaVirtualMachines/jbr-21.0.11/Contents/Home`.
3. Use the Gradle Wrapper. No global Gradle installation is required afterwards.
4. Create a local PostgreSQL database `flight_booking` and a local user with access.
5. Set `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` as environment variables in the run configuration.
   `.env.example` documents the names; Spring Boot does not automatically load `.env`.
6. Run `FlightBookingBackendApplication` or `./gradlew bootRun`.
7. Open http://localhost:8080/swagger-ui/index.html or http://localhost:8080/v3/api-docs.
   Business endpoints appear only after you implement controllers.

The application needs PostgreSQL to start. Schema creation is deliberately disabled
(`ddl-auto=none`); add versioned migrations before implementing persistence.
No database, database user, or Docker container is created by this scaffold.

On this Mac, terminal commands can use Java 21 explicitly:

```sh
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
export PATH="$JAVA_HOME/bin:$PATH"
./gradlew clean build
./gradlew bootRun
```

## Tests

`./gradlew test` runs a context smoke test against a temporary PostgreSQL 17 container.
Docker must be running and able to download the image. The test is explicitly **skipped**
when Docker is unavailable: a successful build with a skipped test is not a verified database integration.
Testcontainers supplies the database connection; no development DB password is needed for that test.
No business behavior is tested yet. Add focused unit and PostgreSQL integration tests as you implement each feature.

## Sequential implementation checklist

Work through these stages in order. Commit each working slice locally. At each review
checkpoint, share your changes, test results, and questions before moving on.
The project is a portfolio simulation: start with direct, one-way flights, one currency,
mock payments, and no real airline or payment-provider integrations.

### 1. Agree on scope and rules

- [ ] Write the MVP use cases: flight search, flight details, booking, viewing bookings, cancellation.
- [ ] Choose whether users must sign in before booking (recommended for this portfolio).
- [ ] Define traveler vs admin permissions and which data each may see/change.
- [ ] Define booking states and allowed transitions, including pending-payment expiry.
- [ ] Define seat availability, cancellation deadline, refund behavior, and duplicate-request behavior.
- [ ] Define departure/arrival time zones and the meaning of a search date (origin's local date).
- [ ] Document money/currency rules; plan BigDecimal or integer minor units, never floating-point prices.
- [ ] Define what is excluded: connections, dynamic fares, real payments, ticket issuing, seat maps.

**Checkpoint A:** Review the scope, example booking journey, state transitions, and edge cases.

### 2. Understand and run the scaffold

- [ ] Read build.gradle and explain each dependency and its role.
- [ ] Import with Java 21 and Gradle Wrapper; run a clean build.
- [ ] Start Docker and confirm the PostgreSQL smoke test actually passes rather than skips.
- [ ] Set up local PostgreSQL and environment variables; start the application and open Swagger UI.
- [ ] Initialize a Git repository in this project folder when ready; review .gitignore and make an initial commit.

**Checkpoint B:** Review project configuration, startup logs, and actual test results.

### 3. Design database and API contracts

- [ ] Draw an ERD for User, Airport, Flight, Booking, Passenger and booking-passenger relationships.
- [ ] Distinguish a flight occurrence on a date from a recurring route or flight number.
- [ ] Decide how flight inventory, booking quantity, stored booking price, and references are represented.
- [ ] Define IDs, foreign keys, unique constraints, non-negative checks, and lookup indexes.
- [ ] Design request/response DTOs and REST routes before writing persistence code.
- [ ] Specify search filters, pagination/sorting, success responses and error response format.
- [ ] Document ownership checks, transaction boundaries and concurrency strategy.

**Checkpoint C:** Review ERD, API examples, invariants, and capacity strategy before writing entities.

### 4. Implement persistence foundations

- [ ] Add Flyway plus its PostgreSQL module, using Boot-managed compatible versions.
- [ ] Write the initial SQL migration; run it on an empty PostgreSQL database.
- [ ] Set Hibernate ddl-auto=validate once migrations define the schema.
- [ ] Build entities incrementally with deliberate relationship ownership and fetch choices.
- [ ] Use UTC instants/offset-aware timestamps, and retain airport IANA zones for display/search boundaries.
- [ ] Implement repositories for one feature at a time and verify constraints on PostgreSQL.
- [ ] Add repeatable local-only sample data without coupling production startup to demo data.
- [ ] Test migrations on a fresh database; test persistence mappings using Testcontainers.

**Checkpoint D:** Review migrations, entities, constraints and repository integration tests.

### 5. Build a complete read-only flight slice

- [ ] Organize packages by feature (for example airport, flight, booking, user, shared).
- [ ] Implement airport listing and flight search repositories, services, DTO mapping and controllers.
- [ ] Implement flight details and clear not-found behavior.
- [ ] Validate filters and pagination; cap page size and restrict supported sort fields.
- [ ] Return DTOs without exposing JPA entities directly.
- [ ] Add centralized exception handling with consistent error responses.
- [ ] Test date boundaries, invalid filters, no results, not-found, and pagination.
- [ ] Inspect SQL for N+1 queries and verify useful indexes rather than guessing.

**Checkpoint E:** Review the first controller-to-database feature and Swagger examples.

### 6. Add authentication and authorization

- [ ] Add Spring Security and choose one documented authentication approach.
- [ ] Implement registration/login with password hashing and unique account identifiers.
- [ ] Define session/token lifetime, logout/revocation behavior, and safe client storage for your chosen approach.
- [ ] Protect admin writes and booking endpoints; derive the current user from authentication.
- [ ] Restrict booking reads/changes to the owner or authorized admin.
- [ ] Configure CORS and CSRF deliberately for the chosen frontend/authentication design.
- [ ] Test unauthenticated, forbidden, owner, other-user, and admin scenarios.

**Checkpoint F:** Review security configuration, secret handling and ownership tests.

### 7. Implement booking transactions and locking

- [ ] Accept flight ID and passenger details; validate passenger count and required fields.
- [ ] Calculate and persist price on the server; never trust a client-supplied total.
- [ ] Choose a database locking strategy or conditional atomic update to enforce seat capacity.
- [ ] Create booking, passenger records and inventory reservation in one transaction.
- [ ] Reject unavailable/departed flights and invalid state transitions consistently.
- [ ] Add a durable idempotency mechanism to make duplicate booking requests safe.
- [ ] Implement booking detail/list endpoints with ownership and pagination.
- [ ] Write real PostgreSQL concurrency tests: two requests for the last seat, rollback, and request retries.

**Checkpoint G:** Review transaction boundaries, locking behavior, SQL and race-condition test evidence.

### 8. Implement mock payment and cancellation

- [ ] Model mock payment success/failure and make confirmation idempotent.
- [ ] Define and implement expiry of pending reservations if the MVP includes seat holds.
- [ ] Make cancellation release inventory exactly once within a transaction.
- [ ] Enforce cancellation policy using server time and saved booking terms.
- [ ] Test duplicate payment/cancellation, expiry versus payment, and cancellation versus confirmation races.
- [ ] Clearly label mock payment behavior in API documentation and the portfolio README.

**Checkpoint H:** Review complete booking lifecycle, seat accounting and state transition tests.

### 9. Add administration and finish API quality

- [ ] Add admin airport/flight creation and updates with validation and authorization.
- [ ] Prevent schedule/capacity changes that break existing bookings; prefer status changes to unsafe deletion.
- [ ] Add explicit API examples, response codes and authentication documentation in OpenAPI.
- [ ] Keep log messages useful without logging passwords, tokens, or passenger personal data.
- [ ] Review error handling, money/date serialization, query counts and data exposure.
- [ ] Run a complete search-to-cancellation journey using Swagger or Postman.

**Checkpoint I:** Review admin controls, API consistency, documentation and manual journey evidence.

### 10. Prepare GitHub and deployment

- [ ] Run a clean build with Docker available; check all intended integration tests ran without skips.
- [ ] Add a CI workflow using Java 21, the Wrapper, and working Docker for Testcontainers.
- [ ] Document architecture, ERD, setup, environment variables, API examples and tradeoffs in README.
- [ ] Add reproducible local database setup and deployment packaging when the features are ready.
- [ ] Configure production secrets externally, schema migrations, database backups and HTTPS for deployment.
- [ ] Review all files and Git history for secrets, local IDE state and generated build files.
- [ ] Choose a license and confirm repository visibility before creating a GitHub repository.
- [ ] Do a final code review: correctness, tests, security, concurrency, readability and performance.
- [ ] Fix review findings, commit, create the GitHub repository and push when you are ready.
- [ ] Verify a fresh clone can build/run using only the documentation; add demo screenshots and a release tag.

**Final checkpoint:** Share the repository and test evidence for review before starting the frontend.

## Version references

- Spring Boot 3.5 requirements: https://docs.spring.io/spring-boot/3.5/system-requirements.html
- springdoc compatibility: https://springdoc.org/v2/
