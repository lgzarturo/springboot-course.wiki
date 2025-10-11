**Se planea integrar:**

* Spring Security 6: filtro JWT, AuthenticationProvider.
* Roles y autorización granular en endpoints.
* Endpoints públicos: actuator/health, swagger en dev.
* CORS configurado (_WebConfig_).
* Secret management (_env vars, Vault_).

**Buenas prácticas:**

* No usar sesiones (_stateless_).
* Principio de menor privilegio.
* Tests de seguridad con `@WithMockUser`.

**Migraciones:**

* Flyway recomendado: versionado de esquema, reproducibilidad.
* Nombrado: V001__init.sql, V002__add_user_table.sql.

**Flujo:**

* Git branching: `feature/`, `fix/`, `chore/*`.
* Pull Requests con checklist:
    * Tests incluidos.
    * Documentación actualizada.
    * Endpoints documentados.
    * No romper contratos públicos.

**Convenciones:**

* Kotlin style guide.
* Mensajes de commit claros (_Conventional Commits opcional_).

**CI/CD (a futuro):**

* Build, test, lint.
* SAST/Dependabot.
* Publicación de imagen Docker.