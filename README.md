# IoT Equipment Maintenance System

A cloud-native microservices architecture for managing IoT device maintenance tickets and equipment lifecycle.

## System Architecture

```
Client (Postman/Facilities Manager)
           ↓
    API Gateway (8080)
    ↙              ↘
Maintenance      Device Registry
Ticket Service   Service (8082)
  (8081)              ↓
    ↓             Device DB
Maintenance DB
```

### Core Services

| Service | Port | Description | Tech Stack |
|---------|------|-------------|------------|
| **API Gateway** | 8080 | Single entry point, routes requests | Spring Cloud Gateway |
| **Maintenance Ticket Service** | 8081 | Manages maintenance tickets, queries device info | Spring Data JPA, OpenFeign, Resilience4j, PostgreSQL |
| **Device Registry Service** | 8082 | CRUD operations for IoT devices | Spring Data JPA, PostgreSQL |
| **Service Discovery** | 8761 | Service registration and discovery | Eureka Server |
| **Config Server** | 8888 | Centralized configuration management | Spring Cloud Config |

### Key Features

- **Service-to-Service Communication**: Maintenance Service calls Device Service via OpenFeign
- **Resilience Patterns**: Circuit Breaker, Retry, Timeout using Resilience4j
- **Service Discovery**: Dynamic service registration with Eureka
- **API Gateway**: Unified routing to `/api/tickets` and `/api/devices`
- **Database per Service**: PostgreSQL for each business service

### Technology Stack

- Java 17
- Spring Boot 3.2.2
- Spring Cloud 2023.0.0
- PostgreSQL 16
- Maven (Monorepo)
- Docker
- Jenkins

## Access URLs

- Eureka Dashboard: http://localhost:8761
- API Gateway: http://localhost:8080
- Devices API: http://localhost:8080/api/devices
- Tickets API: http://localhost:8080/api/tickets

## Last Updated: 2 February 2026
