# Common Errors and Solutions

## Table of Contents
1. [Build Errors](#build-errors)
2. [Runtime Errors](#runtime-errors)
3. [Service Discovery Errors](#service-discovery-errors)
4. [Gateway Errors](#gateway-errors)
5. [Security Errors](#security-errors)
6. [CORS Errors](#cors-errors)

---

## Build Errors

### Error: Could not find org.springframework.cloud:spring-cloud-starter-netflix-eureka-client

**Error Message:**
```
Could not resolve all files for configuration ':compileClasspath'.
Could not find org.springframework.cloud:spring-cloud-starter-netflix-eureka-client:.
```

**Cause:**
Missing Spring Cloud dependency management BOM.

**Solution:**
Add `dependencyManagement` block:

```gradle
ext {
    set('springCloudVersion', "2023.0.0")
}

dependencyManagement {
    imports {
        mavenBom "org.springframework.cloud:spring-cloud-dependencies:${springCloudVersion}"
    }
}
```

---

### Error: Invalid Spring Boot Version

**Error Message:**
```
Could not find org.springframework.boot:spring-boot-starter-web:4.0.0
```

**Cause:**
Spring Boot 4.0.0 doesn't exist.

**Solution:**
Use valid version:
```gradle
id 'org.springframework.boot' version '3.2.0'  // ✅ Correct
id 'org.springframework.boot' version '4.0.0'  // ❌ Wrong
```

**Valid Versions:**
- Spring Boot 3.2.0, 3.2.1, 3.3.0, etc.
- Check [Spring Boot Releases](https://github.com/spring-projects/spring-boot/releases)

---

### Error: Version Mismatch

**Error Message:**
```
IncompatibleClassChangeError
NoSuchMethodError
```

**Cause:**
Spring Boot and Spring Cloud versions don't match.

**Solution:**
Use compatible versions:

| Spring Boot | Spring Cloud |
|-------------|--------------|
| 3.2.0 | 2023.0.0 |
| 3.3.0 | 2023.0.1 |

**Check Compatibility:**
- [Spring Cloud Release Train](https://spring.io/projects/spring-cloud)

---

### Error: Missing Dependency

**Error Message:**
```
ClassNotFoundException: WebClient
ClassNotFoundException: CorsWebFilter
```

**Cause:**
Missing required dependency.

**Solutions:**

**For WebClient:**
```gradle
implementation 'org.springframework.boot:spring-boot-starter-webflux'
```

**For Gateway CORS:**
```gradle
// Already included in spring-cloud-starter-gateway
```

**For JWT:**
```gradle
implementation 'io.jsonwebtoken:jjwt-api:0.12.6'
runtimeOnly 'io.jsonwebtoken:jjwt-impl:0.12.6'
runtimeOnly 'io.jsonwebtoken:jjwt-jackson:0.12.6'
```

---

## Runtime Errors

### Error: Port Already in Use

**Error Message:**
```
WebServerException: Unable to start embedded Tomcat
Port 8080 is already in use
```

**Cause:**
Another service is using the same port.

**Solution:**
1. Stop the conflicting service
2. Or change port in `application.properties`:
   ```properties
   server.port=8082
   ```

**Check Port Usage:**
```bash
# macOS/Linux
lsof -i :8080

# Windows
netstat -ano | findstr :8080
```

---

### Error: Service Not Starting

**Error Message:**
```
Application run failed
```

**Common Causes:**

1. **Missing Configuration:**
   - Check `application.properties` or `application.yaml`
   - Verify database connection
   - Check Eureka server URL

2. **Missing Bean:**
   - Check for `@Component`, `@Service`, `@Repository` annotations
   - Verify dependencies are injected

3. **Database Connection:**
   ```
   Could not connect to database
   ```
   - Verify database is running
   - Check connection URL, username, password

---

## Service Discovery Errors

### Error: Service Not Registering with Eureka

**Symptoms:**
- Service doesn't appear in Eureka dashboard
- Other services can't find it

**Checklist:**

1. **Verify Annotation:**
   ```java
   @SpringBootApplication
   @EnableDiscoveryClient  // ✅ Must be present
   public class ProductClientApplication { }
   ```

2. **Check Configuration:**
   ```properties
   eureka.client.register-with-eureka=true  # ✅ Must be true
   eureka.client.service-url.defaultZone=http://localhost:8761/eureka/
   ```

3. **Verify Eureka Server:**
   - Is Eureka server running?
   - Can you access `http://localhost:8761`?

4. **Check Service Name:**
   ```properties
   spring.application.name=product-service  # ✅ Must be unique
   ```

5. **Wait for Registration:**
   - Services take 10-30 seconds to register
   - Check logs for registration status

---

### Error: Service Not Found

**Error Message:**
```
503 Service Unavailable
Unable to find instance for product-service
```

**Causes:**

1. **Service Not Registered:**
   - Check Eureka dashboard
   - Verify service is running

2. **Wrong Service Name:**
   ```yaml
   # Gateway route
   uri: lb://product-service  # ✅ Matches spring.application.name
   
   # Service config
   spring.application.name=product-service  # ✅ Must match
   ```

3. **Case Sensitivity:**
   ```yaml
   # Enable lowercase conversion
   spring:
     cloud:
       gateway:
         discovery:
           locator:
             lower-case-service-id: true
   ```

**Solution:**
1. Check Eureka dashboard: `http://localhost:8761`
2. Verify service name matches exactly
3. Ensure service is running and registered

---

### Error: Connection Refused to Eureka

**Error Message:**
```
Connection refused: connect
Failed to connect to Eureka server
```

**Cause:**
Eureka server is not running or unreachable.

**Solution:**
1. Start Eureka server first
2. Verify URL: `http://localhost:8761/eureka/`
3. Check firewall/network settings
4. Verify Eureka server port (default: 8761)

---

## Gateway Errors

### Error: Route Not Found (404)

**Error Message:**
```
404 Not Found
```

**Causes:**

1. **Path Doesn't Match:**
   ```yaml
   # Request: /api/products/123
   predicates:
     - Path=/api/products/**  # ✅ Matches
     - Path=/products/**       # ❌ Doesn't match
   ```

2. **Route Order:**
   - More specific routes should come first
   - First matching route is used

3. **Service Not Found:**
   - Check if service is registered in Eureka
   - Verify service name in route

**Solution:**
1. Check path pattern matches request
2. Verify route order
3. Check Eureka dashboard for service

---

### Error: Service Unavailable (503)

**Error Message:**
```
503 Service Unavailable
Unable to find instance for service-name
```

**Causes:**

1. Service not registered in Eureka
2. Service is down
3. Wrong service name

**Solution:**
1. Check Eureka dashboard
2. Verify service is running
3. Check service name matches

---

### Error: Gateway Not Starting

**Error Message:**
```
Failed to start application
```

**Common Causes:**

1. **Missing Reactive Configuration:**
   ```yaml
   spring:
     main:
       web-application-type: reactive  # ✅ Required for Gateway
   ```

2. **Conflicting Dependencies:**
   ```gradle
   // ❌ Don't use both
   implementation 'spring-boot-starter-web'
   implementation 'spring-cloud-starter-gateway'
   
   // ✅ Use only Gateway
   implementation 'spring-cloud-starter-gateway'
   ```

3. **Port Conflict:**
   - Change port or stop conflicting service

---

### Error: Rewrite Path Not Working

**Problem:**
- Request: `/api/products/123`
- Expected: Forward to `/123`
- Actual: Forward to `/api/products/123`

**Cause:**
Incorrect regex pattern.

**Solution:**
```yaml
# ✅ Correct - captures segment
filters:
  - RewritePath=/api/products/(?<segment>.*), /${segment}

# ❌ Wrong - no capture group
filters:
  - RewritePath=/api/products/**, /**
```

**Test Pattern:**
- `/api/products/123` → captures `123` → rewrites to `/123`
- Use named capture groups: `(?<segment>.*)`

---

## Security Errors

### Error: Unauthorized (401)

**Error Message:**
```
401 Unauthorized
JWT token required
```

**Causes:**

1. **Missing Token:**
   - Request doesn't include `Authorization: Bearer <token>`

2. **Invalid Token:**
   - Token expired
   - Token signature invalid
   - Wrong secret key

3. **Token Format:**
   ```
   Authorization: Bearer <token>  # ✅ Correct
   Authorization: <token>         # ❌ Wrong
   ```

**Solution:**
1. Get token from auth-service: `/api/auth/login`
2. Include in request header: `Authorization: Bearer <token>`
3. Verify token hasn't expired
4. Check secret key matches between services

---

### Error: JWT Validation Failed

**Error Message:**
```
JWT signature does not match
Token expired
```

**Causes:**

1. **Secret Key Mismatch:**
   - Auth-service and product-service must use same secret
   - Check `JwtService.SECRET` in both services

2. **Token Expired:**
   - Default: 5 hours
   - Get new token from auth-service

3. **Token Format:**
   - Ensure token is valid JWT format
   - Check token hasn't been modified

**Solution:**
1. Use same secret key in all services
2. Check token expiration time
3. Verify token format

---

### Error: Security Filter Not Working

**Problem:**
- Security config exists but endpoints are still accessible without token

**Causes:**

1. **Filter Not Added:**
   ```java
   .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
   ```

2. **Wrong Path Pattern:**
   ```java
   .requestMatchers("/api/products/**").authenticated()  // ✅ Correct
   .requestMatchers("api/products/**").authenticated()   // ⚠️ May not match
   ```

3. **PermitAll Override:**
   - More specific rules should come first
   - `permitAll()` overrides `authenticated()` if comes after

**Solution:**
1. Verify filter is added to SecurityFilterChain
2. Check path patterns match exactly
3. Order security rules correctly

---

## CORS Errors

### Error: CORS Policy Blocked

**Error Message:**
```
Access to fetch at 'http://localhost:8080/api/products' from origin 'http://localhost:3000' 
has been blocked by CORS policy
```

**Causes:**

1. **Missing CORS Configuration:**
   - Gateway needs CORS config
   - Services need CORS config

2. **Wrong CORS Method:**
   ```java
   // Gateway (reactive)
   CorsWebFilter  // ✅ Correct
   
   // Service (MVC)
   CorsConfigurationSource  // ✅ Correct
   WebMvcConfigurer  // ✅ Also works
   ```

3. **Credentials with Wildcard:**
   ```java
   // ❌ Wrong - can't use * with credentials
   corsConfig.setAllowedOrigins(Arrays.asList("*"));
   corsConfig.setAllowCredentials(true);
   
   // ✅ Correct - use patterns
   corsConfig.setAllowedOriginPatterns(Arrays.asList("*"));
   corsConfig.setAllowCredentials(true);
   ```

**Solution:**
1. Add CORS configuration to gateway
2. Add CORS configuration to services
3. Use `setAllowedOriginPatterns()` with credentials

---

### Error: Preflight Request Failed

**Error Message:**
```
OPTIONS request failed
```

**Cause:**
CORS preflight (OPTIONS) request not handled.

**Solution:**
Ensure CORS config allows OPTIONS method:
```java
corsConfig.setAllowedMethods(Arrays.asList(
    "GET", "POST", "PUT", "DELETE", "OPTIONS", "PATCH"
));
```

---

## Quick Troubleshooting Checklist

### Service Not Working?

- [ ] Service is running
- [ ] Port is correct
- [ ] Database is accessible
- [ ] Configuration is correct
- [ ] Dependencies are correct
- [ ] No compilation errors

### Service Not in Eureka?

- [ ] `@EnableDiscoveryClient` present
- [ ] `register-with-eureka=true`
- [ ] Eureka server URL correct
- [ ] Eureka server is running
- [ ] Service name is unique
- [ ] Wait 10-30 seconds

### Gateway Not Routing?

- [ ] Route configuration correct
- [ ] Service is in Eureka
- [ ] Service name matches
- [ ] Path predicate matches
- [ ] Rewrite path correct
- [ ] `lb://` protocol used

### Authentication Failing?

- [ ] Token in Authorization header
- [ ] Token format: `Bearer <token>`
- [ ] Token not expired
- [ ] Secret key matches
- [ ] Security filter configured
- [ ] Path requires authentication

### CORS Errors?

- [ ] CORS config in gateway
- [ ] CORS config in services
- [ ] OPTIONS method allowed
- [ ] Credentials configured correctly
- [ ] Origin patterns correct

---

## Getting Help

### Check Logs

```bash
# Application logs
tail -f logs/application.log

# Look for errors
grep -i error logs/application.log

# Check Eureka registration
grep -i eureka logs/application.log
```

### Verify Configuration

```bash
# Check Eureka dashboard
curl http://localhost:8761

# Check service health
curl http://localhost:8081/actuator/health

# Check gateway routes
curl http://localhost:8080/actuator/gateway/routes
```

### Common Debug Steps

1. **Start Services in Order:**
   - Eureka Server
   - Auth Service
   - Product Service
   - Gateway

2. **Wait Between Starts:**
   - Give services 10-30 seconds to register

3. **Check Eureka Dashboard:**
   - Verify all services appear

4. **Test Direct Access:**
   - Test services directly before testing through gateway

5. **Check Logs:**
   - Look for error messages
   - Check registration status
