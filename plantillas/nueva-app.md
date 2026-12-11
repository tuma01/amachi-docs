# Empezar una aplicación nueva

Pasos para crear una aplicación de sector sobre Amachi Platform y `amachi-web`. Cada aplicación tiene tres repositorios
por función, `<app>-docs`, `<app>-api` y `<app>-web` (ADR-0019). Orden obligatorio: **producto antes que
código**. El código se crea copiando la estructura de Vitalia (`vitalia-api`, `vitalia-web`), que es la aplicación de
referencia; no se inventa una estructura nueva.

> Estado (2026-12-10): `amachi-web` está publicada (0.1.1, ADR-0018). Esta guía se completa con los comandos exactos al
> crear la primera aplicación con ella.

## Fase 1 — Reservas (en `amachi-docs`)

1. Añadir la columna de la aplicación en `ECOSISTEMA.md` §3: nombre comercial e interno, dominio, prefijo de ramas,
   groupId, trigramas de tablas, base de datos, puertos, realm.
2. Fila en `CHANGELOG.md`.

## Fase 2 — Producto (repositorio `<app>-docs`)

1. Crear `F:\JAVA-PROJET\<app>\<app>-docs` con `git init -b main` y la misma estructura que `fraternidad-docs`:
   `README.md`, `CLAUDE.md`, `PRODUCTO.md`, `GLOSARIO.md`, `conceptoDeMarca/`, `modulos/`, `planificacion/`, `adr/`.
2. El responsable crea el repositorio privado `tuma01/<app>-docs` en GitHub y hace el primer push.
3. Escribir `PRODUCTO.md` con las respuestas del responsable (nunca con suposiciones) y diseñar los módulos de la
   primera versión. Se aprueban antes de escribir código.

## Fase 3 — Backend (`<app>-api`)

1. Proyecto Maven con padre `com.amachi:amachi-parent` (ADR-0001) e import del BOM `amachi-platform-dependencies`
   (ADR-0002); módulo `<app>-boot` con `platform-starter` y módulos de dominio `<app>-<dominio>` (ARQUITECTURA §3.1).
   Modelo: `vitalia-api/pom.xml` y `vitalia-api/vitalia-boot/pom.xml`.
2. Tablas con los trigramas reservados y migraciones `V10_*` en adelante (`estandares/base-de-datos.md`).
3. Organización del sector: entidad que hereda de `Organization` si necesita datos propios; roles y perfiles como datos
   (`DomainEntityProvider`); registro público solo si el producto lo pide (`app.registration.*`).
4. Pruebas: unitarias y Cucumber sobre `platform-test-support` (`estandares/pruebas.md`); CI copiado de `vitalia-api`.

## Fase 4 — Frontend (`<app>-web`)

0. Instalar la librería desde GitHub Packages: `.npmrc`, token `NODE_AUTH_TOKEN` y comando exactos en el README de `amachi-web`
   («Usarla en una aplicación»); qué cambia en cada versión, en su `CHANGELOG.md`.
1. Angular con `@tuma01/amachi-web` configurada con `provideAmachiWeb` (marca, tema, roles, menús, rutas) y sus espacios
   (`AMACHI_SHELL_SLOTS`, `provideSignupTerms`). Lo común no se copia: si falta algo común, se añade a `amachi-web`, sin
   palabras de la aplicación (las clases de la librería usan `amw-`; la aplicación, su propio prefijo).
   Añadir el nombre de la aplicación y las palabras de su sector a `amachi-web/scripts/check-vocabulary.mjs`.
2. Puerto de `ng serve` y proxy al BFF de la aplicación según `ECOSISTEMA.md`.

## Fase 5 — Identidad y despliegue

1. Realm propio en Keycloak (desarrollo y producción como código, modelo `amachi-platform/keycloak/`).
2. Servidor con Docker Compose según la ADR-0017 (modelo `vitalia-api/deploy`), DNS del dominio y correo real solo ahí.
