**Patrón: Arquitectura Hexagonal (Ports & Adapters)**

* Dominio: lógica de negocio pura, independiente de frameworks.
    * Puertos:
        * Entrada (input): casos de uso como interfaces.
        * Salida (output): contratos para repositorios y servicios externos.
    * Adaptadores:
        * Entrada: REST (controllers, DTOs, mappers).
        * Salida: JPA/Mongo/externos (entity, repository, mappers, adapters).

**Capas del proyecto:**

* domain/
    * model/ (POKOs)
    * port/input/ (UseCases)
    * port/output/ (repositorios contratados)
    * service/ (implementación de casos de uso)
    * exception/ (excepciones de dominio)
* infrastructure/
    * rest/ (controller, dto, mapper)
    * persistence/ (entity, repository, adapter, mapper)
    * exception/ (GlobalExceptionHandler, ErrorResponse)
* config/ (WebConfig, OpenApiConfig, SecurityConfig futuro)
* shared/ (constants, utils, extensions)

**Beneficios:**

* Testabilidad: servicios de dominio sin Spring.
* Independencia del framework.
* Escalabilidad: añadir adaptadores sin tocar el dominio.
* Mantenibilidad: responsabilidades claras.

**Ejemplo de test de dominio:**

```kotlin
class PingServiceTest {
    private val service = PingService()
    @Test
    fun `should return pong`() {
        val result = service.getPing()
        assertEquals("pong", result.message)
    }
}
```