# Eureka Server

Service Discovery and Registry for the E-Commerce Microservices system — the central hub where all microservices register themselves on startup and discover each other at runtime. Built as part of an industrial-level Spring Boot microservices portfolio project.

![Java](https://img.shields.io/badge/Java-17-orange) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.15-brightgreen) ![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2024.0.1-blue) ![License](https://img.shields.io/badge/License-MIT-lightgrey)

## 📖 Overview

`eureka-server` is the **first and most foundational** service in this e-commerce system. Every other microservice — api-gateway, user-service, product-service, order-service, and payment-service — registers itself here on startup and uses Eureka to discover other services at runtime.

Without Eureka, every service would need hardcoded URLs to communicate with others. With Eureka, services register by name and discover each other dynamically — no hardcoded IPs, no manual configuration, no broken links when a service restarts or moves.

> This service is part of a larger system. See the [main project README](https://github.com/zainmustafa205/ecommerce-microservices) for the full architecture and links to all repositories.

### Part of the E-Commerce Microservices Ecosystem

| Service | Responsibility | Port |
|---|---|---|
| **eureka-server** | **Service discovery/registry** | **8761** |
| api-gateway | Single entry point, routing, load balancing | 8080 |
| user-service | Authentication, JWT issuance, user management | 8081 |
| product-service | Product catalog, CRUD, filtering | 8082 |
| order-service | Orders, cart, calls product-service, user-service & payment-service via Feign | 8083 |
| payment-service | Simulated payment gateway flow | 8084 |

## 🏗️ Architecture & Design Decisions

Eureka Server is intentionally the simplest service in the system — it has no controller, no service layer, no repository, and no database. Its entire job is registration and discovery.

```
  user-service    ──┐
  product-service ──┤  register on startup
  order-service   ──┼─────────────────────▶  [ Eureka Server :8761 ]
  payment-service ──┤                                │
  api-gateway     ──┘                                │
                                                     │ discover by name
                          api-gateway ───────────────┘
                          order-service (via Feign)
```

Key design decisions and the reasoning behind them:

| Decision | Reasoning |
|---|---|
| **Built first, before any other service** | Every other service in the system depends on Eureka at startup. If Eureka is not running, services fail to register and `lb://` based routing in the gateway cannot resolve any service name. |
| **`register-with-eureka: false` and `fetch-registry: false`** | By default, Spring Cloud's Eureka client code runs inside the server itself and tries to register the server as a client of its own registry. Disabling both prevents this self-registration loop and the connection refused errors it produces at startup. |
| **No security on the dashboard (development)** | Adding Spring Security to protect the Eureka dashboard is a production concern. For a local development and portfolio environment, leaving the dashboard open keeps setup simple and lets all services register without credential configuration. |
| **Port 8761** | This is the Netflix/Spring Cloud industry convention for Eureka. Every Spring Cloud project uses this port by default — deviating from it requires extra configuration in every client service. |
| **`wait-time-in-ms-when-sync-empty: 0`** | By default Eureka waits up to 3 minutes on startup before it starts serving registry data, assuming peer Eureka nodes need time to sync. In a single-node development setup there are no peers — setting this to 0 eliminates the unnecessary wait and makes the dashboard available immediately. |

## 🛠️ Tech Stack

- Java 17
- Spring Boot 3.5.15
- Spring Cloud 2024.0.1 (Spring Cloud Netflix Eureka Server)
- Spring Boot Actuator
- Maven

## 📁 Project Structure

```
eureka-server/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── ecommerce/
│       │           └── eurekaserver/
│       │               └── EurekaServerApplication.java   # Entry point — @EnableEurekaServer
│       └── resources/
│           └── application.yml                            # All configuration lives here
├── .gitignore
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

> No controllers, services, repositories, or DTOs — Eureka Server is pure infrastructure. All behaviour is driven by the single `@EnableEurekaServer` annotation and `application.yml`.

## ⚙️ Setup & Installation

### Prerequisites

- Java 17+
- Maven 3.8+

No database, no environment variables, no external dependencies — this service is completely self-contained.

### 1. Clone the repository

```bash
git clone https://github.com/zainmustafa205/eureka-server.git
cd eureka-server
```

### 2. Run the application

```bash
mvn spring-boot:run
```

The server starts on port `8761` immediately — no waiting for databases or other services.

### 3. Verify it is running

Open your browser and go to:

```
http://localhost:8761
```

The Eureka dashboard will load. At this point, the **"Instances currently registered with Eureka"** table will be empty — services will appear here as you start them one by one.

### 4. Health check

```
GET http://localhost:8761/actuator/health
```

Expected response:

```json
{
  "status": "UP"
}
```

## 🖥️ Eureka Dashboard

The dashboard at `http://localhost:8761` gives a live view of the registry:

| Section | What it shows |
|---|---|
| **Instances currently registered** | Every running service — name, status (`UP`/`DOWN`), and instance ID |
| **General Info** | Total registered instances, renewal threshold, renewal rate |
| **Instance Info** | Eureka server's own metadata |

As you start other services in the system, they will appear here automatically. A healthy fully-running system looks like this:

```
APPLICATION          STATUS
─────────────────────────────────────────
API-GATEWAY          UP (1)
USER-SERVICE         UP (1)
PRODUCT-SERVICE      UP (1)
ORDER-SERVICE        UP (1)
PAYMENT-SERVICE      UP (1)
```

## 🔒 Configuration Notes

- **Start this service first** — always, every time. All other services in the system attempt to register with Eureka at startup. If Eureka is not running when they start, they will log connection errors (though Spring Cloud will keep retrying).
- **Do not add `spring-boot-starter-web`** — the Eureka Server auto-configuration provides its own embedded web server setup. Adding the standard web starter can cause conflicts.
- **`register-with-eureka` and `fetch-registry` must both be `false`** — these two settings prevent the server from trying to register itself as a client of its own registry. Leaving either as `true` produces connection refused errors in the logs at startup.
- **`wait-time-in-ms-when-sync-empty: 0`** is a development-only setting — in a production multi-node Eureka cluster, this should be left at the default (around 180000 ms) to allow peer nodes time to sync before serving traffic.

## 🗺️ Roadmap

- [ ] Add Spring Security to protect the Eureka dashboard with basic auth (production hardening)
- [ ] Configure peer-aware replication for a multi-node Eureka cluster (high availability)
- [ ] Add Dockerfile for containerized deployment
- [ ] Add docker-compose entry alongside other services

## 📄 License

This project is part of a personal portfolio and is available under the MIT License.

## 🔗 Related Repositories

- [api-gateway](https://github.com/zainmustafa205/api-gateway)
- [user-service](https://github.com/zainmustafa205/user-service)
- [product-service](https://github.com/zainmustafa205/product-service)
- [order-service](https://github.com/zainmustafa205/order-service)
- [payment-service](https://github.com/zainmustafa205/payment-service)
