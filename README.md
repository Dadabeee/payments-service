# payments-service

A compact **simulation** of payments written in Java 17 with Spring Boot and backed by PostgreSQL.
It shows creation that is idempotent under concurrency, lifecycle outcomes that are persisted, provider behaviour that is
deterministic, and errors returned as JSON. No real gateway is integrated and no money moves.

By default the API has no authentication and listens on loopback. Only use synthetic customer data.
This local engineering prototype has no authorization, settlement, accounting ledger or webhooks, and refund or
cancellation operations are not implemented.

## Building and running

You need Java 17, PostgreSQL 15 or 16 and, for the HTTP demo, Python 3.
The Gradle 8.14.3 wrapper checked into the repo verifies the checksum of its distribution.

```sh
./gradlew --no-daemon bootJar
docker compose up -d postgres
java -jar build/libs/payments-service.jar
python scripts/demo.py --output build/demo/proof.json
```

Windows users should run `./gradlew.bat`. By default the development database is `localhost:5432/payments_service` with
username and password `postgres`/`postgres`. If needed, override `DATABASE_URL`, `DB_USERNAME`, `DB_PASSWORD` and `PORT`;
`BIND_ADDRESS` is `127.0.0.1` unless changed.

Once the jar is built, `docker compose up --build` starts both services. Ports that are published bind to loopback on
the host, while inside its container the API binds to every interface. Compose keeps the PostgreSQL 15 data volume it
originally used, waits until the database reports healthy, and copies `payments-service.jar` by its explicit name
instead of using a wildcard.

Over real HTTP, the demo covers four concurrent creates that share one key, concurrent confirmations, conflicts of
payload or method, replaying a declined receipt, recovery after the provider was unavailable before acceptance, and
invalid input. It prints a JSON proof containing three saved terminal receipts.
Stop the app, start it again against the same database, and then check that the data persisted:

```sh
python scripts/demo.py --verify-receipts build/demo/proof.json
```

## API contract

To create, send `POST /api/v1/payments`:

```json
{"amount":12.50,"currency":"USD","customerEmail":"customer@example.com","customerId":"customer-1","description":"Simulated payment"}
```

`amount` is expressed in decimal **major currency units**, so `12.50 USD` means twelve dollars and fifty cents.
Input may have up to 17 digits before the decimal point and 2 after it, and the minimum is `0.01`.
The currency has to be an ISO 4217 currency known to Java 17 with between zero and two minor-unit digits; amounts in
`JPY` must be whole numbers, and `BHD` and `XXX` are not supported. Validation makes sure nothing is rounded silently.
Currencies are never converted.

An email is required and must be valid, and neither its raw nor its normalized form may exceed 254 characters.
The currency is normalized to upper case, and the whole email to lower case using `Locale.ROOT`; looking up a customer
ignores case. The optional `customerId` may be at most 100 characters and `description` at most 255.
For replay, their exact values matter, including whether a value is null or an empty string.

For retries of a creation, send `Idempotency-Key`. Within this unauthenticated simulation the key is global and case
sensitive, and it must be 1 to 100 characters long, each an ASCII letter, digit, `.`, `_`, `:` or `-`.
A retry that matches gets HTTP 201 and the **current committed state** of the same payment.
Differences in the numeric scale of the amount, or in the case of the currency or email, do not cause conflicts.
If the amount, currency, email, customerId or description differs, the response is HTTP 409 `idempotency_conflict`.
A key lives as long as its row. When the key is left out, each payment created is independent.

To confirm, send `POST /api/v1/payments/{id}/confirm` with `{"paymentMethodId":"pm_success"}`:

| Method | HTTP status | Result that is persisted |
| --- | --- | --- |
| `pm_success` | 200 | `COMPLETED`, with `completedAt` in UTC and no failure reason |
| `pm_decline` | 200 | `FAILED`, with a stable failure reason and no `completedAt` |
| `pm_unavailable` | 503 `provider_unavailable` | Stays `PENDING`; no method or outcome is consumed |
| Unknown method | 400 `invalid_request` | Stays `PENDING` |

The simulator is pure: it produces no random outcomes, never sleeps, makes no network calls and has no external effects.
`pm_unavailable` always fails **before acceptance**, so use `pm_success` to show recovery.
The tests also inject temporary unavailability and retry with the same method once it has recovered.
If an operation is interrupted, the interruption flag is kept and the operation fails before acceptance.

Confirmation takes a lock on the row. Whichever success or decline commits first decides the outcome.
Sending that method again returns the existing HTTP 200 receipt without calling the provider a second time, even after a
restart. Sending a different method gives HTTP 409 `confirmation_conflict`, and other existing states give HTTP 409
`state_conflict`. `PROCESSING` only exists while the transaction is running. The enum values for cancellation and refund
are kept for records that already exist, but there are no transitions or endpoints for them.

To read, use `GET /api/v1/payments/{id}` or `GET /api/v1/payments/customer/{email}`.
`GET /api/v1/payments/health` checks access to the database and the health of the simulation, not a real gateway.

Errors from payment operations come back as JSON containing `code`, `status`, `message`, a UTC `timestamp`, `path`,
`errorId` and, optionally, field `errors`. Invalid requests get HTTP 400, a payment that does not exist gets HTTP 404
`payment_not_found`, conflicts get HTTP 409, a known unavailability before acceptance gets HTTP 503, and unexpected
failures get HTTP 500 `internal_error` without any internal exception details. Routes that do not exist, wrong verbs and
unsupported content types produce JSON errors with HTTP 404, 405 or 415. A decline is an operation that succeeded with
HTTP 200 and returns `FAILED`.

## Verification

Tests need a **dedicated PostgreSQL database that can be thrown away**, because the test profile uses `create-drop`.
Never run the tests against development data or data you want to keep. For example:

```sh
docker run --rm --name payments-service-tests -e POSTGRES_DB=payments_service_test -e POSTGRES_USER=pay_test -e POSTGRES_PASSWORD=pay_test -p 127.0.0.1:5433:5432 postgres:16-alpine
```

Wait for PostgreSQL to report that it is ready, then run this in another terminal:

```sh
DATABASE_URL=jdbc:postgresql://127.0.0.1:5433/payments_service_test DB_USERNAME=pay_test DB_PASSWORD=pay_test ./gradlew --no-daemon test bootJar
```

The same in PowerShell:

```powershell
$env:DATABASE_URL = 'jdbc:postgresql://127.0.0.1:5433/payments_service_test'
$env:DB_USERNAME = 'pay_test'
$env:DB_PASSWORD = 'pay_test'
./gradlew.bat --no-daemon test bootJar
```

The suite checks real PostgreSQL metadata and makes independent request transactions overlap behind database locks.
It verifies provider call counts, one row per key, conflicts on payloads, replay of terminal states, confirmation methods
that compete, rollback after failures both known and unexpected, validation of money and input, and lifecycle states that
are reserved. Tests of the pure simulator cover deterministic identifiers and outcomes and a preserved interruption.
CI runs on PostgreSQL 15 and 16 and builds the executable jar, exercises the real HTTP API, restarts the app to confirm saved
receipts, and uploads the reports and the JSON proof.

## Boundaries and existing data

Keys are serialized with advisory locks in PostgreSQL that are scoped to the transaction and taken before the lookup,
under explicit `READ_COMMITTED` isolation so that a request which waited sees what the winner committed.
Confirmation takes a pessimistic lock on the row. Application transactions that are independent coordinate through
PostgreSQL rather than through mutexes that exist only in the JVM. If key hashes collide, unrelated keys are merely
delayed, and locks are released at commit or rollback.

Provider references for new payments are derived from the payment UUID that was assigned.
Pending references that already exist and start with `pi_` can still be confirmed with the simulated methods, and
terminal records that stored a matching method can still be replayed within the current input limits.
The rows, columns and numeric storage stay as they are, and no amounts are rescaled. Retries are subject to the new
validation as well. New timestamps are UTC with PostgreSQL microsecond precision, so an immediate response matches the
saved receipt; timestamp values that already exist are not rewritten.

Hibernate `ddl-auto: update` still manages the schema, which fits an unreleased prototype but is not a versioned
migration strategy for production. The guarantees only extend to PostgreSQL state and the pure simulator.
With a real gateway, provider-side idempotency and reconciliation would be needed for timeouts or crashes whose outcome
is ambiguous, because a database transaction by itself cannot guarantee that external payment effects happen exactly once.
