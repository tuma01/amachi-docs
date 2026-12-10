# ADR-0019: Tres repositorios por aplicación de sector: docs, api y web

- **Estado**: Aceptada (2026-12-10)
- **Fecha**: 2026-12-10
- **Decide**: Juan Amachi
- **Controles ISO 27001**: A.8.4 (acceso al código fuente: se puede dar acceso a una sola pieza), A.8.9 (gestión de la configuración),
  A.8.25 (ciclo de vida de desarrollo seguro: CI y versiones propias de cada pieza)

## Contexto

Al dar de alta Mi Fraternidad (2026-12-10) había que decidir cómo se reparte una aplicación nueva en repositorios. No había regla escrita:
la plataforma y `amachi-web` ya eran repositorios propios, y Vitalia tenía dos (`vitalia-api`, `vitalia-web`) con su documentación de
producto dentro de `vitalia-web/docs`. Hechos que pesan:

- La API (Java, Maven) y la web (Angular, npm) tienen herramientas, CI, imagen Docker y versiones distintas.
- El contrato entre las dos ya está separado: la web genera su cliente del OpenAPI de la API (`ng-openapi-gen` en Vitalia).
- El despliegue de referencia (`vitalia-api/deploy`, ADR-0017), el CI y la guía de aplicación nueva están escritos para repositorios separados.
- La documentación de producto no pertenece ni a la API ni a la web.

## Opciones consideradas

1. **Un solo repositorio por aplicación** (`docs/`, `api/`, `web/`): un clon y un PR por cambio completo. En contra: distinto de Vitalia
   (habría que adaptar despliegue, CI y guía), CI con filtros por carpeta, un cambio en la web vuelve a pasar por el repositorio de la API,
   no se puede dar acceso a una sola pieza.
2. **Dos repositorios como Vitalia** (api y web, documentación dentro de uno): igual que hoy. En contra: el producto queda dentro del código
   de una pieza, y no hay dónde ponerlo antes de que exista código.
3. **Tres repositorios por función** (`<app>-docs`, `<app>-api`, `<app>-web`): cada uno con un solo papel. En contra: un cambio que toca la
   API y la web lleva dos PR.

## Decisión

Opción 3. Cada aplicación de sector tiene tres repositorios con un solo papel, agrupados en la carpeta local `F:\JAVA-PROJET\<app>\`
(una carpeta, no un repositorio):

| Repositorio | Papel |
|---|---|
| `<app>-docs` | Producto: visión, negocio, módulos, marca, plan, glosario y ADR propias. Sin código |
| `<app>-api` | Backend sobre `platform-starter`, con su CI, su imagen y su `deploy/` |
| `<app>-web` | Frontend sobre `@tuma01/amachi-web`, con su CI y su imagen |

Un cambio que toca la API y la web usa el **mismo número** (`<CLAVE>-NNN`) en las dos ramas; se fusiona primero el PR de la API y después el
de la web, que regenera su cliente del OpenAPI. Las librerías comunes (`amachi-platform`, `amachi-web`, `amachi-bom`) y `amachi-docs` siguen
siendo repositorios propios.

## Consecuencias

- Despliegue, CI y guía de Vitalia se reutilizan tal cual; cada pieza se construye, prueba y publica sola; se puede dar acceso a una pieza.
- Cuesta dos PR en los cambios que cruzan API y web; se mitiga con el número compartido y el orden de fusión.
- Mi Fraternidad nace así (`fraternidad-docs` creado el 2026-12-10). **Vitalia queda como excepción** con su producto en `vitalia-web/docs`;
  pasarlo a un `vitalia-docs` es opcional y no urgente.
- Registrado en `ECOSISTEMA.md` §1 y §2 y en `plantillas/nueva-app.md`.
