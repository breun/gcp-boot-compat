# Spring Cloud GCP 8.4.0 upgrade failure reproducer

Minimal Spring Boot 4.0.10 application using Spring Cloud GCP 8.3.2.

Spring Cloud GCP 8.4.0 upgrades Spring Cloud from 2025.1.x to 2026.0.x.
The `SpringBootVersionVerifier` in Spring Cloud Commons 5.1.0 accepts Spring Boot 4.2 only, so the application context fails to start on Spring Boot 4.0.

```bash
# Succeeds
./mvnw verify

# Fails with "Spring Boot [4.0.10] is not compatible with this Spring Cloud release train"
./mvnw verify -Dgcp.version=8.4.0
```
