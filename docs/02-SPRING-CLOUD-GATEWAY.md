# Spring Cloud Gateway Configuration Guide

## Table of Contents
1. [What is Spring Cloud Gateway?](#what-is-spring-cloud-gateway)
2. [Gateway Configuration](#gateway-configuration)
3. [Route Configuration](#route-configuration)
4. [Service Discovery Integration](#service-discovery-integration)
5. [Common Gateway Issues](#common-gateway-issues)
6. [CORS Configuration](#cors-configuration)
7. [Troubleshooting](#troubleshooting)

---

## What is Spring Cloud Gateway?

**Spring Cloud Gateway** is a gateway service that provides:
- **Single Entry Point**: All requests go through gateway
- **Service Discovery**: Automatically routes to services via Eureka
- **Load Balancing**: Distributes requests across service instances
- **Cross-Cutting Concerns**: CORS, authentication, rate limiting

### Architecture:
```
Client → Gateway (8080) → Eureka → Service (8081/8082)
```

---

## Gateway Configuration

### 1. Dependencies (`build.gradle`)

```gradle
dependencies {
    implementation 'org.springframework.cloud:spring-cloud-starter-gateway'
    implementation 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-client'
}
```

### 2. Application Class

```java
@SpringBootApplication
@EnableDiscoveryClient  // Enables Eureka integration
public class GatewayApplication {
    public static void main(String[] args) {
        SpringApplication.run(GatewayApplication.class, args);
    }
}
```

### 3. Application Configuration (`application.yml`)

```yaml
server:
  port: 8080

spring:
  application:
    name: api-gateway
  cloud:
    gateway:
      discovery:
        locator:
          enabled: true  # Auto-create routes from Eureka
          lower-case-service-id: true  # Use lowercase service names
      routes:
        - id: product-service
          uri: lb://product-service  # lb = load balancer
          predicates:
            - Path=/api/products/**
          filters:
            - RewritePath=/api/products/(?<segment>.*), /${segment}
  main:
    web-application-type: reactive  # Required for Gateway

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
    fetch-registry: true
    register-with-eureka: true  # Gateway can register too
```

---

## Route Configuration

### Basic Route Structure

```yaml
routes:
  - id: route-name           # Unique route identifier
    uri: lb://service-name   # Service name from Eureka
    predicates:              # When to match this route
      - Path=/api/path/**
    filters:                 # Transformations
      - RewritePath=/api/path/(?<segment>.*), /${segment}
```

### Route Predicates

**Path Predicate:**
```yaml
predicates:
  - Path=/api/products/**
```

**Multiple Predicates:**
```yaml
predicates:
  - Path=/api/products/**
  - Method=GET,POST
  - Header=X-Request-Id, \d+
```

### Route Filters

**Rewrite Path:**
```yaml
filters:
  # Remove /api/products prefix
  - RewritePath=/api/products/(?<segment>.*), /${segment}
  
  # Add prefix
  - RewritePath=/api/products/(?<segment>.*), /api/v1/products/${segment}
```

**Add Request Header:**
```yaml
filters:
  - AddRequestHeader=X-Gateway-Request, true
```

**Strip Prefix:**
```yaml
filters:
  - StripPrefix=2  # Remove first 2 path segments
```

---

## Service Discovery Integration

### Using `lb://` Protocol

The `lb://` prefix enables:
- **Service Discovery**: Looks up service in Eureka
- **Load Balancing**: Distributes requests across instances

```yaml
uri: lb://product-service  # ✅ Correct
uri: http://product-service  # ❌ Wrong - bypasses Eureka
```

### Service Name Matching

**Important**: Service name must match `spring.application.name` exactly!

```yaml
# Service configuration
spring.application.name=product-service

# Gateway route
uri: lb://product-service  # ✅ Matches
uri: lb://PRODUCT-SERVICE  # ⚠️ May not work (case-sensitive)
```

**Solution**: Use `lower-case-service-id: true`

```yaml
spring:
  cloud:
    gateway:
      discovery:
        locator:
          lower-case-service-id: true
```

---

## Common Gateway Issues

### ❌ Issue 1: Service Not Found (503 Service Unavailable)

**Error:**
```
503 Service Unavailable
Unable to find instance for product-service
```

**Causes:**
1. Service not registered in Eureka
2. Wrong service name in route
3. Service is down

**Solutions:**
1. Check Eureka dashboard: `http://localhost:8761`
2. Verify service name matches exactly
3. Ensure service is running and registered

### ❌ Issue 2: Route Not Matching

**Error:**
```
404 Not Found
```

**Causes:**
1. Path predicate doesn't match
2. Route order matters (first match wins)
3. Rewrite path incorrect

**Solutions:**
1. Check path pattern: `/api/products/**` matches `/api/products/123`
2. Put more specific routes first
3. Verify rewrite path regex

### ❌ Issue 3: CORS Errors

**Error:**
```
Failed to fetch
CORS policy blocked
```

**Solution:**
Add CORS configuration (see CORS Configuration section)

### ❌ Issue 4: Rewrite Path Not Working

**Problem:**
- Request: `/api/products/123`
- Expected: Forward to `/123`
- Actual: Forward to `/api/products/123`

**Solution:**
Check regex pattern:
```yaml
# Correct
- RewritePath=/api/products/(?<segment>.*), /${segment}

# Wrong - missing capture group
- RewritePath=/api/products/**, /**
```

### ❌ Issue 5: Gateway Not Starting

**Error:**
```
Failed to start application
```

**Causes:**
1. Missing `web-application-type: reactive`
2. Conflicting dependencies (WebMVC + Gateway)
3. Port already in use

**Solutions:**
1. Add to `application.yml`:
   ```yaml
   spring:
     main:
       web-application-type: reactive
   ```
2. Remove `spring-boot-starter-web` if using Gateway
3. Change port or stop conflicting service

---

## CORS Configuration

### Why CORS is Needed

Browsers enforce CORS policy. Gateway must handle CORS for browser requests.

### Gateway CORS Configuration

**Create `CorsConfig.java`:**

```java
@Configuration
public class CorsConfig {
    @Bean
    public CorsWebFilter corsWebFilter() {
        CorsConfiguration corsConfig = new CorsConfiguration();
        
        // Allow all origins (restrict in production)
        corsConfig.setAllowedOriginPatterns(Arrays.asList("*"));
        
        // Allow all methods
        corsConfig.setAllowedMethods(Arrays.asList(
            "GET", "POST", "PUT", "DELETE", "OPTIONS", "PATCH"
        ));
        
        // Allow all headers
        corsConfig.setAllowedHeaders(Arrays.asList("*"));
        
        // Allow credentials
        corsConfig.setAllowCredentials(true);
        
        // Apply to all paths
        UrlBasedCorsConfigurationSource source = 
            new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", corsConfig);
        
        return new CorsWebFilter(source);
    }
}
```

**Important Notes:**
- Use `setAllowedOriginPatterns()` not `setAllowedOrigins()` with `allowCredentials(true)`
- Gateway CORS applies to all routes
- Downstream services should also have CORS configured

---

## Path Rewriting Examples

### Example 1: Remove Prefix

**Request:** `/api/products/123`  
**Forward to:** `/123`

```yaml
filters:
  - RewritePath=/api/products/(?<segment>.*), /${segment}
```

### Example 2: Add Prefix

**Request:** `/api/auth/login`  
**Forward to:** `/api/v1/auths/login`

```yaml
filters:
  - RewritePath=/api/auth/(?<segment>.*), /api/v1/auths/${segment}
```

### Example 3: Special Case for API Docs

**Request:** `/api/auth/v3/api-docs`  
**Forward to:** `/v3/api-docs` (no prefix)

```yaml
filters:
  # Special handling for API docs
  - RewritePath=/api/auth/v3/api-docs(.*), /v3/api-docs$1
  # Other paths
  - RewritePath=/api/auth/(?<segment>.*), /api/v1/auths/${segment}
```

**Order Matters!** More specific routes should come first.

---

## Troubleshooting

### Check Gateway Routes

**Via Actuator:**
```bash
curl http://localhost:8080/actuator/gateway/routes
```

**Via Info Endpoint:**
```bash
curl http://localhost:8080/
```

### Verify Service Discovery

1. Check Eureka dashboard
2. Verify service is registered
3. Check service name matches route

### Debug Route Matching

Enable logging:
```yaml
logging:
  level:
    org.springframework.cloud.gateway: DEBUG
```

### Common Error Codes

| Code | Meaning | Solution |
|------|---------|----------|
| 404 | Route not found | Check path predicate |
| 503 | Service unavailable | Service not in Eureka |
| 500 | Gateway error | Check gateway logs |
| CORS | CORS blocked | Add CORS configuration |

---

## Best Practices

1. **Use Descriptive Route IDs**
   ```yaml
   - id: product-service  # ✅ Good
   - id: route1  # ❌ Bad
   ```

2. **Consistent Path Patterns**
   - Use `/api/service-name/**` pattern
   - Makes routing predictable

3. **Handle CORS at Gateway**
   - Single point of CORS configuration
   - Consistent across all services

4. **Test Routes Individually**
   - Test each route separately
   - Verify rewrite paths work

5. **Monitor Gateway Logs**
   - Watch for 503 errors
   - Monitor route matching

6. **Use Load Balancer (`lb://`)**
   - Always use `lb://` for service discovery
   - Enables automatic load balancing

---

## Quick Reference

### Gateway Checklist
- [ ] `spring-cloud-starter-gateway` dependency
- [ ] `@EnableDiscoveryClient` annotation
- [ ] `web-application-type: reactive`
- [ ] Eureka client configuration
- [ ] Route definitions with `lb://` protocol
- [ ] CORS configuration
- [ ] Port 8080 (or unique port)

### Route Checklist
- [ ] Unique route `id`
- [ ] Correct `uri` with `lb://` prefix
- [ ] Path predicate matches request pattern
- [ ] Rewrite path correct (if needed)
- [ ] Service name matches Eureka registration
