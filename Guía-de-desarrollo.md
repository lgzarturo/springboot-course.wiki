**Prerrequisitos:**

JDK 21, Gradle 8.x, IntelliJ IDEA.

**Ejecución:**

* `./gradlew bootRun`
* Swagger UI: /swagger-ui.html
* OpenAPI: /api-docs
* H2 Console: /h2-console (solo dev)

**Convenciones:**

* Organización de imports y KDoc.
* Naming: PingController, PingService, PingUseCase, PingResponse, PingMapper.
* Inyección por constructor.
* Kotlin idioms:
    * data classes para DTO y Domain.
    * val sobre var.
    * null-safety.
    * extension functions.

**Cómo agregar una funcionalidad (ejemplo Users):**

* Domain: model, port/input, port/output, service.
* Infrastructure: persistence (_entity, repo, adapter_), rest (_controller, dto, mapper_).
* Tests: unit de servicio, integración de controller.

**Ejemplo mapper DTO → Domain → DTO:**

```kotlin
@Component
class UserMapper {
    fun toResponse(user: User) = UserResponse(
        id = requireNotNull(user.id),
        username = user.username,
        email = user.email,
        createdAt = user.createdAt
    )
}
```