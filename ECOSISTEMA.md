# Registro del ecosistema

Una fila por aplicación con todo lo que **no puede repetirse entre aplicaciones**: nombres, prefijos, puertos, bases de
datos y realms. Antes de crear una aplicación, un módulo o un puerto nuevo se reserva aquí (con su fila en
`CHANGELOG.md`); así dos aplicaciones pueden correr a la vez en la misma computadora sin chocar.

## 1. Carpetas en la computadora de desarrollo

```
F:\JAVA-PROJET\
├── amachi.code-workspace   ← abre todos los repositorios en VS Code (archivo local, sin git)
├── amachi\                 ← lo común: amachi-bom, amachi-docs, amachi-platform, amachi-web
├── vitalia\                ← Medovit: vitalia-api, vitalia-web
├── fraternidad\            ← Mi Fraternidad: fraternidad-docs (luego -api y -web)
├── inverpulse\             ← cuando empiece
└── _archivo\               ← material viejo solo para consulta (sin git; no se edita ni se enlaza)
```

Regla: **cada carpeta de segundo nivel es un repositorio git con su copia en GitHub** (`tuma01/<repositorio>`, privado
salvo decisión contraria). Nada suelto fuera de `_archivo\`. Cada aplicación de sector tiene **tres repositorios por
función**: `<app>-docs`, `<app>-api` y `<app>-web` (ADR-0019); la carpeta `<app>\` solo los agrupa.

## 2. Dónde va cada documento

| Qué | Dónde |
|---|---|
| Arquitectura, estándares, seguridad, ADR comunes, este registro | `amachi-docs` |
| Lo propio de la plataforma (archivos modelo, modernización, etapas) | `amachi-platform/docs/PLATAFORMA.md` |
| Cómo arrancar la pila en desarrollo y en la demo | `amachi-platform/docs/runDev.txt` y `runStaging.txt` |
| Producto de cada aplicación (visión, módulos, marca, plan, ADR propias) | `<app>-docs`; Vitalia lo tiene en `vitalia-web/docs` (anterior a esta regla, no se mueve) |
| Despliegue en el servidor de una aplicación | su `-api/deploy` (modelo: `vitalia-api/deploy`, ADR-0017) |

## 3. Aplicaciones

| | Plataforma (sola) | Vitalia | Mi Fraternidad | InverPulse |
|---|---|---|---|---|
| Nombre comercial | Amachi | Medovit | Mi Fraternidad | InverPulse |
| Nombre interno (repos, paquetes) | `amachi-*` | `vitalia-*` | `fraternidad-*` | `inverpulse-*` |
| Dominio | — | `medovit.com` | `mifraternidad.com` (comprado 2026-12-09) | — |
| Prefijo de ramas | `AMA` (plataforma), `AMW` (web), `DOC` (docs) | `VIT` | `FRA` | `INV` |
| groupId de Maven | `com.amachi.platform` | `com.amachi.vitalia` | `com.amachi.fraternidad` (reservado) | `com.amachi.inverpulse` (reservado) |
| Trigramas de tablas | `GEO_`, `DMN_`, `AUT_`, `MGT_` | `MED_`, `BKG_` | `FRT_` (reservado) | `MKT_`, `SIG_`, `AGT_`, `PTF_` (reservados) |
| Base de datos de desarrollo | `platform_db` | `vitalia_db` | `fraternidad_db` (reservada) | `inverpulse_db` (reservada) |
| Puerto de la API | 8088 | 8088 (reemplaza a la plataforma sola) | 8091 (reservado) | 8092 (reservado) |
| Puerto del BFF | 8090 | 8090 | 8093 (reservado) | 8094 (reservado) |
| Puerto de la web | 4200 (demo de `amachi-web`) | 4200 | 4201 (reservado) | 4202 (reservado) |
| Realm de Keycloak | `amachi` | `amachi` | `fraternidad` (reservado) | `inverpulse` (reservado) |

Compartidos en desarrollo (un solo `docker compose` de `amachi-platform`): Keycloak 8180, MailDev 1025 (SMTP) y 1080
(web), MySQL 3306. Cada aplicación tiene su propia base y su propio realm dentro de esos servicios.

Las versiones Flyway (`V10_*` en adelante, un rango por módulo) no necesitan reserva entre aplicaciones, porque cada una
tiene su base de datos; dentro de una aplicación siguen la regla de `estandares/base-de-datos.md`.

## 4. Aplicación nueva

Guía paso a paso: `plantillas/nueva-app.md`.
