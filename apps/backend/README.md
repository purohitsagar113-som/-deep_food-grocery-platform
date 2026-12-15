# Backend

Initial REST API scaffold for the Food + Grocery Delivery Platform. It uses
Java 21, Spring Boot, Maven, Spring Security, Spring Data JPA, and PostgreSQL.
There are no domain entities, business endpoints, authentication flows, or
business rules yet.

## Prerequisites

- JDK 21
- Maven 3.9 or later
- A PostgreSQL instance and an empty `food_grocery` database

No dependencies have been installed as part of this scaffold. Maven will need
network access to resolve dependencies the first time you build or run it.

## Configuration

Set these environment variables before starting the application:

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `DB_URL` | No | `jdbc:postgresql://localhost:5432/food_grocery` | PostgreSQL JDBC URL |
| `DB_USERNAME` | Yes | — | PostgreSQL application username |
| `DB_PASSWORD` | Yes | — | PostgreSQL application password |
| `SERVER_PORT` | No | `8080` | HTTP port |

Supply database credentials through your local environment or an approved
secret manager. Do not commit credentials. Hibernate is configured to validate
the schema, not create or update it automatically.

## Run

From this directory, with Java, Maven, and PostgreSQL configured:

```text
mvn spring-boot:run
```

The only available route is `GET /api/v1/health`, which returns a minimal
`{"status":"UP"}` response. It confirms the web application is responding; it
does not check database readiness.

## Security status

The health route is public and returns no infrastructure details. All other
requests are denied by default. The API is stateless, but JWT authentication
and role-based authorization have not been implemented; do not expose this
scaffold as a usable production API.

## Checks

Run the test suite from this directory with:

```text
mvn test
```
