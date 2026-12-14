# ADR-0018: Amachi Web, librería común del frontend

- **Estado**: Aceptada (2026-12-09). Regla del usuario: todo el código sale de `vitalia-web` y se mejora sobre esa base; nunca se escribe de
  cero algo que ya existe
- **Fecha**: 2026-12-09
- **Decide**: Juan Amachi
- **Reemplaza**: ADR-0012 (que esperaba a un segundo consumidor para extraer)
- **Controles ISO 27001**: A.8.9 (gestión de la configuración), A.8.25 (ciclo de vida de desarrollo seguro: la sesión, la reautenticación y
  el manejo de errores se escriben una sola vez para todas las aplicaciones)
- **Base**: documento «Amachi Web — Base del frontend» (claude.ai, 2026-12-08), corregido con lo que el código ya hace, y el análisis del
  código de `vitalia-web` (rama `main`, commit `573caf2`) hecho el 2026-12-09

## Contexto

El backend ya está separado: `amachi-platform` es la base multi-organización y cada sector (Vitalia) la usa como dependencia. El frontend
no: `vitalia-web` (Angular 21) mezcla lo común (entrada por el BFF, organización por subdominio, interceptores, cascarón con menú, tema,
administración de la plataforma) con las pantallas de salud. Vendrán varias aplicaciones más: InverPulse, una de estudiantes, una ganadera.
Copiar `vitalia-web` en cada una multiplicaría los errores y las correcciones de seguridad.

Decisiones del usuario (2026-12-09):

1. Se extrae ahora, sin esperar al segundo consumidor.
2. **`vitalia-web` no se toca mientras se construye `amachi-web`.** La librería nace en su propio repositorio, se prueba sola con una demo
   y solo cuando funciona `vitalia-web` la adopta, de una vez por etapa.
3. `amachi-web` lleva **solo lo común**, general para cualquier sector. Cada aplicación gestiona lo suyo: colores, organizaciones,
   conexiones, entrada, menús y textos.

Dos correcciones al documento de claude.ai: (1) en el navegador **no hay token**: la sesión es del BFF con una cookie `HttpOnly`
(ADR-0006); la librería conserva eso. (2) La lista de piezas se completa con las que ya existen en `vitalia-web` (reautenticación,
segundo factor, errores RFC 9457, reloj de la organización).

## Análisis del código actual (`vitalia-web`)

### Tamaño

Archivos TypeScript sin pruebas: `core` 57, `platform` 153, `shared` 142, `tenant` 195, `public` 14 y `api` 1169 (generado). `core` suma
unas 5 100 líneas. Textos: 4 idiomas (`es-ES`, `en-US`, `fr-FR`, `ay-BO`), unas 6 300 líneas cada uno.

### Qué llama `core` en el backend

Toda la API que usa la parte común **ya es de la plataforma** (`amachi-platform`): `/account`, `/tenants`, `/themes`, `/notifications`,
`/serviceEntitlements`, `/auth/invitations`, `/tenantConfigs`, consentimientos (`core-privacy`), y el BFF (`/bff/user`, `/bff/login`,
`/bff/logout`, `/oauth2/authorization/keycloak`). Por eso la librería puede generar su propio cliente desde el OpenAPI de `platform-boot`
y no depende de nada de Vitalia.

Única excepción: el reloj de la organización. `vitalia-web` lee la zona horaria de `GET /appointments/timing-policy` (Vitalia), aunque el
dato viene de la plataforma (`TenantConfig.timezone`, por `TenantBridge`). **Verificado (2026-12-09)**: el único endpoint de la
plataforma que lo da, `GET /tenantConfigs/current`, es solo para `ADMIN` y `SUPER_ADMIN` (`TenantConfigController`); un usuario común no
puede leer la zona de su organización. Se resuelve en E2, partiendo de lo que ya existe (la política de horario de Vitalia y
`TenantConfig`), con una lectura de solo la zona, sin datos personales, en `amachi-platform`.

Otra excepción: el registro (`signup`) usa los consentimientos de Vitalia (`/consent-policies`, no son de la plataforma). En la librería
la captura de consentimiento es un espacio que da cada aplicación.

### Clasificación, archivo por archivo

**Común, va a la librería tal cual o con un ajuste menor**

- Conexión HTTP: `base-url`, `tenant-context`, `session`, `settings`, `api-response`, `error` (RFC 9457), `logging`, `noop`,
  `http-context.tokens`; `server-error-message`, `email` (validador).
- Sesión: `session.service`, `reauth.service`, `two-factor-reminder.service`, `permission.service`, `public-access.service`,
  `browser-navigation`, `signed-out-return`; guards `auth`, `platform`, `role`, `entitlement`; `entitlement.service`.
- Organización: `app-context.service`, `context-storage.service`, `tenant-host.util`, `tenant-url.util`, `tenant-config.model`.
- Tema y ajustes: `theme.service`, `settings-resolver.service`, `theme-api.service`, `settings.service`, `density.scss`.
- Idioma: `language.service`, `translate-paginator-intl`.
- Cascarón: `sidebar`, `sidemenu`, `brand`, `footer`, `settings-panel`, `page-header`, `two-factor-reminder`, `two-factor-guide-dialog`,
  `notification-bell`, `confirm-dialog`, `error-page`; `menu.service`, `menu.model`, `responsive.service`, `message.service`.
- Pantallas de entrada: `login`, `signup`, `forgot-password`, `complete-registration` (`tenant/auth`) y `super-admin-login`
  (`platform/auth`).

**Común, pero hoy tiene salud o Vitalia dentro (se generaliza al extraer)**

| Archivo | Qué tiene de salud o de Vitalia | Cómo queda en la librería |
|---|---|---|
| `role-redirect.guard`, `auth.service` (`navigateBasedOnRole`), `role.guard` | Roles `ROLE_DOCTOR`, `NURSE`, `EMPLOYEE`, `PATIENT` y sus rutas escritos en el código | La página de inicio de cada rol viene de la configuración (`roles[].home`) |
| `login.component` | Selector de rol con médico, enfermera, empleado y paciente; `role-colors` | Los roles del selector (código, texto, icono, color) vienen de la configuración |
| `header` | Buscador de pacientes (`patient-management`) | Un espacio para acciones propias de cada aplicación (componente que la aplicación entrega) |
| `theme.service` | Colores y nombre de Medovit escritos en el código; `THEME_MEDOVIT` | El tema por defecto viene de la configuración |
| `app-context`, `auth`, `session`, `language`, `two-factor-reminder`, `reauth` | Claves de almacenamiento `vitalia-*`; nombre «Vitalia» de reserva | Prefijo de claves y nombre desde la configuración |
| `tenant-host.util` | Subdominios reservados `medovit`, `vitalia` | Dominio de la aplicación y subdominios reservados desde la configuración |
| `language.service` | Usa `hospital-time` de `shared` | Usa el reloj de la organización de la librería |
| `hospital-time`, pipe `hospitalDate`, `hospital-clock.guard` | Nombre «hospital»; la zona se lee de la política de citas | `organization-time`, pipe `orgDate`, `organizationClockGuard`; la zona se lee de la plataforma |
| `menu.service` | Solo el rol `tenant-admin` filtra por servicios contratados | El filtro por servicio vale para cualquier rol que lo pida en su menú |
| `tenant/layout` y `platform/layout` | Dos layouts casi iguales; el de la organización añade la barra inferior del paciente | Un solo layout con espacios para lo propio (la barra del paciente la pone Vitalia) |
| `app.config.ts`, `app.routes.ts` | El arranque (sesión → contexto → tema) y las rutas de entrada están en la aplicación | `provideAmachiWeb()` hace el arranque; la librería exporta las rutas de entrada y la aplicación las incluye |

**Solo de salud, se queda en Vitalia**

`current-doctor`, `current-nurse`, `current-patient`, `current-employee`, `appointment-timing-policy.service`, los colores de roles de
salud (pasan a la configuración de Vitalia), `dashboard.service` (el resto del panel es común: ver la corrección del 2026-12-10), `catalog-cache` (catálogos clínicos), todo `tenant/`
salvo `auth` y `layout`, `public/booking`, los menús `*-menu.json`, los componentes clínicos de `shared` (unos 50: signos vitales,
triaje, recetas, notas…), y las utilidades clínicas de `shared/utils`.

**Común, pero para la fase 2** (necesitan más trabajo de generalización)

Motor CRUD (`crud-template`, 1 360 líneas, usa iconos clínicos y `hospital-time`), administración de la plataforma (`platform/pages`:
geografía, organizaciones, administradores, servicios, auditoría, SuperAdmins, perfil, comunicación, panel), invitaciones, privacidad de la
persona, y componentes como `address-selector`, `person-form`, `remote-autocomplete`, `icon-picker`, `color-palette`. Los catálogos de
`platform/pages/catalog` son casi todos de salud y se quedan en Vitalia.

### Corrección del 2026-12-10: el panel principal y el marco

Al preparar E3 se vio que la clasificación de arriba estaba incompleta en dos puntos.

**Panel principal (dashboard): es común, no de salud.**

- A la librería: el modelo `core/models/dashboard.model.ts` (tarjetas, gráficos, próximas, acciones urgentes y rápidas), `role-dashboard`
  (dibuja el panel desde un JSON por rol), `widget-registry.service` (es genérico: estaba mal en «solo de salud»), `permission.service`
  (lo usa `role-dashboard`: no es código muerto, estaba mal en «Consecuencias») y de `shared/ui` `stat-card`, `dashboard-chart-card`,
  `upcoming-list-card` y `dashboard-skeleton`.
- Se queda en Vitalia: `dashboard.service` (`HospitalDashboardService`, datos de salud), los JSON `assets/dashboards/*-dashboard.json`, el
  panel propio del médico y el mapa de permisos por rol que hoy está en `getRolePermissions` (pasa a la configuración de Vitalia).
- Hoy hay tres paneles con tres estilos (`role-dashboard`, `platform-dashboard` y el del médico), y el modelo JSON es genérico solo a medias:
  los datos de gráficos y estadísticas se rellenan por `id` en el código.

**Marco (layout, barra superior, menú): acoples que faltaban en la tabla.**

| Archivo | Qué tiene de salud o de Vitalia | Cómo queda en la librería |
|---|---|---|
| `header` | Además del buscador: botón «Registrar Paciente» (`canRegisterPatients` con `ROLE_ADMIN`/`ROLE_ADMISION`), rutas de perfil por rol (médico, enfermera, paciente), nombres de roles en español (`ROLE_LABELS`) | Búsqueda y botón principal como espacios que entrega la aplicación; ruta del perfil por rol en `roles`; nombres de rol por traducción |
| `sidemenu` | Qué menú ve cada rol (`ROLE_SUPER_ADMIN` → `super-admin`…) y la lista `PENDING_ROUTES` del aviso «PRONTO», escritos en el código | Menú de cada rol en la configuración; «PRONTO» como campo del JSON del menú (`"status": "soon"`) |
| `sidebar` | Nombres de contexto en español (`contextLabels`: «Médico»…) | Por traducción |
| Contenido | Ancho y márgenes distintos según la página; barra inferior en el móvil solo para el paciente (`patient-bottom-nav`) | Ancho y espaciado comunes; barra inferior opcional para cualquier rol |

**Decisión del usuario (2026-12-10).**

- **E3** extrae el marco con el **mismo aspecto** y sin esos acoples (la demo de la librería lo necesita). El inventario completo de E3 se
  aprueba antes de escribir código.
- **E5** suma la extracción del panel principal y la **mejora de presentación del panel y del marco**: un solo modelo y un solo componente
  de panel; los datos los pone cada aplicación con el registro de widgets; permisos desde la configuración; cuadrícula que se acomoda sola
  (sin tarjetas huérfanas); un solo estilo visual, tomado del panel del médico; estados de carga, vacío y error en cada tarjeta. Mismo
  contenido, sin pantallas nuevas. Se aprueba con capturas de antes y después, y es el único cambio de aspecto permitido en la adopción.

### Inventario de E3 (aprobado por el usuario el 2026-12-10)

Leído del código de `vitalia-web` antes de escribir nada. Todo se extrae **con el mismo aspecto**; solo se quitan los acoples.

| Parte | Piezas | Acoples y cómo quedan |
|---|---|---|
| `i18n` | ~200 textos por idioma (`auth`, `login`, `common`, `header`, `paginator`, `notification`, `shared.settings_panel`, `shared.two_factor`…), `translate-paginator-intl`, aviso de `?signIn=failed` | Archivo de textos propio de la librería en es, en, fr y ay (el aimara tal cual, con sus huecos); la aplicación lo junta con los suyos y puede reemplazar cualquier texto |
| `theme` | `theme.service`, `settings-resolver`, `theme-api`, `settings.service`, `density.scss`; de los estilos globales, solo los del marco (página, diálogos, formularios, Material, móvil, panel lateral, campana, ayudas, cuadrícula) | Tema por defecto y prefijo desde la configuración (Medovit y `vitalia-critical-fixes` quedan en Vitalia); FullCalendar, tarjetas de CV, celdas de tabla y selector de opciones quedan en Vitalia |
| `shell` | Un solo layout (antes `main-layout` y `platform-layout`), `header`, `sidebar`, `sidemenu`, `menu.service`, `brand`, `footer`, `settings-panel`, `page-header`, `notification-bell` (API de la plataforma), `confirm-dialog`, `error-page`, `module-locked`, `module-wip`, `two-factor-reminder`, `two-factor-guide-dialog`, `responsive.service`, `message.service` | Búsqueda y botón principal de la barra como espacios de la aplicación; perfil, área y menú de cada rol desde la configuración; «PRONTO» como `"status": "soon"` del JSON del menú (antes 26 rutas de Vitalia en el código); nombres de rol y de contexto por traducción; marca, colores y ruta de «mis servicios» desde la configuración; barra inferior del móvil opcional por rol |
| `auth-pages` | `login`, `super-admin-login`, `signup`, `forgot-password`, `complete-registration` | Roles del selector y sus colores desde la configuración; inicio por `roles.homes`; **el consentimiento del registro lo entrega la aplicación** (el de Vitalia viene de `/public/booking/consent-policies`; el de la plataforma pide sesión); sin él no se muestra; el registro solo se ofrece si la plataforma lo tiene encendido |

No se trae: `tenant/auth/login/login copy.scss` (sobrante), ni lo de E5 (panel principal, menús y paneles JSON de salud, barra del paciente).

Pruebas: unitarias que ya existían (entrada, registro, olvidé mi contraseña, SuperAdmin, ajustes) y una por cada acople quitado; Playwright con
la pila real (las de E2, aviso `?signIn=failed`, olvidé mi contraseña con MailDev, registro encendido, menú por rol, «PRONTO», idioma y tema);
capturas de la demo al lado de las de `vitalia-web` con el agente MCP.

## Decisión

### 1. Repositorio y paquete

- Repositorio propio `amachi-web` (`tuma01/amachi-web`, privado), en `F:\JAVA-PROJET\amachi\amachi-web`, igual que `amachi-platform`.
- Workspace de Angular con dos proyectos:
  - `projects/amachi-web`: la librería, paquete `@tuma01/amachi-web`;
  - `projects/demo`: una aplicación mínima que usa solo la librería contra `platform-boot` y `platform-bff`. Es el equivalente de
    `platform-boot`: prueba que la librería funciona sin nada de un sector.
- Se publica en GitHub Packages (npm) con versión semántica (`0.x` mientras se extrae).
- Angular, Material y ngx-translate son `peerDependencies`: la librería y cada aplicación se actualizan juntas.

### 2. Estructura de la librería

Cada carpeta es un punto de entrada secundario (`@tuma01/amachi-web/session`, `/organization`…), para que cada aplicación cargue solo lo
que usa. El orden es el de las dependencias: una carpeta solo importa de las anteriores.

| Carpeta | Contenido |
|---|---|
| `config` | El token `AMACHI_WEB_CONFIG` y sus tipos (`provideAmachiWeb()` está en la raíz del paquete, que une todas las piezas) |
| `api` | Cliente generado desde el OpenAPI de `platform-boot` |
| `organization` | Contexto (plataforma u organización), organización por subdominio, almacenamiento por contexto, reloj de la organización, servicios contratados |
| `i18n` | Idioma, cargador que junta los textos de la librería y los de la aplicación, paginador |
| `http` | Interceptores, errores RFC 9457, `server-error-message` |
| `session` | Sesión del BFF, entrada y salida, reautenticación, segundo factor, guards |
| `theme` | Tema por contexto, ajustes de la persona, densidad, estilos base de Material |
| `shell` | Layout, barra superior, menú lateral, marca, pie, campana de avisos, panel de ajustes, encabezado de página, diálogo de confirmación, página de error |
| `auth-pages` | Entrada, registro, «olvidé mi contraseña», completar registro, entrada de la plataforma; y sus rutas |

### 3. Lo que gestiona cada aplicación: el contrato `provideAmachiWeb({...})`

La librería no conoce ningún sector. Todo lo que cambia de una aplicación a otra entra por esta configuración. Son los puntos de extensión
del frontend, como `PublicRoutesContributor` o los perfiles por rol en el backend.

| Tema | Lo que da la aplicación | Ejemplo Medovit | Ejemplo InverPulse |
|---|---|---|---|
| Marca | Nombre, logo, favicon, prefijo de almacenamiento | Medovit, `medovit-` | InverPulse, `inverpulse-` |
| Colores | Tema por defecto (primario, acento, enlaces, aviso); la organización puede tener el suyo (`/themes`) y la persona elegir los suyos | Azul médico `#1E4C94` + coral `#F0644A` | Los suyos |
| Organizaciones | Dominio de la aplicación, subdominios reservados, cómo se llama una organización en sus textos | `medovit.com`, «hospital» | su dominio, «cuenta» o «broker» |
| Conexión | Dirección de la API y del BFF (por defecto `/api` y `/bff`, mismo origen); cada aplicación tiene su BFF, su realm o cliente de Keycloak y su API | `/api`, `/bff` | lo mismo, en su servidor |
| Entrada | Roles que ofrece la pantalla de entrada (código, texto, icono, color), página de inicio de cada rol, registro público encendido o no y con qué rol, captura de consentimiento | Médico, enfermera, paciente…; registro como paciente | Inversor, analista… |
| Menús | El menú de cada rol (un JSON o una función) y qué entradas dependen de un servicio contratado | `doctor-menu.json`… | los suyos |
| Idiomas | Idiomas ofrecidos y el de por defecto; sus textos encima de los de la librería | es, en, fr, ay | los suyos |
| Espacios | Componentes propios en la barra superior y en el layout; tareas al arrancar tras la sesión | Buscador de pacientes, barra inferior del paciente, política de citas | los suyos |

Regla de los textos: la librería trae los suyos (entrada, cascarón, errores) en sus idiomas; la aplicación puede reemplazar cualquier
clave. Así «organización» se lee «hospital» en Medovit sin tocar la librería.

### 4. Regla de dependencias

- La librería no importa nada de un sector; por construcción, porque está en otro repositorio y no ve su código.
- Dentro de la librería, eslint comprueba el orden de las carpetas de la tabla anterior (sin ciclos).
- La demo solo usa la API pública de la librería, como hará cada aplicación.

### 5. Cómo se extrae (sin repetir trabajo)

Cada pieza se toca **una sola vez**: se copia de `vitalia-web` con su prueba unitaria, se generaliza en ese mismo paso (tabla del
análisis), se prueba en la librería y en la demo, y no se vuelve a abrir. `vitalia-web` no cambia hasta su etapa de adopción, en la que
reemplaza sus archivos por los de la librería y los borra.

Para que la copia no quede vieja: mientras dure la extracción, un arreglo en `vitalia-web` sobre un archivo que ya se copió se repite en
`amachi-web` en la misma sesión. La lista de archivos copiados se lleva en el `README` de `amachi-web` (archivo de origen, commit de
origen, destino).

## Etapas

Cada etapa es un PR mediano y termina **solo** cuando compila, pasan las unitarias y su comprobación real. Ramas de `amachi-web`: prefijo
`AMW` (confirmado por el usuario).

| Etapa | Qué | Cómo se comprueba |
|---|---|---|
| E0 | Esta ADR y su análisis aprobados | — |
| E1 ✅ | Crear `amachi-web`: workspace, librería, demo, eslint con el orden de las piezas, vitest, Playwright, CI de GitHub; cliente de la plataforma (`openapi/platform.json`, filtrado del OpenAPI de `vitalia-web` hasta poder regenerarlo desde `platform-boot`) | Hecho el 2026-12-09: la librería y la demo compilan, lint limpio (y la regla de piezas probada con imports prohibidos), unitarias 3/3 de la librería y 1/1 de la demo |
| E2 | `config`, `organization`, `i18n` (sin los textos), `http`, `session`; la zona horaria de la organización llega con el perfil (`UserSummary.timeZone`, `amachi-platform`) | Unitarias; la demo entra por el BFF a `platform-boot` como SuperAdmin y como administrador de `demo-org`, por subdominio, y sale. **2026-12-09**: librería y demo compilan, lint limpio, unitarias 160/160 y 1/1, `core-auth` 222/222, Cucumber de la plataforma 247/247 (incluida la zona del perfil). Recorrido en el navegador (agente MCP) con `platform-boot`, `platform-bff` y Keycloak reales: el SuperAdmin entra, ve su zona y sale a `/platform/login` (corregido: `RoleRedirectGuard` no leía la marca de salida de la plataforma); el administrador entra por `demo-org.localhost` con el pase al subdominio, recibe `timeZone` del perfil, no puede abrir la plataforma y sale. Revisión de acoples con `vitalia-web` (cada pieza funciona sola en cualquier aplicación): guards independientes del orden, cierre de la sesión rechazada en la puerta equivocada con `?signIn=failed`, aviso en desarrollo de las rutas que la aplicación no declara. Playwright (`amachi-web/e2e`, 25 escenarios buenos y malos: contraseña y correo equivocados, organización inexistente o reservada, puerta equivocada, rol equivocado, «atrás», sesión perdida, BFF y API caídos, idioma) en verde. La prueba encontró además que `MultiTenantFilter` respondía sin RFC 9457: corregido en `amachi-platform`. **Pendiente de E3**: el texto del aviso `?signIn=failed` lo muestra la pantalla de entrada de la librería. **Hallazgo para decidir**: Keycloak con organizaciones dice si un correo tiene cuenta (enumeración), también en el realm de producción. ✅ |
| E3 | `i18n`, `theme`, `shell`, `auth-pages`; el marco con el mismo aspecto y sin acoples (corrección del 2026-12-10); inventario aprobado antes del código | Unitarias; Playwright de la demo (entrar, olvidé mi contraseña, errores, idioma); revisión en pantalla con el agente MCP. **2026-12-10**: librería y demo compilan, lint limpio, unitarias 343/343 y 2/2. Playwright con `platform-boot`, `platform-bff`, Keycloak y MailDev reales: 39/39 (entrar y salir por la pantalla de la librería, errores de acceso, aviso `?signIn=failed`, 404 y 500, olvidé mi contraseña con el correo en MailDev, registro apagado, menú por rol, «Pronto», idioma, color del panel de ajustes, pie, teléfono) y, con la API arrancada con el registro encendido, 3/3 (registro → correo → confirmar → entrar como `USER`, términos obligatorios, correo con cuenta). Acoples que el inventario no había visto y se resolvieron igual (por configuración): `ROLE_PATIENT` escrito para ofrecer «Regístrate» (`roles.selfRegistration`), el código siempre obligatorio en la entrada del SuperAdmin (`roles.secondFactor`, como `second-factor-roles`) y el orden de rutas de la demo. **Cambio respecto al inventario**: sin términos de la aplicación, la casilla del registro se muestra simple y obligatoria (la plataforma siempre pide `acceptedTerms`). **Hallazgo previo en `vitalia-web`**: la casilla de términos se podía marcar con un clic sin leerlos (`[disabled]` junto a `formControlName` no desactiva); corregido en la librería. `MessageService` no se trajo (sin uso). **No hecho**: las capturas al lado de `vitalia-web` con el agente MCP (las dos no corren a la vez en el puerto 8088); el Keycloak local de la plataforma no tenía la entrada directa del BFF (`aplicar-flujo-directo.js`). ✅ salvo la comparación visual |
| E4 ✅ | Publicar `0.1.0` en GitHub Packages | `npm install` desde una carpeta limpia. **2026-12-10, hecha**: flujo `publish.yml` (solo con etiqueta `vX.Y.Z` igual a la versión; repite lint, pruebas y construcción), `CHANGELOG.md` de la librería, guía de instalación en el README; contrato regenerado por fin desde `platform-boot` (`getMyConsents1` → `getMyConsents`). Prueba en una aplicación Angular nueva y vacía con el paquete empaquetado (`npm pack`): compila y pasa **39/39** pruebas de navegador de la librería contra `platform-boot`, BFF y Keycloak reales (registro 3 saltadas, como en E3). Encontró que faltaba `@angular/animations` entre las dependencias de la aplicación. **Publicada** con la etiqueta `v0.1.0` (merge del PR #5 de `amachi-web`) por `publish.yml`; instalada desde GitHub Packages en la aplicación nueva con solo el `.npmrc` y `NODE_AUTH_TOKEN`: compila; el paquete publicado es igual al probado en el navegador (solo cambian los finales de línea del código fuente dentro de un mapa de depuración) |
| E4b | `0.1.1`: **sin vocabulario de un sector ni de una aplicación**. La 0.1.0 aún traía restos de `vitalia-web` (textos en aimara con «hospital», la clave `login.sso.no_hospital`, estilos del triaje Manchester, el prefijo CSS `vt-` de Vitalia, comentarios «Origen: vitalia-web» y pruebas con Medovit y pacientes). Clases `vt-*` → `amw-*`, triaje fuera, aimara fuera (la librería ofrece es, en y fr), pruebas con aplicaciones inventadas (`Acme`, `Globex`). `npm run check:vocabulary` lo impide en cada PR y antes de publicar | El script falla con una palabra prohibida y pasa sin ella; lint, 341 unitarias, demo y construcciones |
| E5a ✅ | **Adopción en `vitalia-web`** (2026-12-11, rama VIT-139): `@tuma01/amachi-web` 0.1.1 instalada (Angular 21.2), `provideAmachiWeb` con la configuración de Medovit (`src/app/medovit/`), espacios del marco (registrar paciente, búsqueda, marca, barra del paciente), términos del registro por `provideSignupTerms`; 67 archivos reemplazados borrados y 170 importaciones movidas a la librería; `vt-` → `amw-` en las clases de la librería; aimara fuera; CI y Docker leen el paquete con `NODE_AUTH_TOKEN` (solo lectura) | Lint 0 errores; `validate:i18n` (3 idiomas); construcción; unitarias 418 + 1 fallo previo (alergia «Desconocida»); **Playwright 135/139** en una corrida completa con la pila de Vitalia recreada desde cero; las 4 que fallaron (pruebas desactualizadas o con tiempos fijos) se corrigieron y se repitieron solas en verde; paneles de cada rol revisados en pantalla: el marco igual que la demo. Visto aparte, previo: `NG0100` intermitente en «Nuevo tipo de consulta» (opciones de un select cargadas sin `signal`) |
| E5b | **Panel principal común** (2026-12-12, ramas AMW-008 → `@tuma01/amachi-web` 0.2.0, VIT-144): pieza `dashboard` (`<amw-dashboard>`, `provideDashboards` con carga diferida, modelo v2 en JSON, permisos por rol en la configuración, estado por parte con «Reintentar», panel del SuperAdmin `platformDashboard`), con el diseño del panel del médico para todos los roles. Vitalia: sus seis paneles sobre la pieza (`src/app/medovit/dashboards/`) y los componentes viejos borrados (`role-dashboard`, `doctor-`, `nurse-`, `employee-`, `patient-`, `platform-dashboard`, `PermissionService`, `WidgetRegistryService`). Corregido en el camino: gráficos vacíos que no decían «sin datos», textos de los gráficos escritos en el código, la tendencia de las citas pegada a «pendientes», el gráfico diminuto tras cambiar el ancho, la carga inicial (los gráficos fuera de la primera página: 1,64 → 1,70 MB, no 3,09) | Capturas de antes y después (`vitalia-web/e2e/paneles.spec.ts`, 6 roles × escritorio y teléfono) **aprobadas por el responsable**; en producción desde el 2026-12-12 (etiqueta `20261212-2306`). Validado en local: librería 388/388 unitarias, lint y vocabulario; Vitalia lint 0 errores, `validate:i18n`, construcción, unitarias 421/421 (8 nuevas de las fuentes de datos), **Playwright 145/145** con la librería 0.2.0 copiada en `node_modules`. No probado: la librería publicada desde GitHub Packages ni las pruebas de navegador de la demo de `amachi-web` (necesitan `platform-boot`) |
| E6a | **Motor CRUD y sus campos** (2026-12-13, rama AMW-009 → `@tuma01/amachi-web` 0.3.0): pieza `crud` (`<amw-crud-template>`, `CrudConfig`, bases de lista y formulario, `OpenApiCrudAdapter`, `getOperationColumn`, `COL_W`), campos (búsqueda en el servidor, dirección, íconos, colores, interruptores, tamaño de datos, redes sociales, archivo, dato con ícono) y lo propio de cada aplicación por `provideRemoteKinds`, `provideIconSets` y `provideInfoFields`; página de países en la demo. En la misma versión: «Iniciar sesión» tras aceptar una invitación cierra la sesión de otra persona abierta en el navegador y abre la entrada con el correo invitado; las imágenes del panel de ajustes van en el paquete | Librería 474/474 unitarias, lint y vocabulario; demo recorrida con Playwright MCP contra la API local (buscar, errores de obligatorios, alta, edición, confirmación y borrado de un país PRUEBA). Adoptada en `vitalia-web` (rama VIT-146, 2026-12-14): sus copias del motor borradas, lo de Medovit en `src/app/medovit/crud/`; unitarias 350/350 (82 pasaron a la librería), lint, i18n, construcción, Playwright 144/145 (la que falla choca con el tope de 50 usuarios del hospital de la base local: dato, no código) y revisión en pantalla. Al adoptarla apareció que registrar los `provide…` desde la configuración de la aplicación metía todo el motor en el paquete inicial (1,70 → 2,30 MB): 0.3.1 (rama AMW-010) los pone en la entrada ligera `@tuma01/amachi-web/crud/providers` (1,73 MB). **Regla**: lo que una aplicación registra al arrancar vive en una entrada ligera, separada de las pantallas |
| E6b | **Administración de la plataforma** (2026-12-14, rama AMW-011 → `@tuma01/amachi-web` 0.4.0; AMA-085; VIT-146): pieza `admin` (organizaciones y su gobierno —administradores, configuración, servicios, servicios contratados, facturas—, geografía, bitácora y SuperAdmins, perfil del SuperAdmin, `invitationRole`) con carga diferida, y en la entrada ligera `admin/providers` lo que la aplicación registra: idiomas de la organización (`ORGANIZATION_LOCALES`), códigos de servicio (`providePlatformServiceCodes`) y tipos de evento de la bitácora (`provideAuditEventTypes`, los de la plataforma primero). Textos de la bitácora escritos con los parámetros que la plataforma envía de verdad. AMA-085: teléfono, WhatsApp y sitio web vacíos son válidos en la organización (antes un 400 al guardar). Vitalia: sus copias borradas, lo de Medovit en `src/app/medovit/admin/` (10 códigos de servicio, 19 tipos de evento clínicos y del hospital); la pantalla de organizaciones genéricas se excluye (Medovit usa la de hospitales). Corregido en el camino: los textos de la bitácora de Vitalia pedían `{{hospital}}`, `{{patient}}` y `{{requestedBy}}`, que la plataforma no envía | Librería 490/490 unitarias, demo 2/2, lint, vocabulario; demo recorrida con Playwright MCP como SuperAdmin (16 pantallas, edición y guardado de una organización). Plataforma: `core-management` 118 pruebas (13 nuevas de validación). Vitalia con 0.4.0 instalada desde GitHub Packages: unitarias 347/347, lint 0 errores, i18n, construcción (inicial 1,74 MB); revisión en pantalla de las 90 rutas del menú del SuperAdmin y del perfil sin errores, y como administrador del hospital la bitácora y las cinco pantallas de alta (la invitación de un médico envía `role: DOCTOR` con su matrícula). **No probado**: Playwright de Vitalia con E6b, Cucumber de la plataforma con AMA-085 y un alta real en la base local (el hospital de pruebas tiene el tope de 50 usuarios lleno). **Queda**: `consent.granted` lo emiten con el mismo nombre y parámetros distintos la plataforma y Vitalia; la solicitud de supresión hecha por la propia persona no trae parámetros; los valores de la bitácora salen como códigos (`IN_PERSON`) |
| E6c | **Administración de la organización** (2026-12-14, rama AMW-012 → `@tuma01/amachi-web` 0.5.0; VIT-147): en `admin`, usuarios, administradores, roles, invitaciones, alta masiva por CSV, bitácora, cumplimiento (supresión, rectificación, centro de privacidad), mis servicios y mis facturas (`ORGANIZATION_ADMIN_ROUTES`, `ORGANIZATION_COMPLIANCE_ROUTES`, `ORGANIZATION_ACCOUNT_ROUTES`), con rutas relativas. Cada aplicación registra en `admin/providers` sus roles (`provideOrganizationRoles`: color, menú «Invitar», alta masiva, página del perfil), su plantilla CSV (`BULK_ONBOARDING_TEMPLATE`) y el ícono de sus servicios. `papaparse` pasa a la aplicación (`peerDependencies`, permitido como CommonJS). Vitalia: copias borradas; roles y plantilla de Medovit en `src/app/medovit/admin/`; conserva las políticas de consentimiento. Corregido en el camino: una prueba de la cola de citas fallaba entre las 00:00 y la 01:01 del hospital (reloj fijado) | Librería 498/498 unitarias (8 nuevas), demo 2/2, lint, vocabulario, construcción. Vitalia: unitarias 347/347, lint 0 errores, i18n (4475 claves), construcción (inicial 1,76 MB); en pantalla como administrador del hospital las 19 rutas, el menú «Invitar» igual que antes, «Editar» abre el perfil de médico, enfermera, empleado, paciente y administrador, plantilla CSV de Medovit y vista previa con filas malas. **No probado**: la demo en el navegador, el detalle de una carga masiva (sin cargas en la base), Playwright de Vitalia y altas reales (tope de 50 usuarios). **Queda**: las etiquetas de rol salen grises (la paleta del motor CRUD no tiene esos colores, previo); la API de la librería en un solo archivo agranda el paquete inicial (~5 KB comprimidos) |
| E5 (plan original) | **Adopción en `vitalia-web`**, una sola vez: instala `0.1.1` (cambia `vt-` por `amw-` en sus plantillas, recupera los estilos del triaje y la clave `no_organization`; quita el aimara de Medovit), `provideAmachiWeb` con la configuración de Medovit, borra los archivos reemplazados; la imagen Docker de la web lee el paquete con un token de solo lectura. Con ella, el panel principal y la mejora de presentación del panel y del marco (corrección del 2026-12-10) | Unitarias de Vitalia, Playwright de entrada por rol y revisión en pantalla con el agente MCP: **la demo igual que antes**, salvo la presentación del panel y del marco, aprobada con capturas de antes y después |
| E6 | Fase 2 con el mismo método (extraer → demo → versión → adopción): motor CRUD, administración de la plataforma, invitaciones, privacidad, componentes | Igual que E2–E5 |
| E7 | **Criterio de éxito**: InverPulse Web arranca con la librería y solo pantallas propias; lo que tenga que copiar de `vitalia-web` es lo que faltó | — |

## Consecuencias

- Una corrección de sesión, seguridad o errores se hace una vez en `amachi-web` y llega a todas las aplicaciones al subir la versión.
- Durante la extracción hay dos copias de las piezas (la de `vitalia-web` y la de la librería) hasta E5; la regla del punto 5 evita que
  se separen.
- La construcción de cada aplicación necesita leer GitHub Packages (token de solo lectura en el CI y al construir la imagen).
- Lo que en `vitalia-web` no hacía nada no se trae (cuatro interceptores, un registro en memoria que crecía sin fin); la lista verificada está en el README de `amachi-web`.
- La demo de Medovit no puede cambiar de aspecto ni de flujo por esta separación (regla «la demo congelada es la base»): E5 se revisa en
  pantalla contra la demo. La única excepción es la presentación del panel y del marco, aprobada por el usuario (corrección del 2026-12-10).
