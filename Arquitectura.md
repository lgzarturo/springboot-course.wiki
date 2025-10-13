## Arquitectura Hexagonal (Ports & Adapters) en este curso

Para este curso he decidido trabajar con Arquitectura Hexagonal (_a mí forma de entender_), también conocida como Ports & Adapters, ya que nos permite construir software con una lógica de negocio pura e independiente de frameworks. Esto significa que la parte central de tu aplicación no depende de Spring, bases de datos o REST; solo refleja cómo funciona realmente tu negocio.

En términos prácticos:

* Dominio: aquí vive la lógica de negocio pura. Nada de frameworks ni detalles de infraestructura.
* Puertos (Ports): definen los contratos de entrada y salida.
* Entrada (input): los casos de uso, como interfaces que tu dominio expone.
* Salida (output): contratos para repositorios, servicios externos, APIs.
* Adaptadores (Adapters): conectan los puertos con la infraestructura real.
* Entrada: REST, DTOs, mappers.
* Salida: JPA, MongoDB, servicios externos.

La estructura de carpetas refleja estas responsabilidades, es como me gusta organizarlo y me sirve porque mantiene todo organizado, con capas claras de dominio, infraestructura y utilidades compartidas.

### ¿Por qué usar Arquitectura Hexagonal en este curso?

* Testabilidad: puedes probar toda tu lógica de negocio sin necesidad de arrancar Spring o conectarte a una base de datos.
* Independencia de frameworks: si mañana decides cambiar Spring por Quarkus, o JPA por Mongo, tu dominio sigue intacto.
* Escalabilidad y mantenibilidad: añadir nuevas formas de entrada o salida no rompe tu lógica central.
* Claridad de responsabilidades: cada carpeta, cada clase tiene un propósito definido, lo que facilita entender y mantener el código.

### Reflexión sobre las arquitecturas

No todos los proyectos necesitan Arquitectura Hexagonal desde el inicio. A veces es mejor empezar con lo que conoces: un monolito simple, un patrón MVC, o incluso un proyecto rápido con un CRUD. Pero en este curso, empezar "fuerte" es una forma de aprender a pensar en la separación de responsabilidades desde el primer día.

**La tecnología no es absoluta ni única**; hay muchas formas de resolver un problema. Lo que importa es entender las herramientas, intentar elegir la adecuada y desarrollar tu estilo propio. Aprender a trabajar con una arquitectura sólida te da perspectiva, flexibilidad y la confianza de que puedes enfrentar problemas más complejos sin perder el control del código.

### Patrón: Arquitectura Hexagonal (Ports & Adapters)

* Dominio: lógica de negocio pura, independiente de frameworks.
    * Puertos:
        * Entrada (input): casos de uso como interfaces.
        * Salida (output): contratos para repositorios y servicios externos.
    * Adaptadores:
        * Entrada: REST (controllers, DTOs, mappers).
        * Salida: JPA/externos (entity, repository, mappers, adapters).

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