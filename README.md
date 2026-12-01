# SIGOPEL — Backend (v1)

Backend del proyecto integrador **SIGOPEL** (Sistema para empresa de transporte logístico), orientado a la gestión operativa, asignación de flotas y soporte a múltiples perfiles de usuario (secretaria, gerente logístico y administrador).

## Contexto Académico y Rol
- **Proyecto:** Sistema de gestión logística (**5 módulos**, **15 casos de uso** y **40 tablas** en su diseño integral).
- **Equipo:** 5 integrantes.
- **Rol desempeñado:** Líder de Proyecto (marzo – julio 2025) y Coordinador de Proyecto (agosto – noviembre 2025), participando en levantamiento de requerimientos, modelado conceptual y desarrollo.

## Stack Tecnológico (según `pom.xml`)
- **Lenguaje y Framework:** Java 21 · Spring Boot 3.5.4
- **Persistencia:** Spring Data JPA · Oracle Database (`ojdbc11`)
- **Seguridad y Validación:** Spring Security · JWT (`jjwt 0.12.6`) · Spring Validation
- **Utilidades y Documentación:** MapStruct · Lombok · SpringDoc OpenAPI (Swagger UI)
- **Exportación de Reportes:** Apache POI (Excel) · iText 7 (PDF)

## Estructura Principal
- `src/` — Código fuente de la aplicación Spring Boot.
- `pom.xml` — Dependencias y configuración de compilación Maven.
- `evidencias/` y `logs/` — Registros y evidencias del desarrollo.
