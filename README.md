# PayPal Payment Integrated Processing System

## Project Overview

A Java and Spring Boot-based microservices project focused on integrating PayPal payment APIs and managing the end-to-end payment processing lifecycle.

The system is designed around two primary services:

- **Payment Processing Service:** Manages payment requests, transaction records, and payment status updates.
- **PayPal Provider Service:** Handles communication with PayPal APIs, including authentication and order operations.

This repository is a learning/reference project documenting concepts explored during my Java Developer training and internship.

## Architecture

The project architecture follows a microservices approach, separating payment processing responsibilities from external PayPal integration.

### Payment Flow

```text
Create Payment
      |
      v
Payment Processing Service
      |
      v
Initiate Payment
      |
      v
PayPal Provider Service
      |
      v
PayPal Create Order API
      |
      v
Customer Approval
      |
      v
PayPal Capture Order API
      |
      v
Payment Status Update
```

## Key Concepts

- PayPal Create Order, Get Order, and Capture Order API integration
- OAuth 2.0 authentication for PayPal API communication
- Payment lifecycle management:
  `Created → Initiated → Pending → Approved → Success / Failed`
- REST API development using Spring Boot
- Database operations and transaction tracking
- Factory and Strategy design patterns for payment status processing
- Error handling and failure scenarios
- Idempotency and payment reconciliation
- Circuit Breaker pattern using Resilience4j
- Microservice communication and service discovery

## Technology Stack

| Category | Technologies |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3.4 |
| Backend | Spring JDBC, REST APIs |
| Database | MySQL |
| Build Tool | Maven |
| Payment Gateway | PayPal REST APIs |
| Authentication | OAuth 2.0 |
| Microservices | Netflix Eureka |
| Resilience | Resilience4j |
| Containerization | Docker, Docker Compose |
| Messaging | Apache Kafka |
| Cloud | AWS EC2, AWS RDS, AWS Secrets Manager |
| Logging & Monitoring | SLF4J, Logback, Grafana, Loki, Prometheus |
| API Testing | Postman, Swagger |

## Payment Status Management

The payment processing workflow uses six statuses:

1. **Created** – Payment request is created.
2. **Initiated** – Payment processing begins.
3. **Pending** – Waiting for the external payment provider.
4. **Approved** – Customer has approved the payment.
5. **Success** – Payment capture is completed successfully.
6. **Failed** – Payment processing has failed.

## Learning Outcomes

- Understanding real-world payment processing workflows.
- Developing REST APIs with Spring Boot.
- Working with external payment gateway APIs.
- Understanding microservices architecture and service communication.
- Applying Factory and Strategy design patterns.
- Handling API errors, timeouts, and payment failure scenarios.
- Understanding database persistence and transaction tracking.
- Learning Docker-based deployment and AWS infrastructure.

## Important Note

This repository is a learning/reference project and is not the original proprietary source code from my internship. Any third-party implementation included here must be used only in accordance with its author's license or explicit permission.
