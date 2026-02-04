# REST Client Guide - WebClient & RestTemplate

## Table of Contents
1. [Overview](#overview)
2. [WebClient Configuration](#webclient-configuration)
3. [Using WebClient with Eureka](#using-webclient-with-eureka)
4. [RestTemplate Configuration](#resttemplate-configuration)
5. [Common Issues](#common-issues)
6. [Best Practices](#best-practices)
7. [Examples](#examples)

---

## Overview

After removing OpenFeign, you can use standard REST clients for service-to-service communication:

- **WebClient** (Reactive, Non-blocking) - ✅ Recommended
- **RestTemplate** (Synchronous, Blocking) - ⚠️ Deprecated but still works

### Comparison

| Feature | WebClient | RestTemplate |
|---------|-----------|--------------|
| **Type** | Reactive (Non-blocking) | Synchronous (Blocking) |
| **Eureka Integration** | ✅ With `@LoadBalanced` | ✅ With `@LoadBalanced` |
| **Performance** | Better for high concurrency | Good for simple cases |
| **Spring Boot 3** | ✅ Recommended | ⚠️ Deprecated |
| **Learning Curve** | Medium | Easy |

---

## WebClient Configuration

### 1. Dependencies (`build.gradle`)

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-webflux'
    // WebClient is included in webflux
}
```

### 2. Configuration Class

**Create `WebClientConfig.java`:**

```java
@Configuration
public class WebClientConfig {
    
    @Bean
    @LoadBalanced  // 👈 Enables Eureka service discovery
    public WebClient.Builder webClientBuilder() {
        return WebClient.builder();
    }
}
```

**Key Points:**
- `@LoadBalanced` enables service discovery
- Returns `WebClient.Builder` (not `WebClient`)
- Build `WebClient` instance in your service

---

## Using WebClient with Eureka

### Basic Usage

**Inject `WebClient.Builder`:**

```java
@Service
@RequiredArgsConstructor
public class MyService {
    private final WebClient.Builder webClientBuilder;
    
    public Mono<Map<String, Object>> callAuthService() {
        WebClient webClient = webClientBuilder.build();
        
        return webClient.get()
            .uri("http://auth-service/api/v1/auths/...")
            .retrieve()
            .bodyToMono(Map.class);
    }
}
```

### Service Discovery

**Use Service Name:**
```java
// ✅ Correct - Uses Eureka service discovery
.uri("http://auth-service/api/v1/auths/login")

// ❌ Wrong - Direct URL bypasses Eureka
.uri("http://localhost:8081/api/v1/auths/login")
```

**How It Works:**
1. WebClient sees `http://auth-service/...`
2. `@LoadBalanced` intercepts the request
3. Looks up `auth-service` in Eureka registry
4. Gets actual URL(s) of the service
5. Load balances if multiple instances exist
6. Makes HTTP call

---

## Common WebClient Patterns

### GET Request

```java
public Mono<Product> getProduct(Long id) {
    WebClient webClient = webClientBuilder.build();
    
    return webClient.get()
        .uri("http://product-service/api/products/{id}", id)
        .retrieve()
        .bodyToMono(Product.class)
        .doOnError(error -> log.error("Error: {}", error.getMessage()));
}
```

### POST Request

```java
public Mono<Map<String, Object>> login(String email, String password) {
    WebClient webClient = webClientBuilder.build();
    
    Map<String, String> body = Map.of(
        "email", email,
        "password", password
    );
    
    return webClient.post()
        .uri("http://auth-service/api/v1/auths/login")
        .bodyValue(body)
        .retrieve()
        .bodyToMono(new ParameterizedTypeReference<Map<String, Object>>() {});
}
```

### With Headers

```java
public Mono<Map<String, Object>> getOrder(Long orderId, String token) {
    WebClient webClient = webClientBuilder.build();
    
    return webClient.get()
        .uri("http://order-service/api/orders/{id}", orderId)
        .header("Authorization", "Bearer " + token)
        .retrieve()
        .bodyToMono(new ParameterizedTypeReference<Map<String, Object>>() {});
}
```

### Error Handling

```java
public Mono<Product> getProductSafe(Long id) {
    WebClient webClient = webClientBuilder.build();
    
    return webClient.get()
        .uri("http://product-service/api/products/{id}", id)
        .retrieve()
        .onStatus(
            status -> status.is4xxClientError() || status.is5xxServerError(),
            response -> Mono.error(new RuntimeException("Service error"))
        )
        .bodyToMono(Product.class)
        .onErrorResume(error -> {
            log.error("Failed to fetch product: {}", error.getMessage());
            return Mono.empty();  // Return empty on error
        });
}
```

### Blocking Call (if needed)

```java
// Convert reactive to blocking
Mono<Product> productMono = getProduct(1L);
Product product = productMono.block();  // Blocks until result

// With timeout
Product product = productMono.block(Duration.ofSeconds(5));
```

---

## RestTemplate Configuration

### 1. Dependencies

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    // RestTemplate is included
}
```

### 2. Configuration Class

```java
@Configuration
public class RestTemplateConfig {
    
    @Bean
    @LoadBalanced  // 👈 Enables Eureka service discovery
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

### 3. Usage

```java
@Service
@RequiredArgsConstructor
public class MyService {
    private final RestTemplate restTemplate;
    
    public Product getProduct(Long id) {
        String url = "http://product-service/api/products/{id}";
        return restTemplate.getForObject(url, Product.class, id);
    }
    
    public Map<String, Object> login(String email, String password) {
        String url = "http://auth-service/api/v1/auths/login";
        
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        
        Map<String, String> body = Map.of("email", email, "password", password);
        HttpEntity<Map<String, String>> request = new HttpEntity<>(body, headers);
        
        ResponseEntity<Map> response = restTemplate.postForEntity(
            url, request, Map.class
        );
        
        return response.getBody();
    }
}
```

---

## Common Issues

### ❌ Issue 1: Service Not Found

**Error:**
```
java.net.UnknownHostException: auth-service
```

**Causes:**
1. Missing `@LoadBalanced` annotation
2. Service not registered in Eureka
3. Wrong service name

**Solutions:**
1. Add `@LoadBalanced` to `WebClient.Builder` or `RestTemplate`
2. Check Eureka dashboard
3. Verify service name matches `spring.application.name`

### ❌ Issue 2: Type Conversion Error

**Error:**
```
Cannot convert Mono<Map> to Mono<Map<String, Object>>
```

**Solution:**
Use `ParameterizedTypeReference`:

```java
.bodyToMono(new ParameterizedTypeReference<Map<String, Object>>() {})
```

### ❌ Issue 3: Connection Timeout

**Error:**
```
ReadTimeoutException
```

**Solution:**
Configure timeout:

```java
@Bean
@LoadBalanced
public WebClient.Builder webClientBuilder() {
    return WebClient.builder()
        .clientConnector(new ReactorClientHttpConnector(
            HttpClient.create()
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 5000)
                .responseTimeout(Duration.ofSeconds(10))
        ));
}
```

### ❌ Issue 4: Missing Dependency

**Error:**
```
ClassNotFoundException: WebClient
```

**Solution:**
Add dependency:
```gradle
implementation 'org.springframework.boot:spring-boot-starter-webflux'
```

### ❌ Issue 5: Reactive Type Not Handled

**Error:**
```
Mono not subscribed
```

**Solution:**
- Subscribe to Mono: `.subscribe()`
- Block: `.block()`
- Return Mono from controller (Spring handles it)

---

## Best Practices

### 1. Use WebClient for New Code

- Spring Boot 3 recommendation
- Better performance
- Non-blocking

### 2. Reuse WebClient Instance

**Good:**
```java
@Service
public class MyService {
    private final WebClient webClient;
    
    public MyService(WebClient.Builder builder) {
        this.webClient = builder.build();
    }
}
```

**Bad:**
```java
// Building new instance every time
WebClient webClient = webClientBuilder.build();
```

### 3. Handle Errors Properly

```java
return webClient.get()
    .uri("http://service/api/endpoint")
    .retrieve()
    .bodyToMono(Response.class)
    .doOnError(error -> log.error("Error: {}", error))
    .onErrorResume(error -> Mono.just(defaultResponse));
```

### 4. Use Service Names (Not URLs)

```java
// ✅ Good - Uses Eureka
.uri("http://auth-service/api/login")

// ❌ Bad - Hardcoded URL
.uri("http://localhost:8081/api/login")
```

### 5. Configure Timeouts

```java
@Bean
@LoadBalanced
public WebClient.Builder webClientBuilder() {
    return WebClient.builder()
        .clientConnector(new ReactorClientHttpConnector(
            HttpClient.create()
                .responseTimeout(Duration.ofSeconds(10))
        ));
}
```

---

## Examples

### Complete Service Example

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class AuthIntegrationService {
    
    private final WebClient.Builder webClientBuilder;
    
    public Mono<Map<String, Object>> login(String email, String password) {
        log.info("Calling auth-service login endpoint");
        
        WebClient webClient = webClientBuilder.build();
        
        return webClient.post()
                .uri("http://auth-service/api/v1/auths/login")
                .bodyValue(Map.of("email", email, "password", password))
                .retrieve()
                .bodyToMono(new ParameterizedTypeReference<Map<String, Object>>() {})
                .doOnSuccess(response -> log.info("Login successful"))
                .doOnError(error -> log.error("Login failed: {}", error.getMessage()));
    }
    
    public Mono<Map<String, Object>> register(Map<String, Object> userData) {
        log.info("Calling auth-service register endpoint");
        
        WebClient webClient = webClientBuilder.build();
        
        return webClient.post()
                .uri("http://auth-service/api/v1/auths/register")
                .bodyValue(userData)
                .retrieve()
                .bodyToMono(new ParameterizedTypeReference<Map<String, Object>>() {})
                .doOnSuccess(response -> log.info("Registration successful"))
                .doOnError(error -> log.error("Registration failed: {}", error.getMessage()));
    }
}
```

### Using in Controller

```java
@RestController
@RequestMapping("/api/integration")
@RequiredArgsConstructor
public class IntegrationController {
    
    private final AuthIntegrationService authService;
    
    @PostMapping("/login")
    public Mono<ResponseEntity<Map<String, Object>>> login(
            @RequestBody LoginRequest request) {
        return authService.login(request.getEmail(), request.getPassword())
            .map(ResponseEntity::ok)
            .onErrorReturn(ResponseEntity.status(401).build());
    }
}
```

---

## Quick Reference

### WebClient Checklist
- [ ] `spring-boot-starter-webflux` dependency
- [ ] `@LoadBalanced` annotation on `WebClient.Builder`
- [ ] Use service names: `http://service-name/path`
- [ ] Handle `Mono` return types
- [ ] Use `ParameterizedTypeReference` for generic types
- [ ] Configure timeouts for production

### RestTemplate Checklist
- [ ] `spring-boot-starter-web` dependency
- [ ] `@LoadBalanced` annotation on `RestTemplate`
- [ ] Use service names: `http://service-name/path`
- [ ] Handle exceptions (try-catch)
- [ ] Configure timeouts

---

## Migration from OpenFeign

### Before (OpenFeign):
```java
@FeignClient(name = "auth-service")
public interface AuthServiceClient {
    @PostMapping("/api/v1/auths/login")
    Map<String, Object> login(@RequestBody LoginRequest request);
}
```

### After (WebClient):
```java
@Service
@RequiredArgsConstructor
public class AuthService {
    private final WebClient.Builder webClientBuilder;
    
    public Mono<Map<String, Object>> login(LoginRequest request) {
        WebClient webClient = webClientBuilder.build();
        return webClient.post()
            .uri("http://auth-service/api/v1/auths/login")
            .bodyValue(request)
            .retrieve()
            .bodyToMono(new ParameterizedTypeReference<Map<String, Object>>() {});
    }
}
```
