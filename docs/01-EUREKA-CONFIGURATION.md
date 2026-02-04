# Eureka Service Discovery Configuration Guide

## Table of Contents
1. [What is Eureka?](#what-is-eureka)
2. [Eureka Server Configuration](#eureka-server-configuration)
3. [Eureka Client Configuration](#eureka-client-configuration)
4. [Common Configuration Issues](#common-configuration-issues)
5. [Troubleshooting](#troubleshooting)

---

## What is Eureka?

**Netflix Eureka** is a **Service Discovery** tool that helps microservices find and communicate with each other. Think of it as a "phone book" for your microservices.

### Key Concepts:
- **Eureka Server**: Central registry maintaining a list of all available services
- **Eureka Client**: Services that register themselves and discover other services
- **Service Registration**: When a service starts, it tells Eureka "Hey, I'm here!"
- **Service Discovery**: When a service needs another service, it asks Eureka "Where is Service X?"

---

## Eureka Server Configuration

### 1. Dependencies (`build.gradle`)

```gradle
dependencies {
    implementation 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-server'
    implementation 'org.springframework.boot:spring-boot-starter-web'
}
```

### 2. Application Class

```java
@SpringBootApplication
@EnableEurekaServer  // 👈 This makes it a Eureka Server
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

### 3. Application Properties (`application.properties`)

```properties
spring.application.name=eureka-server
server.port=8761

# Server doesn't register itself
eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false

eureka.instance.hostname=localhost
```

### 4. Spring Cloud Version

**CRITICAL**: Must match Spring Boot version!

```gradle
ext {
    set('springCloudVersion', "2023.0.0")  // For Spring Boot 3.2.0
}
```

**Version Compatibility:**
- Spring Boot 3.2.0 → Spring Cloud 2023.0.0
- Spring Boot 3.3.x → Spring Cloud 2023.0.1
- **DO NOT USE**: Spring Boot 4.0.0 or Spring Cloud 2025.x (don't exist yet!)

---

## Eureka Client Configuration

### 1. Dependencies (`build.gradle`)

```gradle
dependencies {
    implementation 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-client'
    // ... other dependencies
}

dependencyManagement {
    imports {
        mavenBom "org.springframework.cloud:spring-cloud-dependencies:${springCloudVersion}"
    }
}
```

### 2. Application Class

```java
@SpringBootApplication
@EnableDiscoveryClient  // 👈 This enables Eureka client
public class ProductClientApplication {
    public static void main(String[] args) {
        SpringApplication.run(ProductClientApplication.class, args);
    }
}
```

### 3. Application Properties (`application.properties` or `application.yaml`)

```properties
spring.application.name=product-service  # Unique service name
server.port=8082

# Eureka Client Configuration
eureka.client.register-with-eureka=true
eureka.client.fetch-registry=true
eureka.client.service-url.defaultZone=http://localhost:8761/eureka/

eureka.instance.hostname=localhost
```

**YAML Format:**
```yaml
spring:
  application:
    name: auth-service
server:
  port: 8081

eureka:
  client:
    register-with-eureka: true
    fetch-registry: true
    service-url:
      defaultZone: http://localhost:8761/eureka/
  instance:
    hostname: localhost
```

---

## Common Configuration Issues

### ❌ Issue 1: Missing Dependency Management BOM

**Error:**
```
Could not find org.springframework.cloud:spring-cloud-starter-netflix-eureka-client:.
```

**Solution:**
Add `dependencyManagement` block with Spring Cloud BOM:

```gradle
dependencyManagement {
    imports {
        mavenBom "org.springframework.cloud:spring-cloud-dependencies:${springCloudVersion}"
    }
}
```

### ❌ Issue 2: Version Mismatch

**Error:**
- Build fails
- Classes not found
- Incompatible dependencies

**Solution:**
Ensure Spring Boot and Spring Cloud versions are compatible:
- Spring Boot 3.2.0 → Spring Cloud 2023.0.0
- Check [Spring Cloud Release Train](https://spring.io/projects/spring-cloud)

### ❌ Issue 3: Service Not Registering

**Symptoms:**
- Service doesn't appear in Eureka dashboard
- Other services can't find it

**Checklist:**
1. ✅ `@EnableDiscoveryClient` annotation present
2. ✅ `eureka.client.register-with-eureka=true`
3. ✅ `eureka.client.service-url.defaultZone` is correct
4. ✅ Eureka server is running
5. ✅ Service name is unique (`spring.application.name`)

### ❌ Issue 4: Service Name Case Sensitivity

**Problem:**
- Gateway route uses `lb://PRODUCT-SERVICE` (uppercase)
- Service name is `product-service` (lowercase)

**Solution:**
- Use lowercase consistently: `lb://product-service`
- Or enable `lower-case-service-id: true` in gateway

### ❌ Issue 5: Port Conflicts

**Error:**
```
Port 8080 already in use
```

**Solution:**
- Change `server.port` in `application.properties`
- Ensure each service has unique port

---

## Troubleshooting

### Service Not Appearing in Eureka Dashboard

1. **Check Eureka Server is Running:**
   ```bash
   curl http://localhost:8761
   ```

2. **Check Service Logs:**
   Look for:
   - "Registration status: 204" (success)
   - "Registration failed" (error)

3. **Verify Configuration:**
   ```bash
   # Check if service is trying to register
   grep -i "eureka" logs/application.log
   ```

### Service Can't Discover Other Services

1. **Check `fetch-registry`:**
   ```properties
   eureka.client.fetch-registry=true  # Must be true
   ```

2. **Verify Service Names:**
   - Service names must match exactly
   - Case-sensitive in some configurations

3. **Check Network:**
   - Services must be able to reach Eureka server
   - Firewall blocking ports?

### Common Error Messages

| Error | Cause | Solution |
|-------|-------|----------|
| `Connection refused` | Eureka server not running | Start Eureka server first |
| `Service not found` | Wrong service name | Check `spring.application.name` |
| `Could not resolve` | Missing BOM | Add `dependencyManagement` |
| `ClassNotFoundException` | Version mismatch | Update Spring Cloud version |

---

## Best Practices

1. **Start Eureka Server First**
   - Always start Eureka server before clients
   - Wait 10-30 seconds for registration

2. **Use Unique Service Names**
   - Each service must have unique `spring.application.name`
   - Use descriptive names: `product-service`, `auth-service`

3. **Consistent Ports**
   - Eureka Server: 8761 (standard)
   - Gateway: 8080 (common)
   - Services: 8081, 8082, etc.

4. **Health Checks**
   - Eureka uses health endpoints
   - Ensure `/actuator/health` is accessible

5. **Version Compatibility**
   - Always check Spring Boot ↔ Spring Cloud compatibility
   - Use same Spring Cloud version across all services

---

## Quick Reference

### Eureka Server Checklist
- [ ] `@EnableEurekaServer` annotation
- [ ] `spring-cloud-starter-netflix-eureka-server` dependency
- [ ] `register-with-eureka=false`
- [ ] `fetch-registry=false`
- [ ] Port 8761

### Eureka Client Checklist
- [ ] `@EnableDiscoveryClient` annotation
- [ ] `spring-cloud-starter-netflix-eureka-client` dependency
- [ ] `dependencyManagement` with Spring Cloud BOM
- [ ] `register-with-eureka=true`
- [ ] `fetch-registry=true`
- [ ] Correct `defaultZone` URL
- [ ] Unique `spring.application.name`
