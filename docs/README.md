# Eureka Spring Discovery - Complete Documentation

## 📚 Documentation Index

This documentation covers everything you need to know about setting up and using Eureka Service Discovery with Spring Cloud Gateway and REST clients.

### Documentation Files

1. **[Eureka Configuration](./01-EUREKA-CONFIGURATION.md)**
   - Eureka Server setup
   - Eureka Client configuration
   - Common configuration issues
   - Troubleshooting guide

2. **[Spring Cloud Gateway](./02-SPRING-CLOUD-GATEWAY.md)**
   - Gateway setup and configuration
   - Route configuration
   - Service discovery integration
   - CORS configuration
   - Common gateway issues

3. **[REST Client Guide](./03-REST-CLIENT-GUIDE.md)**
   - WebClient configuration
   - RestTemplate usage
   - Service-to-service communication
   - Eureka integration
   - Best practices

4. **[Common Errors and Solutions](./04-COMMON-ERRORS-AND-SOLUTIONS.md)**
   - Build errors
   - Runtime errors
   - Service discovery errors
   - Gateway errors
   - Security errors
   - CORS errors

---

## 🏗️ Architecture Overview

```
┌─────────────────┐
│  Eureka Server  │  Port 8761
│  (Discovery)    │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌────────┐ ┌────────┐
│ Auth   │ │Product │  Services register with Eureka
│Service │ │Service │
│:8081   │ │:8082   │
└────┬───┘ └───┬────┘
     │         │
     └────┬────┘
          │
          ▼
    ┌──────────┐
    │ Gateway  │  Port 8080
    │          │  Routes requests to services
    └────┬─────┘
         │
         ▼
    ┌──────────┐
    │  Client  │  Browser/Frontend
    └──────────┘
```

---

## 🚀 Quick Start Guide

### 1. Start Eureka Server

```bash
cd spring-discovery
./gradlew bootRun
```

**Verify:**
- Open `http://localhost:8761`
- Should see Eureka dashboard

### 2. Start Auth Service

```bash
cd basic-jwt-token-auth
./gradlew bootRun
```

**Verify:**
- Check Eureka dashboard for `AUTH-SERVICE`
- Service runs on port 8081

### 3. Start Product Service

```bash
cd spring-discovery-client
./gradlew bootRun
```

**Verify:**
- Check Eureka dashboard for `PRODUCT-SERVICE`
- Service runs on port 8082

### 4. Start Gateway

```bash
cd spring-discovery-getway
./gradlew bootRun
```

**Verify:**
- Check Eureka dashboard for `API-GATEWAY`
- Gateway runs on port 8080

---

## 📋 Service Overview

### Services in This Project

| Service | Port | Purpose | Main Class |
|---------|------|---------|------------|
| **Eureka Server** | 8761 | Service discovery registry | `EurekaServerApplication` |
| **Auth Service** | 8081 | JWT authentication | `AuthClientApplication` |
| **Product Service** | 8082 | Product management | `ProductClientApplication` |
| **API Gateway** | 8080 | Single entry point | `GatewayApplication` |

---

## 🔑 Key Concepts

### Service Discovery

- **Eureka Server**: Central registry of all services
- **Eureka Client**: Services that register and discover
- **Service Name**: Unique identifier (`spring.application.name`)

### Gateway Routing

- **Route**: Maps external path to service
- **Predicate**: When to match route
- **Filter**: Transform request/response
- **Load Balancer**: `lb://` protocol for service discovery

### Authentication

- **JWT Tokens**: Issued by auth-service
- **Token Validation**: All services validate tokens
- **Bearer Token**: `Authorization: Bearer <token>`

---

## 🛠️ Common Tasks

### Register a New Service

1. Add Eureka client dependency
2. Add `@EnableDiscoveryClient`
3. Configure `application.properties`:
   ```properties
   spring.application.name=my-service
   eureka.client.service-url.defaultZone=http://localhost:8761/eureka/
   ```

### Add Gateway Route

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: my-service
          uri: lb://my-service
          predicates:
            - Path=/api/my-service/**
          filters:
            - RewritePath=/api/my-service/(?<segment>.*), /${segment}
```

### Call Service from Another Service

```java
@Service
@RequiredArgsConstructor
public class MyService {
    private final WebClient.Builder webClientBuilder;
    
    public Mono<Response> callOtherService() {
        WebClient webClient = webClientBuilder.build();
        return webClient.get()
            .uri("http://other-service/api/endpoint")
            .retrieve()
            .bodyToMono(Response.class);
    }
}
```

---

## ⚠️ Important Notes

### Version Compatibility

- **Spring Boot**: 3.2.0
- **Spring Cloud**: 2023.0.0
- **Java**: 21

**DO NOT USE:**
- Spring Boot 4.0.0 (doesn't exist)
- Spring Cloud 2025.x (doesn't exist)

### Service Startup Order

1. **Eureka Server** (must start first)
2. **Auth Service**
3. **Product Service**
4. **Gateway** (start last)

### Service Names

- Must be unique
- Use lowercase: `product-service`, `auth-service`
- Match exactly in gateway routes

### Security

- All product endpoints require JWT
- Auth endpoints are public (for login/register)
- Swagger/API docs are public

---

## 📖 Additional Resources

- [Spring Cloud Documentation](https://spring.io/projects/spring-cloud)
- [Spring Cloud Gateway Reference](https://docs.spring.io/spring-cloud-gateway/reference/)
- [Netflix Eureka Documentation](https://github.com/Netflix/eureka)

---

## 🐛 Troubleshooting

If you encounter issues:

1. Check the [Common Errors Guide](./04-COMMON-ERRORS-AND-SOLUTIONS.md)
2. Verify all services are running
3. Check Eureka dashboard
4. Review service logs
5. Verify configuration files

---

## 📝 Project Structure

```
Eureka Discovery/
├── spring-discovery/              # Eureka Server
│   └── EurekaServerApplication
├── basic-jwt-token-auth/          # Auth Service
│   └── AuthClientApplication
├── spring-discovery-client/        # Product Service
│   └── ProductClientApplication
├── spring-discovery-getway/        # API Gateway
│   └── GatewayApplication
└── docs/                          # Documentation
    ├── README.md
    ├── 01-EUREKA-CONFIGURATION.md
    ├── 02-SPRING-CLOUD-GATEWAY.md
    ├── 03-REST-CLIENT-GUIDE.md
    └── 04-COMMON-ERRORS-AND-SOLUTIONS.md
```

---

## ✅ Checklist

### Before Starting Services

- [ ] Eureka server configuration correct
- [ ] All services have unique names
- [ ] All services have correct ports
- [ ] Database is running (if needed)
- [ ] Dependencies are correct

### After Starting Services

- [ ] Eureka dashboard shows all services
- [ ] Services can access each other
- [ ] Gateway routes work correctly
- [ ] Authentication works
- [ ] CORS is configured

---

**Happy Coding! 🚀**
