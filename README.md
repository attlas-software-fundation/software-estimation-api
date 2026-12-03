# Stride API

Backend REST de **Stride** (Intecx) para estimación ágil de software, gestión de backlog, cálculo de costos por perfil técnico, análisis de riesgos con IA y exportación de reportes. Construido con Spring Boot 4, Java 25, PostgreSQL y migraciones Flyway.

---

## Stack tecnológico

| Tecnología | Versión |
| --- | --- |
| Java (JDK) | `25` |
| Spring Boot | `4.1.1` (WebMVC, Data JPA, Security, Validation, Mail, WebFlux `WebClient`) |
| PostgreSQL | `17` (esquema `in_scope`) |
| Flyway | Gestionado por Spring Boot (`flyway-database-postgresql`) |
| springdoc OpenAPI (Swagger) | `3.1.0` |
| OpenPDF / Apache POI | `2.0.3` / `5.4.1` (reportes PDF y Excel) |

---

## Requisitos

* **JDK 25** (`java -version` debe mostrar `25`).
* **PostgreSQL** en ejecución con una base de datos vacía (o Docker en producción).
* No requiere Maven instalado: el proyecto incluye `mvnw` / `mvnw.cmd`.

---

## Arranque local

1. Crear la base de datos (una sola vez):

```sql
CREATE DATABASE in_scope_db;
```

2. Configurar variables locales copiando la plantilla:

```bash
cp .env.example .env
```

3. Levantar la API (perfil `dev` por defecto):

```bash
# Linux / macOS
./mvnw spring-boot:run

# Windows
.\mvnw.cmd spring-boot:run
```

Al iniciar, Flyway ejecuta `V1__schema.sql` (esquema `in_scope` y tablas) y `V2__seed.sql` (roles, permisos y usuario administrador inicial).

| URL | Descripción |
| --- | --- |
| [http://localhost:8080](http://localhost:8080) | Base URL local |
| [http://localhost:8080/api/swagger-ui.html](http://localhost:8080/api/swagger-ui.html) | Documentación interactiva Swagger UI |
| [http://localhost:8080/api/v3/api-docs](http://localhost:8080/api/v3/api-docs) | Especificación OpenAPI |

---

## Perfiles y variables de entorno

| Perfil | Uso | Origen de variables |
| --- | --- | --- |
| `dev` (default) | Desarrollo local | Archivo `.env` o variables de entorno |
| `prod` | Producción (VPS Docker) | Variables de entorno inyectadas desde **GitHub Secrets** (sin `.env` en servidor) |

### Variables requeridas

| Variable | Descripción |
| --- | --- |
| `SPRING_DATASOURCE_URL` | JDBC URL de PostgreSQL (ej. `jdbc:postgresql://stride-db:5432/stride` en Docker) |
| `SPRING_DATASOURCE_USERNAME` | Usuario de PostgreSQL |
| `SPRING_DATASOURCE_PASSWORD` | Contraseña de PostgreSQL |
| `SPRING_MAIL_USERNAME` | Correo SMTP (Gmail TLS puerto 587) |
| `SPRING_MAIL_PASSWORD` | Contraseña de aplicación SMTP |
| `IN_SCOPE_JWT_SECRET` | Secreto para firma de tokens JWT |
| `IN_SCOPE_CORS_ALLOWED_ORIGINS` | Origen permitido para CORS (ej. `https://stride.intecx.com.pe`) |
| `IN_SCOPE_BUNNY_ACCESS_KEY` | API key de BunnyCDN Storage |
| `AI_SERVICE_URL` | URL del microservicio `stride-ai` (default `http://localhost:8000`; en Docker `http://stride-ai:8000`) |

---

## Usuario inicial

Creado por `V2__seed.sql`:

| Campo | Valor |
| --- | --- |
| Correo | `jcvargas.dev@gmail.com` |
| Contraseña | `admin123` |
| Rol | Administrador |

---

## Módulos y controladores REST

* `AuthController` — Login JWT, refresh token, logout y recuperación de contraseña por OTP
* `UserController` — Administración de usuarios, avatares, invitaciones OTP y responsables (`/api/v1/users/responsibles`)
* `RoleController` — Consulta de roles y permisos RBAC
* `TechnicalProfileController` — Perfiles técnicos, CER y listado activo (`/api/v1/profiles/active`)
* `ProjectController` — Gestión de proyectos, estados e historial de transiciones
* `UserStoryController` & `TaskController` — Backlog, reordenamiento, generación automática de código (`HU-XXX`) y asignación de perfiles
* `SprintConfigController` & `ProjectEstimationController` — Configuración de sprint, story points, horas y cálculo de tiempo
* `ProjectCostController` — Desglose de costos por tarea y perfil técnico
* `RiskConfigController` & `AiEstimationController` — Riesgo, contingencia y comunicación con `stride-ai`
* `ReportController` & `DashboardController` — Snapshots, PDF (OpenPDF), Excel (POI) y métricas del dashboard
* `HealthController` — Verificación de estado de la API

---

## Comandos útiles

```bash
./mvnw compile          # Compilar código fuente
./mvnw test-compile     # Compilar código y pruebas
./mvnw test             # Ejecutar pruebas unitarias
./mvnw clean package    # Generar JAR en target/inscope-api-1.0.0.jar
```

*(Nota: `.mvn/jvm.config` configura opciones de JVM para Lombok en JDK 25).*

---

## Estructura del proyecto

```text
src/main/java/com/intecx/stride/
├── StrideApplication.java    # Punto de entrada
├── common/                   # Paginación y filtros dinámicos (QueryRequest, QuerySupport, ...)
├── config/                   # Seguridad, CORS, OpenAPI, Bunny, AiClientConfig (WebClient) y JPA Auditing
├── dto/                      # Contratos request/, response/ y ai/
├── entity/                   # Entidades JPA del esquema in_scope
├── enumeration/              # Enums de dominio sincronizados con PostgreSQL
├── exception/                # Excepciones de negocio y GlobalExceptionHandler
├── mapper/                   # Conversión entidad ↔ DTO
├── repository/               # Repositorios Spring Data JPA (+ JpaSpecificationExecutor)
├── rest/                     # Controladores REST
├── security/                 # Filtro JWT, proveedor de tokens y UserPrincipal
├── service/                  # Interfaces de negocio, impl/ y support/ (PDF, Excel, costos, Bunny)
└── util/                     # Utilidades generales

src/main/resources/
├── application.yaml          # Configuración base
├── application-dev.yaml      # Perfil local
├── application-prod.yaml     # Perfil producción (VPS)
├── db/migration/             # V1__schema.sql y V2__seed.sql
├── fonts/                    # Fuentes Inter para generación de PDF
├── logo/                     # Logos corporativos (correos y PDF)
└── templates/email/          # Plantillas FreeMarker (layout, otp, invitation, welcome)
```

---

## Despliegue y CI/CD

El workflow [ci-cd.yml](.github/workflows/ci-cd.yml) se ejecuta automáticamente al hacer `push` a `main`:

1. **Compilación y pruebas:** `./mvnw -B package` con Java 25.
2. **Seguridad:** Análisis estático con **CodeQL v4** (`java-kotlin`).
3. **Imagen Docker:** Build multi-stage (`Dockerfile`) y publicación en GitHub Container Registry (`ghcr.io`).
4. **Despliegue en VPS:** Vía SSH en la red Docker `stride-net`, asegurando la instancia de PostgreSQL `stride-db` (`postgres:17-alpine`) y levantando `stride-api` en `127.0.0.1:8085:8080` detrás de Nginx (`https://stride.intecx.com.pe/api/`).

Se incluye [docker-compose.prod.yml](docker-compose.prod.yml) como plantilla de respaldo para despliegue manual completo (`stride-db`, `stride-ai`, `stride-api`, `stride-client`).

### Secrets requeridos en GitHub
* `SSH_HOST`, `SSH_USER`, `SSH_PRIVATE_KEY`, `GHCR_TOKEN`
* `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`
* `SPRING_MAIL_USERNAME`, `SPRING_MAIL_PASSWORD`
* `IN_SCOPE_JWT_SECRET`, `IN_SCOPE_CORS_ALLOWED_ORIGINS`, `IN_SCOPE_BUNNY_ACCESS_KEY`

---

## Documentación adicional

* Paginación y filtros: [docs/pagination.md](docs/pagination.md)
* Manejo de errores: [docs/errors.md](docs/errors.md)
* Convenciones del proyecto: [AGENTS.md](AGENTS.md)
