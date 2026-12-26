# Estándar de frontend (Angular)

> Parte de la arquitectura del ecosistema (`../ARQUITECTURA.md`). Conserva su numeración (§8).

## 8. Frontend

### 8.1 Estructura (`src/app/`)
- `api/` (generado) · `core/` (servicios, guards, interceptores, auth, i18n) · `platform/` (SuperAdmin) · `tenant/`
  (roles de la organización) · `public/` (páginas sin sesión) · `shared/` (componentes, directivas, utils, estilos).
- Todo componente reutilizable en `shared/components/` (exportado en su `index.ts`); utilidades puras en
  `shared/utils/` con su `.spec.ts`.

### 8.2 Motor CRUD (lista / alta / edición)
- 5 archivos en una carpeta en plural: `{x}.routes.ts`, `{x}-crud.config.ts`, `{x}-list|add|edit.component.ts`.
- Piezas: `CrudTemplateComponent`, `CrudBaseComponent`, `CrudBaseAddEditComponent`, `OpenApiCrudAdapter`,
  `getOperationColumn`.
- Formularios declarativos en el config (`required`, `min/max`, `pattern`, `hint`, `icon`, `unit`, `optionsLoader`,
  `emptyText`, `remote`); los campos anidados (`person.firstName`) se reconstruyen solos al guardar.
- **Guardar nunca se desactiva por un formulario inválido**: al pulsarlo se marca cada campo con qué falta. Solo se
  desactiva mientras se envía o cuando la acción no aplica (y entonces se explica por qué).
- **Errores del servidor en su campo** (`markServerFieldErrors`) y **un error se muestra una sola vez**
  (`ownErrorMessage()` cuando la pantalla muestra el suyo).
- **Un error del servidor no bloquea para siempre**: el formulario hace `clearServerFieldErrors(form)` antes de comprobar si es
  válido; corregir un campo puede resolver el error de otro. Sin conexión, el mensaje dice que es la conexión.
- **Internet que se corta al cargar**: toda aplicación incluye `boot-guard.js` de `amachi-web` en su `index.html`; la librería avisa
  cuando una página del menú no llega. Nunca se deja a la persona mirando el logo.
- **Ninguna entrada de menú lleva a una página vacía**: lo que no tiene contenido no se ofrece.
- **Encabezado**: las acciones secundarias y, al final, el botón principal, juntos a la derecha (`headerActions` /
  `listHeaderActions`); toda página de menú lleva su ícono (`[type]="1"`).
- **Desactivar, no solo avisar**: una pantalla no ofrece una acción que el servidor rechazará (espejo de la regla).
- Unidad **dentro** del campo (`unit`), nunca en la etiqueta.
- Un select vacío dice por qué (`emptyText`).
- `<form>` sin `[formGroup]`: `(ngSubmit)` no se emite y el navegador **recarga la página** → `(submit)` con
  `preventDefault()` o un `FormGroup`.
- Datos asíncronos que lee una plantilla "trasplantada" (`preGridTemplate`) → `signal` (si no, NG0100).
- Fechas: todo `matDatepicker` con la directiva de máscara del idioma.
- **Teléfonos: `amw-phone-field`** (`@tuma01/amachi-web/phone`; en el motor CRUD, `type: 'phone'`): país con su bandera y su código, y
  el número; el valor del formulario es E.164 (`+59171234567`) y la validación es la misma que la de la API (libphonenumber). El país
  inicial sale de `defaultPhoneCountry` de la configuración de la aplicación (Medovit: `BO`) o del idioma del navegador. Para mostrar un
  número, la pipe `amwPhone`. Nunca un `pattern` propio para teléfonos. Bajo el número, el campo muestra cuántos dígitos lleva el país
  elegido y un móvil de ejemplo de los datos oficiales de numeración («8 dígitos. Ej.: 71234567»), y el error los repite: quien no
  conoce el formato de otro país lo ve sin buscarlo (2026-12-19).

### 8.3 Datos grandes — siempre en el servidor

| Caso | Template |
|---|---|
| Lista | `OpenApiCrudAdapter.getPaginated` + `table.serverSide` + `searchField: 'query'` (+ `baseSearchDto` para un filtro fijo, `sortBy`) |
| Autocompletado de catálogo | `serverAutocomplete()`: debounce 400 ms, mínimo 2 letras, la consulta nueva cancela la anterior |
| Elegir un registro en un formulario | `RemoteAutocompleteComponent` o campo `type: 'remote'` con `pagedRemoteSource(...)` |
| Cascada (país → región → ciudad) | `parentCascade(...)`: pide solo los hijos del valor elegido |
| Panel / KPIs | Un endpoint de resumen con conteos en el servidor (número fijo de consultas) |
| Varias secciones en una pantalla | `PagedSection<T>`: cada sección es su propia página del servidor |
| Calendario | Solo el rango visible, con tope y aviso si se supera |

- Una entidad que crece: su adaptador declara **solo** `getPaginated`; sin `table.serverSide`, falla explícitamente en
  vez de descargar todo.
- Catálogos cerrados y chicos (< 50 por naturaleza) pueden filtrarse en el navegador.

### 8.4 i18n
- Un JSON por idioma, **siempre sincronizados** (validador `npm run validate:i18n` en CI). Ninguna clave sin traducción
  en todos los idiomas; ningún texto visible sin clave (tooltips incluidos).
- Raíz `menu` solo para la navegación (el sidebar agrega el prefijo `menu.`; en los `*-menu.json` el `name` nunca lo
  lleva). Singular/plural con dos claves (`x`, `x_one`).
- Menús por rol en `src/assets/menus/*-menu.json` (`link` | `sub` | `group`; entrada de edición con
  `"visible": false`; rol aditivo con `"requiredRole"`).

### 8.5 UI y navegación
- Contenedor raíz sin padding propio; **3 tipos de encabezado** (lista, detalle, panel) de `_page-layout.scss`; todas
  las páginas empiezan en la misma posición con el mismo ancho.
- Estilos globales en `src/styles/custom/` (formularios, diálogos `.vt-dialog`, avisos en línea `.vt-inline-notice`
  con niveles, celdas `.tc-*`, paleta de colores con nombre). Prohibido `:global()` y estilos ad-hoc por componente.
- Responsivo con breakpoints únicos (móvil ≤ 600, tablet ≤ 1024); ninguna página con desplazamiento horizontal.
- **Presentación única** (2026-12-19): todas las pantallas se ven igual, en especial en el teléfono. Margen de página, tarjeta y
  radios tienen **un solo lugar**, las variables de `amachi-web` (`styles/custom/_page-layout.scss`): `--amw-page-gutter`
  (32 px; 20 px en el teléfono, elegido por el usuario el 2026-12-19), `--amw-card-border`, `--amw-card-radius` (12 px), `--amw-radius-sm` (8 px),
  `--amw-card-inner-padding`, `--amw-card-padding` y `--amw-block-gap`. Una pantalla nunca escribe un margen exterior, un radio
  ni un borde de tarjeta propio: usa las variables y las plantillas (`.page-content` dentro del marco; `<amw-standalone-page>` +
  `.amw-sheet` para impresión, reserva pública, ayuda y entrada (hoja con borde en la computadora; en el teléfono sin
  recuadro visible, solo el margen común; la entrada tampoco lleva recuadro en el teléfono); `.amw-card`, `.amw-empty`, `.page-header`;
  `.amw-master-detail` para lista + detalle, en columna en el teléfono). Los diálogos usan `--amw-dialog-padding` (24 px; 20 px en
  el teléfono), también los de Material. Las grillas usan
  `minmax(0, …)`. La prueba `vitalia-web/e2e/movil.spec.ts` recorre cada pantalla de cada rol en un teléfono y falla si el
  contenido no empieza y termina en el margen o si un recuadro usa otro radio.
- **Formularios en el teléfono** (2026-12-19, `amachi-web`): el mensaje de ayuda o de error de un campo ocupa su lugar y nunca se monta
  sobre el campo siguiente (regla global de `_forms.scss`); al guardar con errores, `focusFirstInvalid()` (`@tuma01/amachi-web/crud`)
  lleva la pantalla al primer campo con error y le da el foco (ya lo hace el motor CRUD; un formulario propio lo llama después de
  `markAllAsTouched()`). Un icono nunca se encoge al lado de un texto largo.
- **Al cambiar de pantalla se vuelve arriba**: la directiva `amwScrollTopOnNavigation` (`@tuma01/amachi-web/shell`) va en el
  elemento que se desplaza (el marco, `<amw-standalone-page>`, el portal de reservas); solo actúa si cambia la ruta, no sus parámetros.
- **Un dato raro pero posible se pregunta, no se rechaza** (2026-12-24): una cita fuera del horario del médico pide confirmación con lo que
  él atiende ese día (`shared/utils/working-hours.ts` de Vitalia). Lo imposible sí se rechaza en el campo: un hecho ya ocurrido (traslado,
  dosis) no es futuro ni anterior al ingreso, y la fecha escrita es la que se guarda.
- Una `mat-card` dentro de `.page-content` usa el borde y el radio comunes, sin sombra. El diálogo de confirmación muestra, si se le
  da, una segunda línea con lo que la persona decide (`itemDetail`, p. ej. día y médico de una cita).
- Feedback completo: cursor y hover en lo clicable, spinner mientras carga, estado vacío, tooltips traducidos.
- **Navegación por rol**: cada rol tiene su área (`/admin`, `/<rol>`…); un componente compartido se monta en una ruta
  espejo con `backRoute`; nunca navegar al área de otro rol.
- **Sitio público por país o mercado** (cuando aplica): el país/mercado en la URL (`/reservar/bo`, `/mercados/us`),
  un país por defecto configurado por el SuperAdmin, sin listados masivos hasta que el visitante busca.

### 8.6 Construcción: `ng build` tiene que terminar

- **`@angular/build` fijado en `21.2.13`** (versión exacta, sin `^`) mientras se use Angular 21. Desde la 21.2.14 la construcción
  termina el paquete pero el proceso no se cierra nunca: queda abierto el servicio de esbuild (angular/angular-cli#33497 y #33894,
  cerrado sin arreglo). En local parece lento; en CI el trabajo gira hasta su límite. Al subir de versión (Angular 22) se comprueba
  que `npm run build` vuelve solo al indicador antes de quitar el fijado.
- **Avisos de seguridad con el fijado puesto**: las piezas internas de `@angular/build` se corrigen con `overrides` en `package.json`,
  usando las versiones que trae la última 21.2.x (`npm view @angular/build@<versión> dependencies`), sin tocar `esbuild`. Al quitar el
  fijado se quitan también los `overrides`. Se arregla con `npm audit fix`, nunca con `--force`; `npm audit --omit=dev` tiene que dar 0.
- **Nunca dos componentes con `styles` en línea idénticos** (provoca el mismo bloqueo): los estilos compartidos van a un archivo común
  con `styleUrl`. Lo comprueba `npm run check:inline-styles` en el CI.
- Todo flujo de CI del frontend lleva `timeout-minutes` y `NG_CLI_ANALYTICS=false`: un paso que se queda esperando falla con su
  registro en lugar de girar sin fin.

### 8.7 Pantallas visuales: siempre una plantilla (2026-12-23)

Ninguna página trae diseño propio. Lo que hay que ver de un vistazo sale de una de estas piezas de `amachi-web`; si falta algo, se amplía
la pieza para todas las aplicaciones:

| Qué se muestra | Pieza | La aplicación da |
|---|---|---|
| Lista para buscar y editar | `amw-crud-template` | `CrudConfig` |
| Lo que pasa ahora o una colección (cifras, filtros, columnas o tarjetas) | `<amw-board-page>` (`/board`) | `BoardConfig` y, si también hay lista, su `CrudConfig` |
| Solo la fila de cifras | `<amw-stats>` (`/board`) | `BoardStat[]` |
| Una semana por persona (turnos, reservas) | `<amw-roster>` (`/board`) | `RosterRow[]`, `RosterEntry[]` y sus tipos |
| Un registro completo | `<amw-record-view>` (`/shell`) | `RecordHead` y `RecordSection[]` |

- La configuración va en su archivo (`shared/boards/x.board.ts`, funciones puras con prueba) y la reutilizan todos los roles que ven lo mismo.
- «No se pudo leer» nunca se muestra como «no hay» ni como 0.
- Un tablero busca, filtra y cuenta en lo que tiene: lo lee completo (`readAll`, en Vitalia `shared/boards/board-look.ts`) o, si es un historial
  sin fin, el servidor entrega primero lo que falta hacer. Nunca se corta en silencio lo pendiente.
- Lo que cambia pocas veces al día se vuelve a leer cada varios minutos (`refreshMs`), no cada 30 segundos.
- Una acción con pocos datos usa el diálogo por configuración (en Vitalia, `FormDialogService`: `ask(pregunta, paso, …)`): campos, reglas y
  textos como datos. No se escribe un diálogo por acción. En el teléfono, un campo por fila.
- La misma pantalla para varios roles es un componente con parámetros (`DayQueueComponent`: médico, ambulatorio, telemedicina, enfermería).
- Una entrada del menú o ruta que depende del **cargo** y no del rol (farmacéutico, laboratorista) se protege con `requiredGrant`; la aplicación
  dice qué cargos dan cada permiso con `PERSON_GRANTS`. El servidor lo comprueba siempre por su cuenta.
- El color acompaña a un texto o ícono, nunca es la única señal.

**Lecturas de un tablero (2026-12-25):**

- Lee todas las páginas (`readAll`; `readUntil` si basta hasta una fecha): busca y cuenta en lo que tiene, y lo que falta parece no existir.
- Antes de la primera lectura buena no enseña ceros. Un aviso de seguridad (alergias) que no se pudo leer lo dice y ofrece reintentar.
- Los días se cuentan por el calendario de la organización (`hospitalDay`, `organizationToday`), nunca por bloques de 24 h ni por el reloj del navegador.
- Mientras un diálogo guarda no se puede cerrar, tampoco con la X. Si se guardó solo una parte, lo guardado se bloquea y al cerrar se vuelve a leer.
