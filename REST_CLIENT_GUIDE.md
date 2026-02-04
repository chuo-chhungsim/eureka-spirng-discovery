# REST Client Guide - WebClient & RestTemplate

## Overview

After removing OpenFeign, you can use standard REST clients:
- **WebClient** (Reactive, Non-blocking) - ✅ Already configured
- **RestTemplate** (Synchronous, Blocking) - Can be added if needed

---

## ✅ WebClient (Already Configured)

### Current Setup

Your `WebClientConfig` already has `@LoadBalanced` WebClient configured:

```java
@Configuration
public class WebClientConfig {
    @Bean
    @LoadBalanced  // Enables Eureka service discovery
    public WebClient.Builder webClientBuilder() {
        return WebClient.builder();
    }
}
```

### How to Use

**1. Inject WebClient.Builder in your service:**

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

**2. Service Discovery:**
- Use service name: `http://auth-service/...`
- Eureka automatically resolves to actual URL
- Load balancing is automatic

**3. Example - Calling Auth Service:**

```java
// Login
Mono<Map<String, Object>> response = webClient.post()
    .uri("http://auth-service/api/v1/auths/login")
    .bodyValue(Map.of("email", "user@example.com", "password", "pass"))
    .retrieve()
    .bodyToMono(Map.class);

// Block and get result (if needed)
Map<String, Object> result = response.block();
```

---

## 🔄 RestTemplate (Optional - Synchronous)

If you prefer synchronous/blocking calls, you can add RestTemplate:

### 1. Add Configuration

```java
@Configuration
public class RestTemplateConfig {
    @Bean
    @LoadBalanced  // Enables Eureka service discovery
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

### 2. Use in Service

```java
@Service
@RequiredArgsConstructor
public class MyService {
    private final RestTemplate restTemplate;
    
    public Map<String, Object> callAuthService() {
        String url = "http://auth-service/api/v1/auths/login";
        
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        
        Map<String, String> body = Map.of(
            "email", "user@example.com",
            "password", "password"
        );
        
        HttpEntity<Map<String, String>> request = new HttpEntity<>(body, headers);
        
        ResponseEntity<Map> response = restTemplate.postForEntity(
            url, request, Map.class
        );
        
        return response.getBody();
    }
}
```

---

## 📊 Comparison

| Feature | WebClient | RestTemplate |
|---------|-----------|--------------|
| **Type** | Reactive (Non-blocking) | Synchronous (Blocking) |
| **Eureka Integration** | ✅ With @LoadBalanced | ✅ With @LoadBalanced |
| **Performance** | Better for high concurrency | Good for simple cases |
| **Learning Curve** | Medium | Easy |
| **Spring Boot 3** | ✅ Recommended | ⚠️ Deprecated (but still works) |

---

## 🎯 Best Practices

1. **Use WebClient** for new code (Spring Boot 3 recommendation)
2. **Service names** are resolved via Eureka automatically
3. **Error handling** with `.onErrorResume()` or try-catch
4. **Timeouts** can be configured in WebClient builder

---

## 📝 Example Service

See `AuthIntegrationService.java` for a complete example of using WebClient with Eureka service discovery.
