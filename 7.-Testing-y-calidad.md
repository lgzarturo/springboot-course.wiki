**Pirámide:**

* Unit tests (rápidos, sin Spring) para dominio.
* Integration tests (MockMvc) para controllers.
* E2E (futuro).
* Tecnologías: JUnit 5, MockK, Spring Boot Test.

**Comandos:**

```bash
./gradlew test
./gradlew test --tests "PingServiceTest"
```

**Patrones:**

* Given-When-Then.
* Test data builders.
* Tests deterministas (reloj inyectado si hay timestamps).
* Cobertura de reglas de negocio, no de anotaciones.