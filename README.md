# Circuit Breaker Demo with Resilience4j

Demo of the circuit-breaker pattern using Resilience4j in Spring Boot, with health exposed via Actuator.

## Tech stack
- Java 17, Spring Boot 3.0.6
- Resilience4j 2.0.2 (`resilience4j-spring-boot3`), Spring AOP, Actuator, Lombok
- Maven

## Configuration highlights
- Sliding window 10, minimum 5 calls, 50% failure-rate threshold
- 5s wait in open state, automatic half-open transition
- Actuator exposes only `health,info`; circuit-breaker health indicator enabled

## Run

```bash
./mvnw spring-boot:run
```

Check `http://localhost:8080/actuator/health` for circuit-breaker status.

## Structure
- `src/main/java` — demo service/controller with circuit-breaker annotations
- `src/main/resources/application.yml` — Resilience4j and Actuator config
