# 🚦 Rate Limiter API Service

A production-ready **Rate Limiting API** built with **Spring Boot** and **MySQL**, implementing the **Token Bucket Algorithm** to control request flow and protect backend services from abuse.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Token Bucket Algorithm](#token-bucket-algorithm)
- [Getting Started](#getting-started)
- [API Endpoints](#api-endpoints)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## 📖 Overview

The **Rate Limiter API Service** is designed to limit the number of API requests a client can make within a given time window. This prevents resource exhaustion, ensures fair usage, and protects services from DDoS-style traffic spikes.

This project demonstrates real-world backend engineering concepts including algorithm design, database persistence, REST API design, and Spring Boot best practices.

---

## ✨ Features

- ✅ Token Bucket Algorithm implementation
- ✅ Per-client rate limiting (tracked by API key or IP)
- ✅ Persistent token state using MySQL
- ✅ RESTful API with clean response structure
- ✅ Configurable bucket capacity and refill rate
- ✅ Proper HTTP status codes (`200 OK`, `429 Too Many Requests`)
- ✅ Global exception handling

---

## 🛠 Tech Stack

| Layer        | Technology              |
|-------------|-------------------------|
| Language     | Java 17                 |
| Framework    | Spring Boot 3.x         |
| Database     | MySQL                   |
| ORM          | Spring Data JPA / Hibernate |
| Build Tool   | Maven                   |
| API Style    | REST                    |

---

## 🏗 Architecture

```
Client Request
      │
      ▼
  REST Controller
      │
      ▼
  Rate Limiter Service
  (Token Bucket Logic)
      │
      ├── Tokens available? ──► Allow Request (200 OK)
      │
      └── No tokens? ──────────► Reject Request (429 Too Many Requests)
            │
            ▼
       MySQL Database
    (Persist Bucket State)
```

---

## 🪣 Token Bucket Algorithm

The **Token Bucket** algorithm works as follows:

1. Each client gets a "bucket" with a maximum capacity of tokens.
2. Tokens are added to the bucket at a fixed **refill rate** (e.g., 10 tokens/minute).
3. Each API request **consumes one token**.
4. If the bucket has tokens → request is **allowed**.
5. If the bucket is empty → request is **rejected** with `429 Too Many Requests`.
6. Tokens never exceed the **maximum capacity**.

This allows short bursts of traffic while enforcing an average rate limit over time.

---

## 🚀 Getting Started

### Prerequisites

- Java 17+
- Maven 3.8+
- MySQL 8.0+

### 1. Clone the Repository

```bash
git clone https://github.com/Altamas07/rate-limiter-api.git
cd rate-limiter-api
```

### 2. Configure MySQL Database

Create a database:

```sql
CREATE DATABASE rate_limiter_db;
```

### 3. Update `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/rate_limiter_db
spring.datasource.username=your_mysql_username
spring.datasource.password=your_mysql_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# Rate Limiter Config
rate.limiter.capacity=10
rate.limiter.refill-rate=10
rate.limiter.refill-interval-seconds=60
```

### 4. Build & Run

```bash
mvn clean install
mvn spring-boot:run
```

The server starts at: `http://localhost:8080`

---

## 📡 API Endpoints

### Check Rate Limit / Make a Request

```
POST /api/request
```

**Request Body:**
```json
{
  "clientId": "user_123"
}
```

**Response – Allowed (200 OK):**
```json
{
  "status": "ALLOWED",
  "message": "Request processed successfully.",
  "remainingTokens": 9
}
```

**Response – Rejected (429 Too Many Requests):**
```json
{
  "status": "REJECTED",
  "message": "Rate limit exceeded. Please try again later.",
  "remainingTokens": 0
}
```

---

### Get Client Bucket Status

```
GET /api/status/{clientId}
```

**Response (200 OK):**
```json
{
  "clientId": "user_123",
  "currentTokens": 7,
  "capacity": 10,
  "lastRefillTime": "2025-06-01T10:45:00"
}
```

---

## ⚙️ Configuration

| Property | Description | Default |
|---|---|---|
| `rate.limiter.capacity` | Max tokens per bucket | `10` |
| `rate.limiter.refill-rate` | Tokens added per interval | `10` |
| `rate.limiter.refill-interval-seconds` | Refill interval in seconds | `60` |

---

## 📁 Project Structure

```
rate-limiter-api/
│
├── src/
│   └── main/
│       ├── java/com/altamash/ratelimiter/
│       │   ├── controller/
│       │   │   └── RateLimiterController.java
│       │   ├── service/
│       │   │   └── RateLimiterService.java
│       │   ├── model/
│       │   │   └── TokenBucket.java
│       │   ├── repository/
│       │   │   └── TokenBucketRepository.java
│       │   └── RateLimiterApplication.java
│       │
│       └── resources/
│           └── application.properties
│
├── pom.xml
└── README.md
```

---

## 🔮 Future Improvements

- [ ] Add Redis support for distributed rate limiting
- [ ] Sliding Window Counter algorithm option
- [ ] Rate limiting by IP address
- [ ] Admin dashboard to monitor usage
- [ ] Docker support
- [ ] Unit & Integration tests (JUnit + Mockito)
- [ ] Swagger/OpenAPI documentation

---

## 👤 Author

**Altamash**  
BSc Information Technology | University of Mumbai  
Java Backend Developer

[![GitHub](https://img.shields.io/badge/GitHub-Altamas07-181717?style=flat&logo=github)](https://github.com/Altamas07)

---

> ⭐ If you found this project useful, consider giving it a star on GitHub!
