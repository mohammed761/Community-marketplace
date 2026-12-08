# Community Marketplace

REST API backend that connects customers with local professionals (carpenter, plumber, electrician, metalworker, painter, other). Customers browse professionals, book them and leave reviews. Professionals manage their availability and accept or decline bookings.

## Stack

Java 21, Spring Boot 3.5, Spring Security with JWT (jjwt), Spring Data JPA / Hibernate, MySQL, Bean Validation, springdoc OpenAPI (Swagger UI), Lombok, Maven.

## Structure

`controller` / `service` / `repository` / `model` / `dto` / `config` layers.

## Roles and main flows

- Two roles: `CUSTOMER` and `PROFESSIONAL`.
- Auth: `POST /api/auth/signup`, `POST /api/auth/signin`, `GET /api/auth/me`. Stateless JWT with a 1 hour expiry.
- Professionals: `/api/professionals` (create profile, list, get by id, `PUT /availability`).
- Customers: `/api/customers`.
- Bookings: `/api/bookings` (create, list my bookings, customer and professional views, `PUT /{id}/status`).
- Booking status: `PENDING`, `ACCEPTED`, `DECLINED`, `CANCELLED`, `COMPLETED`.
- Reviews: `/api/reviews` (create, list by professional, list my reviews).

## Run locally

1. Create a MySQL database named `community_marketplace`.
2. Set the datasource username and password and the JWT secret for your environment (property names are in `src/main/resources/application.properties`).
3. Start the app: `./mvnw spring-boot:run`
4. Swagger UI: `http://localhost:8080/swagger-ui.html`
