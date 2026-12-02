# PayPal Payment Integrated Processing System

A payment processing system built with Spring Boot microservices that integrates the PayPal Checkout (Orders v2) API. It covers the full payment lifecycle: create payment, redirect the customer to PayPal, capture after approval, and reconcile payments whose outcome is unknown.

> Built during the HulkHire Tech Java Developer program, together with batchmates. (Keep or edit this line as you prefer.)

## Architecture

```
Client / Postman
      │
      ▼
Payment Processing Service ──► Payment Validation Service
      │  (Eureka lookup + circuit breaker)        [DESCRIBE: what it validates]
      ▼
PayPal Provider Service ──► PayPal API (OAuth, Create Order, Capture Order)

Eureka Service Registry: service discovery for all services
```

| Service | Port | Responsibility |
|---|---|---|
| Eureka-Service-Registry | 8761 | Service registry, dynamic discovery |
| Payment Processing Service | 8082 | Owns payment data and status, exposes the merchant-facing payment APIs |
| Paypal Provider Service | 8083 | All PayPal communication: OAuth token, create order, capture order |
| Payment Validation Service | [PORT] | [DESCRIBE: for example request validation or business rules before processing] |

## Payment status flow

`CREATED → INITIATED → PENDING → APPROVED → SUCCESS / FAILED`

- Only the Payment Processing Service updates payment status.
- Success and Failed are final and never change.
- A timeout or no response from PayPal is not treated as a failure. The payment stays open and a scheduled reconciliation job checks PayPal for the real state.
- Retries use the same request id (idempotency), so a customer is never charged twice.

## Key design points

- **Design patterns:** Factory and Strategy for status processors, Template Method for the shared processing logic.
- **Data access:** Spring JDBC, with Flyway versioned SQL scripts for the schema.
- **Resilience:** circuit breaker (Resilience4j) between Processing and Provider services.
- **Security:** PayPal OAuth 2.0 client-credentials flow, token cached and refreshed before expiry. Secrets come from environment variables, never from source code.
- **Error handling:** global `@RestControllerAdvice` with standard error codes.
- **Observability:** centralized logging with SLF4J/Logback (add Grafana/Loki if you used them).

## Tech stack

Java 17, Spring Boot, Spring Cloud (Eureka), Spring JDBC, MySQL, Flyway, Resilience4j, Docker, Docker Compose, Maven, PayPal REST API, Postman. (Add Kafka, AWS EC2/RDS/Secrets Manager, Swagger, Grafana/Loki if they are in your version.)

## Run locally

1. Create a PayPal sandbox app at developer.paypal.com and note the client id and secret.
2. Copy `.env.example` to `.env` and fill in your values. Never commit `.env`.
3. Start everything:

```bash
docker compose up --build
```

4. Open the Eureka dashboard at http://localhost:8761 and confirm the services are registered.

## Try the flow

```bash
# 1. Create a payment
curl -X POST http://localhost:8082/v1/payments -H "Content-Type: application/json" -d '{
  "merchantReference": "ORDER-1001", "amount": 1.00, "currency": "USD",
  "returnUrl": "https://example.com/return", "cancelUrl": "https://example.com/cancel" }'

# 2. Initiate: returns the PayPal redirect URL; approve it with a sandbox buyer account

# 3. Capture after approval
curl -X POST http://localhost:8082/v1/payments/<transactionReference>/capture
```

(Adjust the endpoints above to match your actual APIs.)

## What I worked on

- [Add 3 to 5 bullets in your own words, e.g. PayPal create/capture integration, status processors, error handling, Docker setup]

## Project structure

```
├── Eureka-Service-Registry
├── Payment Processing Service
├── Payment Validation Service
├── Paypal Provider Service
├── assets
└── docker-compose.yml
```
