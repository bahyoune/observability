# Cloud-Native Order, Payment & Identity Platform (v3)

> A production-style microservices platform built with **Spring Boot 3**, **Spring Cloud**, **Kafka**, **Saga Pattern**, **JWT Security**, **Redis Rate Limiting**, **Resilience4j**, **OpenTelemetry**, and **Docker Compose**.

![Java](https://img.shields.io/badge/Java-17%2B-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-Microservices-blue)
![Kafka](https://img.shields.io/badge/Kafka-Event--Driven-black)
![Saga](https://img.shields.io/badge/Pattern-Saga-success)
![DLT](https://img.shields.io/badge/Kafka-DLT-critical)
![Redis](https://img.shields.io/badge/Redis-Rate%20Limit-red)
![Tests](https://img.shields.io/badge/Tests-Repository%20%7C%20Unit%20%7C%20Slice%20%7C%20Integration-informational)
![Observability](https://img.shields.io/badge/Observability-OpenTelemetry-purple)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED)

---

## Table of Contents

- [Overview](#overview)
- [Engineering Highlights](#engineering-highlights)
- [Architecture Overview](#architecture-overview)
- [Business Scenario](#business-scenario)
- [Services Summary](#services-summary)
- [What’s New in v3](#whats-new-in-v3)
- [Core Architecture Patterns](#core-architecture-patterns)
- [Security Model](#security-model)
- [Rate Limiting with Redis](#rate-limiting-with-redis)
- [Event-Driven Reliability](#event-driven-reliability)
- [Observability Stack](#observability-stack)
- [Testing Strategy](#testing-strategy)
- [Repository Structure](#repository-structure)
- [Docker Compose Entry Point](#docker-compose-entry-point)
- [Configuration Flow](#configuration-flow)
- [How to Run the Platform](#how-to-run-the-platform)
- [Access URLs](#access-urls)
- [Why This Is a Strong Recruiter Project](#why-this-is-a-strong-recruiter-project)
- [Author](#author)

---

## Overview

This repository presents a **realistic cloud-native microservices platform** designed around a complete business workflow:

### System Architecture Snapshot

This project demonstrates a **production-style cloud-native microservices architecture** built with:

• Spring Boot 3  
• Spring Cloud Gateway  
• Kafka Event-Driven Communication  
• Saga Pattern for distributed transactions  
• JWT Authentication with refresh & revocation  
• Redis-based rate limiting  
• OpenTelemetry observability stack  
• Docker Compose full platform orchestration  
• CI-ready testing architecture

### Platform Services

| Service | Responsibility |
|--------|---------------|
| API Gateway | Security, routing, rate limiting |
| User Service | Authentication, JWT, identity |
| Order Service | Saga orchestration |
| Payment Service | Payment processing & idempotency |
| Config Server | Centralized configuration |
| Discovery Server | Service registry |
| Kafka | Event-driven communication |
| Redis | Distributed rate limiting |
| Observability Stack | Metrics, logs, tracing |

---

## Engineering Highlights

✔ Distributed transactions with Saga Pattern  
✔ Event-driven architecture using Kafka  
✔ Dead Letter Topic (DLT) reliability model  
✔ Redis distributed rate limiting at the gateway  
✔ JWT authentication with refresh and revocation  
✔ Idempotent Kafka consumers  
✔ Observability with OpenTelemetry + Grafana stack  
✔ Full Docker Compose platform  
✔ Multi-layer testing strategy (unit / slice / integration)

### What This Project Demonstrates

This project shows practical experience with:

• cloud-native architecture design  
• distributed systems reliability patterns  
• event-driven communication  
• microservice security boundaries  
• platform observability  
• production-style testing strategies  

---

## Architecture Overview

![Architecture design](./design.png)

At a high level, the platform follows this model:

```text
Client
  ↓
API Gateway
  ├─ Redis (rate limiting)
  ├─ User Service
  ├─ Order Service
  └─ Payment Service
        ↓
       Kafka
        ↓
Observability Stack
````

The architecture is designed around **clear service boundaries**, **stateless communication**, **gateway-level protection**, and **asynchronous reliability**.

---

## Business Scenario

The platform models a simple but realistic workflow:

1. A user signs up or logs in
2. The User Service generates an **access token** and **refresh token**
3. The client accesses the platform through the **API Gateway**
4. The Gateway applies **JWT validation and Redis-backed rate limiting**
5. The client creates an order
6. The Order Service stores the order as `PENDING`
7. The Order Service publishes an event to Kafka
8. The Payment Service consumes the event and processes payment
9. The Payment Service emits either:

   * `PaymentSucceeded`
   * or `PaymentFailed`
10. The Order Service reacts and updates the order state:

* `CONFIRMED`
* or `CANCELLED`

This demonstrates:

* synchronous + asynchronous collaboration
* eventual consistency
* idempotent consumer design
* error isolation with DLT
* gateway-level traffic protection

---

## Services Summary

| Service                     | Responsibility                                                          |
| --------------------------- | ----------------------------------------------------------------------- |
| **Config Server**           | Centralized configuration management                                    |
| **Discovery Server**        | Service registration and discovery                                      |
| **API Gateway**             | Routing, JWT validation, Redis rate limiting, resilience at entry point |
| **Redis**                   | Distributed rate limit store for the gateway                            |
| **User Service**            | Signup, login, refresh token, logout/revocation, JWT generation         |
| **Order Service**           | Order lifecycle, saga orchestration, Kafka publishing                   |
| **Payment Service**         | Payment processing, idempotency, result publishing                      |
| **Kafka**                   | Event-driven communication backbone                                     |
| **OpenTelemetry Collector** | Telemetry ingestion and routing                                         |
| **Prometheus**              | Metrics storage                                                         |
| **Tempo**                   | Distributed trace backend                                               |
| **Loki**                    | Log aggregation                                                         |
| **Grafana**                 | Dashboards and visualization                                            |

---

## What’s New in v3

This version reflects significant maturity improvements across the platform.

### Platform-Level Improvements

* Added **rate limiting with Redis** at the API Gateway
* Better README consistency across services
* Stronger test architecture across all services
* Improved Docker-based execution story
* More complete system presentation for public GitHub

### User Service

* Added **login + refresh token workflow**
* Added **logout / token revocation**
* JWT access token generation now uses **`UserDetails`**
* Signup role migrated from primitive value to **`Role_Enum`**
* User entity creation improved with **Builder pattern**
* Added `LoginOrEmailExistException`
* Better signup validation and controller error responses
* Added repository, unit, slice, and integration tests
* Added Docker support

### Order Service

* Refactored saga creation logic into smaller clean-code functions
* Added `KafkaErrorPublishException`
* Added `KafkaPublish` component to decouple Kafka internals from business logic
* Controllers now explicitly return:

  * `200` when Kafka event publication succeeds
  * `400` when publication fails
* Improved warning logging when payment events reference non-existing orders
* Added repository, unit, slice, and integration tests
* Added DLT-aware reliability model

### Payment Service

* Added `KafkaPublish` component to isolate transport concerns
* Reinforced event-driven processing structure
* Maintains idempotent processing strategy
* Includes retry / DLT handling foundations
* Added repository, unit, slice, and integration tests

---

## Core Architecture Patterns

This platform intentionally demonstrates several important distributed-system patterns.

### 1. Saga Pattern

The order/payment workflow uses a **Saga-based distributed transaction model**.

Why:

* no shared database
* no 2-phase commit
* each service owns its own transaction

Flow:

```text
Order created
   ↓
Order event published
   ↓
Payment processed
   ├─ success → confirm order
   └─ failure → cancel order
```

### 2. Event-Driven Architecture

Kafka is used to decouple services and support asynchronous workflows.

Benefits:

* loose coupling
* scalability
* better failure isolation
* replay/debug potential

### 3. Idempotency

Because Kafka is **at-least-once**, duplicate events are possible.

The Payment Service handles this by ensuring the same payment event is not applied twice.

### 4. Circuit Breaker

Resilience4j is used to prevent cascading failures in synchronous service communication.

### 5. Dead Letter Topic (DLT)

Messages that cannot be processed safely are redirected to a dead letter topic rather than being retried forever or lost silently.

### 6. API Gateway Security Boundary

Only the **API Gateway** is public. Internal services stay isolated.

### 7. Distributed Rate Limiting

The API Gateway uses **Redis-backed rate limiting** to protect the platform from abusive traffic, bursts, and accidental overload.

---

## Security Model

The platform uses a **JWT-based security model** centered around the User Service.

### Authentication

* Signup
* Login
* Access token issuance
* Refresh token issuance
* Logout / refresh token revocation

### Authorization

* JWT validated at the API Gateway
* Roles propagated through the token
* Internal services remain protected behind the gateway

### Security principles

* only one public entry point
* stateless authentication
* centralized token management
* rate limiting at the gateway

Conceptual flow:

```text
Client
  ↓ credentials
User Service
  ↓ access token + refresh token
Client
  ↓ access token
API Gateway
  ↓ internal services
```

---

## Rate Limiting with Redis

A key platform feature is **distributed rate limiting** implemented at the **API Gateway** using **Redis**.

### Why rate limiting matters

In real systems, a gateway should not only route traffic. It should also protect downstream services from:

* abusive clients
* accidental traffic spikes
* brute-force attempts
* resource exhaustion
* uneven request bursts

### Why Redis is used

Redis provides a fast, centralized, and distributed store for rate limit counters, which makes it suitable for:

* multiple gateway instances
* shared request limits
* low-latency token bucket / request counting logic
* production-ready traffic control

### Gateway flow

```text
Client
  ↓
API Gateway
  ├─ check JWT
  ├─ check Redis rate limit
  ├─ allow request
  └─ or reject with rate-limit response
```

### Benefits

* protects internal microservices
* improves platform stability
* provides consistent limits across distributed gateway instances
* adds a real production concern that many demo projects ignore

### Typical protected use cases

* login endpoints
* signup endpoints
* order creation endpoints
* repeated client polling or burst traffic

This makes the architecture feel more realistic and more attractive to reviewers who care about production-readiness.

---

## Event-Driven Reliability

A strong point of this system is its handling of asynchronous reliability.

### Retry Strategy

Transient failures can be retried automatically.

### Idempotency

Duplicate Kafka deliveries do not produce duplicate business execution.

### DLT Strategy

Non-recoverable failures are redirected to dead letter topics.

### Why this matters

This is exactly the kind of concern real production systems must address:

* malformed payloads
* poison messages
* temporary downstream errors
* duplicated events
* message processing visibility

Conceptual flow:

```text
Main Topic
   ↓
Consumer
   ├─ success → business flow continues
   └─ failure → DLT
```

DLT enables:

* debugging
* auditing
* monitoring
* controlled replay

---

## Observability Stack

All services are instrumented using **OpenTelemetry** and routed through a centralized collector.

### Telemetry Flow

```text
Spring Boot Services
   ↓ OTLP
OpenTelemetry Collector
   ├─ Metrics → Prometheus
   ├─ Traces  → Tempo
   └─ Logs    → Loki
```

### Benefits

* one telemetry entry point
* backend-agnostic collection
* cleaner service configuration
* easier correlation between logs, traces, and metrics

### Observability tools

* **Prometheus** for metrics
* **Tempo** for distributed tracing
* **Loki** for logs
* **Grafana** for dashboards

### Example monitoring use cases

* request latency through the gateway
* rate-limit rejection visibility
* saga trace from order to payment
* Kafka failure monitoring
* DLT visibility
* retry/fallback analysis
* authentication and token activity

**Grafana**

* Login: `admin`
* Password: `admin`

---

## Testing Strategy

Each service follows a layered testing approach.

### Repository Tests

Validate persistence, queries, and state transitions `@DataJpaTest`.

### Unit Tests

Validate business logic in isolation using Mockito.

### Slice Tests

Validate controllers and HTTP contracts using `@WebMvcTest`.

### Integration Tests

Validate full Spring context behavior, Kafka integration, endpoint-to-event flows, and asynchronous processing `@SpringBootTest`.

### Test technologies used across the platform

* JUnit 5
* Mockito
* MockMvc
* spring-security-test
* jackson-databind
* spring-kafka-test
* Testcontainers Kafka/junit-jupiter
* Awaitility
* spring-cloud-contract-wiremock

This shows that the system is not only designed, but also **tested at multiple levels like a real engineering platform**.

---

## Repository Structure

Each microservice is maintained as an **independent repository**, which mirrors real-world microservice ownership.

| Component              | Repository                                                      |
| ---------------------- | --------------------------------------------------------------- |
| **Config Server**      | `https://github.com/bahyoune/config_server`                     |
| **Configuration Repo** | `https://github.com/bahyoune/config_repo`                       |
| **Discovery Server**   | `https://github.com/bahyoune/eureka_server`                     |
| **API Gateway**        | `https://github.com/bahyoune/api_gateway`                       |
| **User Service**       | `https://github.com/bahyoune/user_service`                      |
| **Order Service**      | `https://github.com/bahyoune/order_service`                     |
| **Payment Service**    | `https://github.com/bahyoune/payment_service`                   |
| **Root Stack**         | `https://github.com/bahyoune/cloud_native_microservices_system` |

---

## Docker Compose Entry Point

The entire platform is orchestrated from a **single root `docker-compose.yml`**.

### Why this matters

* one-command startup
* easier onboarding
* simpler demonstration
* consistent service networking
* better interview/demo experience

### Root project structure

```text
cloud_native_microservices_system/
│
├── docker-compose.yml
│
├── config-server/
├── eureka-server/
├── api-gateway/
├── user-service/
├── order-service/
├── payment-service/
│
├── observability/
│   ├── otel-collector.yml
│   ├── prometheus.yml
│   ├── loki.yml
│   ├── tempo.yml
│   └── grafana/
│       ├── datasource/
│       │   └── grafana-datasources.yml
│       │   
│       └── dashboards/
│           ├── spring-boot-observability2.json
│           └── grafana-datasources.yml
└── README.md
```

### Docker networking model

All services share the same Docker Compose network and communicate using service names.

Example:

```yaml
order-service -> http://order-service:8082
api-gateway  -> http://api-gateway:8080
redis        -> redis:6379
otel         -> http://otel-collector:4317
```

No hardcoded IPs, which makes the platform more portable and cloud-ready.

---

## Configuration Flow

The startup/configuration flow is:

1. Config repository stores externalized configuration
2. Config Server serves configuration to services
3. Services load configuration at startup
4. Discovery Server registers services
5. API Gateway loads routing, security, and Redis rate-limit configuration
6. Telemetry is sent to the OpenTelemetry Collector

Conceptual flow:

```text
Config Repo → Config Server → Services
```

---

## How to Run the Platform

### 1. Clone repositories

```bash
git clone https://github.com/bahyoune/cloud_native_microservices_system
git clone https://github.com/bahyoune/config_server
git clone https://github.com/bahyoune/eureka_server
git clone https://github.com/bahyoune/api_gateway
git clone https://github.com/bahyoune/user_service
git clone https://github.com/bahyoune/order_service
git clone https://github.com/bahyoune/payment_service

cd cloud_native_microservices_system
```

### 2. Build services (optional if not using prebuilt images)

```bash
mvn clean package -DskipTests
```

### 3. Build Docker images

```bash
docker build --no-cache -t <service-name>:3.0 .
```

### 4. Start the full platform

```bash
docker compose up -d --build
```

### 5. Verify startup

```bash
docker compose ps
```

All services, including Redis, should be healthy and reachable from the shared Docker network.

---

## Access URLs

| Component   | URL                                            |
| ----------- | ---------------------------------------------- |
| API Gateway | [http://localhost:8080](http://localhost:8080) |
| Grafana     | [http://localhost:3000](http://localhost:3000) |

---

## Why This Is a Strong Recruiter Project

This platform demonstrates much more than “I know Spring Boot”.

It shows that you understand:

* microservice decomposition
* centralized config and discovery
* gateway-driven security
* JWT authentication flows
* refresh token and revocation design
* Redis-backed rate limiting
* event-driven communication
* saga orchestration
* idempotency
* retry and DLT
* resilience patterns
* observability
* Dockerized platform orchestration
* multi-level testing strategy

That combination is valuable because it reflects **how modern backend systems are really designed**.

For recruiters or engineering managers, this project signals:

* strong backend fundamentals
* cloud-native thinking
* architectural maturity
* attention to reliability and protection
* ability to build complete systems, not isolated APIs

---

## Author

**Bah Youne**
Founder & Backend / Full Stack Java Developer

* GitHub: [http://github.com/bahyoune]
* LinkedIn: [http://linkedin.com/in/younoussa-bah]


