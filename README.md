# Eureka Server

Service Discovery Server for E-Commerce Microservices Project.

## Overview
This service acts as the central registry where all microservices register themselves on startup. Other services (API Gateway, user-service, etc.) discover each other through Eureka instead of hardcoded URLs.

## Tech Stack
- Java 17
- Spring Boot 4.1.0
- Spring Cloud Netflix Eureka Server

## Port
Runs on port **8761**

## How to Run

```bash
./mvnw spring-boot:run
```

Access Eureka Dashboard at: `http://localhost:8761`

## Part of
**E-Commerce Microservices Project**
[View all services →](link-to-central-repo)