# Cloud-Native Order & Payment System v2.0.0

**Spring Boot + Kafka + Saga + Circuit Breaker + Observability**

This repository demonstrates a **real-world, production-ready microservices architecture** built with **Spring Boot 3**, **Kafka**, and **Spring Cloud**.

It focuses on **resilience, scalability, and observability**, combining:

* **Clean Code + Rest API** disponible v2.0.0
* **Saga Pattern** for distributed transactions
* **Idempotency + Retry + Dead Letter Topic (DLT)**
* **Circuit Breaker (Resilience4j)**
* **JWT Security & Rate Limiting**
* **Centralized Observability via OpenTelemetry Collector**
* **Single Docker Compose deployment**

---

## Architecture Overview

![Architecture design](./design.png)
---

## Services Summary

| Service             | Responsibility                                    |
| ------------------- | ------------------------------------------------- |
| **Config Server**   | Centralized configuration                         |
| **Eureka Server**   | Service discovery                                 |
| **API Gateway**     | Security, routing, rate limiting, circuit breaker |
| **User Service**    | User & role management, JWT                       |
| **Order Service**   | Order lifecycle, Saga orchestration               |
| **Payment Service** | Payment execution, Saga participant               |
| **Kafka**           | Event-driven communication                        |
| **Otel Collector**  | Central telemetry collection & routing            |
| **Prometheus**      | Metrics storage                                   |
| **Tempo**           | Distributed tracing                               |
| **Loki**            | Log aggregation                                   |
| **Grafana**         | Visualization                                     |

---

## Clean Code & Clean API Guidelines v2.0.0

This project follows a set of principles aimed at keeping the codebase **readable, maintainable, and scalable** as the system and the team grow.

These guidelines are not about personal style - they are about **reducing cognitive load, avoiding hidden complexity, and preventing production issues**.

---

### Clean Code Principles

* **Write code for humans first**
  Prefer clear naming and simple logic over clever implementations.
  Code should be understandable without additional explanations.

* **Keep methods small and focused**
  Each method should have a single responsibility.
  Smaller methods are easier to test, debug, and evolve.

* **Make side effects explicit**
  Avoid hidden state changes.
  Clearly separate business logic from infrastructure and external interactions.

* **Fail fast and fail clearly**
  Validate inputs early and use meaningful exceptions.
  Clear error handling improves both developer experience and system reliability.

---

### Clean REST API Design

* **Use nouns, not verbs, in endpoints**
  Endpoints represent resources, not actions.
  Example:

  ```
  GET /users/{id}/orders
  ```

* **Respect HTTP semantics**
  Use standard HTTP methods consistently:

  * `GET` for reading
  * `POST` for creation
  * `PUT` / `PATCH` for updates
  * `DELETE` for removal

* **Design APIs around business concepts**
  Resource hierarchies should reflect real-world relationships, not internal implementation details.

* **Version APIs explicitly**
  Versioning protects consumers and allows the system to evolve safely:

  ```
  /api/v1/...
  ```

---

### Contribution Expectations

Contributors are encouraged to **align new code with these standards** when submitting changes.

If an existing area does not yet follow these guidelines, it may be **progressively refactored in future releases** to improve overall consistency and quality.

---

### The Advantages

> Clean code reduces mental overhead.
> Clean APIs reduce coupling.
> Both reduce bugs and production incidents.

These principles help the project scale - not just technically, but also organizationally.

---

## Circuit Breaker (Resilience4j)

Circuit breakers are used to **prevent cascading failures** when a downstream service becomes unstable.

### Where Circuit Breakers Are Applied

| Component         | Purpose                           |
| ----------------- | --------------------------------- |
| API Gateway       | Protects backend services         |
| Order -> Payment   | Prevents blocking on slow payment |
| Feign / WebClient | Timeout & fallback handling       |

### Behavior

1. **Closed** -> Normal traffic
2. **Open** -> Requests fail fast
3. **Half-Open** -> Test recovery

### Example Scenarios

* Payment Service is slow -> Circuit opens
* Order Service immediately fails fast
* System remains responsive
* Automatic recovery when service is back

* No thread exhaustion
* Faster failure detection
* Stable system under stress

---

## Saga Pattern (Order -> Payment)

This project uses a **choreography-based Saga**.

### Flow

1. Order Service creates order
2. Publishes `OrderCreateEvent`
3. Payment Service consumes event
4. Payment Service:

   * Validates business rules
   * Applies idempotency
   * Persists payment
5. Emits:

   * `PaymentSucceeded`
   * or `PaymentFailed`
6. Order Service updates or compensates

* No distributed locks
* Eventual consistency
* High scalability

---

## Idempotency Strategy

Kafka guarantees **at-least-once delivery**, so duplicate events are possible.

To prevent duplicate payments:

* Each payment event contains a unique `orderId`
* Payment Service checks persistence layer
* Already processed events are ignored safely

* Safe retries
* No duplicate payments

---

## Retry & Dead Letter Topic (DLT)

| Failure Type                    | Handling             |
| ------------------------------- | -------------------- |
| Transient error                 | Automatic retry      |
| Business error (invalid amount) | Sent directly to DLT |
| Repeated failures               | Routed to DLT        |

DLT allows:

* Debugging
* Auditing
* Manual replay

---

## Security Model

* Only **API Gateway is public**
* Internal services are isolated
* JWT validation centralized
* Rate limiting prevents abuse

```
Client -> API Gateway -> Internal Services
```

---

## Observability Architecture (OpenTelemetry)

All services are instrumented using the **OpenTelemetry Java Agent**.

### Why OpenTelemetry Collector?

The Otel Collector acts as:

* A **central ingestion point**
* A **decoupling layer** between services and backends
* A **single place for telemetry processing**

### Telemetry Flow

```
Spring Boot Services
   |
   | (OTLP: Metrics / Traces / Logs)
   ▼
OpenTelemetry Collector
   ├── Metrics -> Prometheus
   ├── Traces  -> Tempo
   └── Logs    -> Loki
```

### Benefits

* Centralized configuration
* Backend-agnostic
* Reduced application complexity
* Easy scaling and filtering

### Grafana
- Login: admin
- Password: admin

---

## Environment Requirements

To run this platform locally, you need the following environment:

### System Requirements

| Tool               | Minimum Version | Purpose                      |
| ------------------ | --------------- | ---------------------------- |
| **Docker**         | 24+             | Container runtime            |
| **Docker Compose** | v2+             | Orchestration                |
| **Java JDK**       | 21              | Local development (optional) |
| **Maven**          | 3.9+            | Build services (optional)    |
| **Git**            | Latest          | Clone repositories           |

> **Note:**
> Java and Maven are **not required** if you run everything via Docker Compose.

---

## Repository Structure

Each microservice is maintained as an **independent Git repository**, following real-world microservice best practices.

### Repositories List

| Component                   | Repository                                    |
| --------------------------- | --------------------------------------------- |
| **Config Server**           | `https://github.com/bahyoune/config_server`   |
| **Configuration Repo**      | `https://github.com/bahyoune/config_repo`     |
| **Eureka Discovery Server** | `https://github.com/bahyoune/eureka_server`   |
| **API Gateway**             | `https://github.com/bahyoune/api_gateway`     |
| **User Service**            | `https://github.com/bahyoune/user_service`    |
| **Order Service**           | `https://github.com/bahyoune/order_service`   |
| **Payment Service**         | `https://github.com/bahyoune/payment_service` |
| **Root Stack**     | `https://github.com/bahyoune/cloud_native_microservices_system`   |

---

## Docker Compose as the Single Entry Point

All services are orchestrated **from a single root Docker Compose file**.

### Root Project Structure

```
cloud_native_microservices_system/
│
├── docker-compose.yml   <-- Single entry point
│
├── [config-server] (https://github.com/bahyoune/config_server)/
├── [eureka-server] (https://github.com/bahyoune/eureka_server)/
├── [api-gateway] (https://github.com/bahyoune/api_gateway)/
├── [user-service] (https://github.com/bahyoune/user_service)/
├── [order-service] (https://github.com/bahyoune/order_service)/
├── [payment-service] (https://github.com/bahyoune/payment_service)/
│
├── observability/
│   ├── tempo.yml
│   ├── loki.yml
│   ├── otel-collector.yml
│   ├── prometheus.yml
│   └── grafana/
│       ├── datasource/
│       │   └── grafana-datasources.yml
│       │   
│       └── dashboards/
│           ├── spring-boot-observability2.json
│           └── grafana-datasources.yml
│           
│
└── README.md
```

---

## How Services Share the Same Docker Network

All containers:

* Run in **one Docker Compose file**
* Share the **same Docker network**
* Communicate using **service names** (not IPs)

### Example

```yaml
order-service -> http://order-service:8082
gateway -> http://api-gateway:8080
services -> http://otel-collector:4317
```

* No hardcoded IPs
* Works across environments
* Cloud-ready

---

## Configuration Flow

1. **Config Server** loads configs from `config-repo`
2. Services fetch configuration at startup
3. Eureka registers services
4. Gateway routes requests
5. Otel Collector collects telemetry

```
Config Repo -> Config Server -> Services
```

---

## How to Launch the System

### 1 Clone All Repositories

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

> Each service can also be cloned independently if needed.

---

### 2 Build Services (Optional)

If not using pre-built images:

```bash
mvn clean package -DskipTests
```

---

### 3 Build Docker

In all service built an docker image:

```bash
docker build --no-cache -t <name service>:1.0 .
```

---

### 4 Start the Platform

```bash
docker compose up -d --build
```

---

### 5 Verify Startup

```bash
docker compose ps
```

All services should be `healthy`.

---

## Service Access URLs

| Component     | URL                                            |
| ------------- | ---------------------------------------------- |
| API Gateway   | [http://localhost:8080](http://localhost:8080) |
| Grafana       | [http://localhost:3000](http://localhost:3000) |

---

## Why a Single Root Docker Compose?

* Simplified onboarding
* One-command startup
* Clear service dependencies
* Easy demo & testing
* Interview-friendly





