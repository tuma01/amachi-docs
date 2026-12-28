# ADR-0015: Subdominios de las organizaciones con una sola dirección de vuelta de Keycloak

- **Estado**: Aceptada
- **Fecha**: 2026-12-01
- **Decide**: Juan Amachi
- **Controles ISO 27001**: A.5.15 (control de acceso), A.8.2 (derechos de acceso privilegiado: mínimo privilegio de la cuenta de servicio),
  A.8.5 (autenticación segura), A.8.26 (requisitos de seguridad de las aplicaciones)
- **Completa**: ADR-0006 (BFF y sesión), ADR-0007 (reautenticación para firmar), ADR-0014 (pantalla propia sobre Keycloak)

## Contexto

Cada organización entra por su subdominio (`<código>.medovit.com`; en desarrollo `<código>.localhost:4200`). La revisión visual de
punta a punta del 2026-12-01 encontró que **todo paso que pasa por la página de Keycloak fallaba en el subdominio** con
«Invalid parameter: redirect_uri»: el primer acceso de una cuenta, activar el segundo factor y, lo más grave, **la firma clínica**
(la ventana de reautenticación). Causa: el BFF arma la dirección de vuelta con el host de la petición (`{baseUrl}`) y el cliente
`amachi-bff` de Keycloak solo acepta la dirección general. Keycloak **no admite comodines de host** en las `redirect_uri` (solo al final
de la ruta). La entrada diaria con contraseña (`POST /bff/login`, ADR-0014) no pasa por Keycloak y sí funcionaba.

## Opciones

| Opción | Por qué no / por qué sí |
|---|---|
| Registrar en Keycloak la dirección de cada organización al crearla | La cuenta de servicio de la plataforma necesitaría `manage-clients`, que también permite leer y cambiar los secretos de **todos** los clientes del realm: contra el mínimo privilegio (A.8.2). Además, cada alta tocaría la configuración de seguridad del realm |
| Cookie de sesión del dominio padre (`Domain=.medovit.com`) | Una misma sesión valdría en todas las organizaciones (menos aislamiento) y en desarrollo no funciona (`localhost` no admite cookies de dominio) |
| **Una sola dirección de vuelta y un pase de un solo uso al subdominio** | Keycloak no cambia; la cookie de sesión sigue siendo de un solo host; el patrón es el de los productos con dominio por cliente (Salesforce *My Domain*) |

## Decisión

Se elige **una sola dirección de vuelta** con un **pase de un solo uso**, en el BFF:

1. **Salida.** Una entrada a Keycloak (`/oauth2/authorization/…`) que llega por el subdominio de una organización
   (`SubdomainSignInFilter`) deja en ese subdominio una cookie con un secreto aleatorio (`AMACHI_HANDOFF`, `HttpOnly`, `SameSite=Lax`,
   ruta `/bff/handoff`, 5 minutos). Después redirige la **misma** entrada a la dirección general (`FRONTEND_BASE_URL`) con `return_to=<origen>`
   y `handoff=<SHA-256 del secreto>`. Ambos viajan en la petición sellada y **nunca se envían a Keycloak**.
2. **Vuelta.** Keycloak vuelve a la dirección general, la única registrada. El BFF abre la sesión allí, como siempre, y emite un **pase**:
   - 256 bits al azar, válido 60 s (`bff.handoff-lifetime`);
   - atado al origen del subdominio y al hash del secreto del navegador;
   - en la tabla `BFF_SESSION_HANDOFF` solo se guarda el SHA-256 del pase.

   Después redirige a `<subdominio>/bff/handoff?code=<pase>`.
3. **Canje.** En el subdominio, el BFF **consume** el pase (se borra su fila: un segundo uso, o una segunda instancia del BFF, no lo
   encuentra) y comprueba la vigencia, que el origen es el del pase y que la cookie del navegador da el mismo hash. Entonces invalida
   cualquier sesión previa de ese host, abre una **sesión nueva** con los atributos de la primera y **borra la de la dirección general**.
   Si algo falla, el navegador va a `<subdominio>/login?signIn=failed` y nadie entra.
4. **Cerrar sesión.** El fin de sesión de Keycloak vuelve a la dirección general. Desde un subdominio, el BFF le pide que devuelva el código
   de la organización en `state` (OpenID Connect RP-Initiated Logout 1.0 §2). La aplicación, en `/?state=<código>` y antes de arrancar,
   lleva a la persona a `<código>.<dominio>/login`.
   **Actualización 2026-12-27**: desde la dirección general el BFF manda `state=app`, etiqueta reservada que nunca es una organización. La
   aplicación arranca y lleva a la entrada de donde salió la persona (`/platform/login` o `/login`). Hace falta porque la raíz de esa
   dirección puede mostrar otra página a quien no tiene sesión (en Medovit, la del producto). Por lo mismo, los enlaces de vuelta de
   las páginas de Keycloak llevan a `/login`, no a la raíz.
5. **Qué es un subdominio de organización.** Una sola etiqueta DNS bajo el dominio de las organizaciones, con el esquema y el puerto de la
   dirección general, y fuera de las reservadas (`www`, `app`, `auth`, `api`, `platform`). El dominio se deduce de `FRONTEND_BASE_URL`:
   - `medovit.com` → `medovit.com`;
   - `app.medovit.com` → `medovit.com`;
   - `localhost` → `localhost`.

   Se puede fijar con `bff.tenant-domain` (`BFF_TENANT_DOMAIN`). Ninguna otra dirección se acepta como vuelta (sin redirección abierta).

## Consecuencias

- **Seguridad.**
  - El secreto en la cookie del subdominio ata el pase al navegador que empezó la entrada: un pase de otra cuenta enviado en un enlace no
    mete a nadie en ella (*login CSRF*).
  - El pase dura segundos, sirve una vez y se guarda solo como hash. Robar la tabla no abre ninguna sesión.
  - La sesión del subdominio es nueva (fijación de sesión, ASVS V3.2), y en la dirección general no queda sesión abierta.
  - El realm y los permisos de la cuenta de servicio **no cambian**.
- **Producción.** Nada nuevo que registrar en Keycloak; la única `redirect_uri` sigue siendo `${BFF_PUBLIC_URL}`. Hace falta el registro DNS
  comodín `*.medovit.com` hacia el proxy (ya previsto en la guía de despliegue) y el certificado comodín.
- **La aplicación web** no cambia sus llamadas: solo añade, antes de arrancar, la vuelta al subdominio tras cerrar sesión
  (`signed-out-return.ts`).
- **Comprobado** en el navegador real con Keycloak 26.4 (desarrollo, `hospital-prueba-cochabamba.localhost`):
  - entrada por Keycloak desde el subdominio: vuelve con sesión al subdominio y la dirección general queda sin sesión;
  - firma clínica: la enfermera entró con contraseña, firmó un reporte de turno y la ventana de reautenticación volvió al subdominio;
  - cierre de sesión: vuelve al `/login` del hospital;
  - un pase falso: nadie entra;
  - la entrada desde la dirección general sigue igual.

  Pruebas unitarias del BFF: orígenes, pase (un solo uso, otro navegador, otro subdominio, vencido, sesión previa reemplazada), vuelta y
  cierre de sesión.
- **No probado**: dos instancias del BFF canjeando el mismo pase a la vez (la fila se toma con `SELECT … FOR UPDATE` y `DELETE`).
