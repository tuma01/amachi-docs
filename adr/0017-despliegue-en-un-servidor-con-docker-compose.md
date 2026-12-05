# ADR-0017: Despliegue en un servidor con Docker Compose y una sola puerta de entrada

- **Estado**: Aceptada
- **Fecha**: 2026-12-05
- **Decide**: Juan Amachi
- **Controles ISO 27001**: A.8.9 (gestión de la configuración), A.8.13 (copias de seguridad), A.8.20 (seguridad de las redes),
  A.8.21 (seguridad de los servicios de red), A.8.24 (uso de la criptografía), A.8.32 (gestión de cambios)
- **Completa**: ADR-0006 (BFF y sesión), ADR-0015 (subdominios con una sola vuelta de Keycloak)

## Contexto

La primera aplicación de sector (Vitalia, marca Medovit) sale a un servidor propio: un VPS de 8 GB y 2 vCPU (Hostinger, Campinas, el más cercano
a Bolivia), dominio `medovit.com` en Cloudflare con un subdominio por hospital. No existía ninguna imagen ni compose de producción: el único
compose de «staging» levantaba Keycloak con `start-dev` para una demo en una sola computadora, y la configuración de Nginx de la guía nunca se
había ejecutado. Las piezas son cinco (web, BFF, API, Keycloak, MySQL) y tienen que llegar a Keycloak por el **mismo nombre que el navegador**
(`https://auth.medovit.com`): el emisor de los tokens debe coincidir, y la API crea las cuentas por la API de administración de ese mismo
servidor (`OidcProperties.serverUrl()` sale del emisor).

## Opciones

| Opción | Por qué no / por qué sí |
|---|---|
| Kubernetes o un PaaS (App Platform, etc.) | Coste y complejidad desproporcionados para un servidor; el PaaS no deja controlar la entrada (subdominios comodín, `/admin` cerrado) |
| Construir en el servidor desde el código | El servidor necesitaría Maven, Node, el BOM privado y acceso a cuatro repositorios privados; compilar en 8 GB compite con la aplicación |
| Llegar a Keycloak por la IP pública (vuelta por internet) | Depende de que el proveedor permita el «hairpin»; el tráfico interno saldría y volvería por la puerta pública, donde `/admin` está cerrado |
| **Docker Compose, imágenes construidas en la computadora y enviadas por SSH; Nginx con una entrada pública y otra interna** | Un solo archivo describe el servidor; la versión es una etiqueta; volver atrás es cambiar la etiqueta |

## Decisión

1. **Una imagen por pieza**, construida con el código ya fusionado: `medovit/api` y `medovit/bff` (JRE 25, sin root, memoria por el límite del
   contenedor), `medovit/web` (Angular compilado sobre Nginx) y `medovit/keycloak` (`kc.sh build` para MySQL, tema del sector y realm de
   producción de la plataforma dentro; el realm no lleva secretos). Viajan con `docker save`/`scp`/`docker load`; la etiqueta va en el `.env`.
2. **Docker Compose** (`vitalia-api/deploy`) con límites de memoria por servicio, logs con tope de tamaño y salud de cada pieza. Solo Nginx
   publica puertos (80 y 443); MySQL, Keycloak, la API y el BFF quedan en la red interna. La API confía en la organización que envía el BFF
   (`APP_TENANT_TRUST_HEADER=true`) porque solo el BFF la alcanza.
3. **Nginx con dos entradas en el mismo contenedor**: la **pública** (puertos 8080/8443 del contenedor, publicados como 80/443) responde
   **403 a `/admin` de Keycloak**; la **interna** (443 del contenedor, no publicada) la usan los otros contenedores, que llegan a
   `medovit.com` y `auth.medovit.com` por **alias de red** sin salir del servidor y con el mismo certificado. Un nombre desconocido o la IP a secas
   se cierran sin respuesta; `www` redirige al dominio principal (si no, sería un «hospital www»).
4. **Certificado comodín** de Let's Encrypt por el desafío DNS de Cloudflare (`certbot/dns-cloudflare`, token con permiso solo de DNS de la zona),
   renovado por un contenedor y releído por Nginx cada 6 horas.
5. **Secretos generados en el servidor** (`generar-secretos.sh`): todas las claves al azar, `.env` con permisos 600, nunca impresas ni enviadas;
   una base y un usuario de MySQL por pieza. La consola de Keycloak (`KC_HOSTNAME_ADMIN`) y MailDev solo por túnel SSH.
6. **Copia diaria** de las tres bases (14 días) en una carpeta del servidor, que el responsable baja a otro sitio. Los datos personales van
   cifrados en la base (SEG5): la copia no sirve sin las claves, que se guardan aparte.
7. **Ensayo obligatorio en la computadora** antes de cada cambio del despliegue: la misma pila con `medovit.localhost` (los navegadores lo resuelven,
   con sus subdominios, a la propia computadora), una autoridad de certificación propia y MailDev.

## Consecuencias

- Desplegar una versión = construir, enviar y `docker compose up -d`; volver atrás = etiqueta anterior (una migración aplicada no se deshace sola).
- Todo en un servidor: si se pierde, se pierde todo lo que no se bajó (copias fuera del servidor, `.env` en el gestor de contraseñas). Un segundo
  servidor o una base gestionada son el paso siguiente cuando haya hospitales reales usándolo a diario.
- El ensayo encontró un error real antes de llegar al servidor: el SuperAdmin pedía la política de horario de un hospital que no tiene (403 y aviso
  «Acceso prohibido» en el panel de la plataforma); corregido en la web.
- No verificado al aceptar esta decisión: el certificado real con Cloudflare y su renovación, el correo con el proveedor real, restaurar una copia
  y el rendimiento con muchos usuarios a la vez en 2 vCPU.
