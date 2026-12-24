# Internacionalización: análisis y reglas

> §16. Las aplicaciones del ecosistema se venden fuera de su primer país (Medovit empieza en Bolivia). Este documento
> dice, tema por tema, qué depende del país o del idioma, cómo está hoy en el código y qué falta. Revisado en el código
> el 2026-12-14 (amachi-platform, amachi-web, vitalia-api, vitalia-web); lo no comprobado se marca «no verificado».

## 16.1 Principio

**El país y el idioma son datos, nunca código.** Lo que cambia de un país a otro (prefijo telefónico, niveles de la
dirección, documentos, moneda, ley de privacidad) sale de la configuración de la organización o de un catálogo; lo que
cambia con la persona (idioma, formato de fecha) sale de su sesión. Ningún `if (país == BO)`.

Tres niveles, del más fijo al más cambiante:

| Nivel | Qué decide | Dónde vive |
|---|---|---|
| Aplicación | Idiomas que ofrece, país por defecto de los teléfonos, marca | Configuración de la web (`AmachiWebConfig`) y de la API (`app.*`) |
| Organización | Zona horaria, idioma por defecto, país, moneda, ley de privacidad | `TenantConfig` y `Organization` |
| Persona | Idioma de la pantalla y de sus correos | Sesión y atributo `locale` de Keycloak |

## 16.2 Estado por tema

Leyenda: ✅ resuelto · 🟡 en parte · ❌ falta.

| # | Tema | Estado | Cómo está hoy | Qué falta |
|---|---|---|---|---|
| 1 | **Idioma de la pantalla** | ✅ | Librería en es, en, fr; Vitalia en es-ES, en-US, fr-FR (4474 claves con las mismas claves por idioma, `check:i18n`). Un navegador en otro idioma ve el de reserva (`browserFallback`) | Aimara y quechua: los textos nuevos no están traducidos (pendiente del 2026-11-20); decidir si se ofrecen completos o no se ofrecen |
| 2 | **Idioma de la API** (errores, validación, correos) | ✅ | En, es y fr en la plataforma y en Vitalia (2026-12-14, AMA-090, VIT-051); el error sale en el idioma de la pantalla (`Accept-Language`). `MessageBundleParityTest` (plataforma y Vitalia) exige las mismas claves en los tres idiomas. En francés, apóstrofo tipográfico (’): con parámetros, `MessageFormat` borra el recto | Un idioma nuevo de la web lleva sus archivos en la API y su fila en la prueba |
| 3 | **Idioma de Keycloak** (entrada, correos de cuenta) | ✅ | `supportedLocales` es, fr, en; el correo sale en el idioma de la cuenta (atributo `locale`) | Mismo conjunto que la web cuando se añada un idioma |
| 4 | **Zona horaria** | ✅ | Por organización (`TenantConfig.timezone`, ADR-0016); fechas en UTC en la base; la web muestra la hora del hospital (`hospitalDate`) | — |
| 5 | **Formato de fecha y número** | 🟡 | Fechas con el idioma de la sesión (pipe de la organización, máscara del `matDatepicker` por idioma) | No verificado en todas las pantallas: decimales con coma (es, fr) frente a punto (en) en los campos numéricos (peso, dosis); revisar en la pasada visual final |
| 6 | **Teléfonos** | ✅ | E.164 en toda la plataforma (`@PhoneNumber`, `amw-phone-field`, §5.2 y §8.2, 2026-12-14). El campo propone el país de la organización (`organizationCountry()`, amachi-web 0.7.0); sin organización, el de la aplicación (`defaultPhoneCountry`) | — |
| 7 | **Dirección** | ✅ | Niveles geográficos por país (`GeoLevelConfig`) con su nombre por idioma (`GeoLevelLabel`): departamento/provincia/municipio en Bolivia, región/comuna en Chile | Cargar los países de venta con sus niveles antes de abrir cada mercado |
| 8 | **Documento de identidad** | 🟡 | Plataforma: enum fijo `DocumentType` (DNI/cédula, pasaporte, extranjería, licencia, seguridad social, otro). Vitalia tiene además un catálogo `IdentificationType` que el registro del paciente **no usa** | Decidir uno: un catálogo por país (CI y CI extranjero en Bolivia, RUN en Chile, CURP en México, NAS en Québec) con su validación de formato; borrar el que sobre. Hoy un CI boliviano y un RUN chileno son ambos «DNI» |
| 9 | **País de la organización** | ✅ | `Organization.countryCode` (ISO 3166-1 alfa-2, obligatorio, clave foránea a `GEO_COUNTRY.ISO`; 2026-12-14, AMA-091, VIT-052). Una sola regla para todas las altas (pantallas, bootstrap, sectores): `OrganizationCountryRules` (`core-domain`); error en el campo si el país no está en el catálogo. Llega a la web con el perfil (`UserSummary.countryCode`) | Documentos (fila 8) y ley de privacidad (fila 15) por país, cuando se hagan |
| 10 | **Moneda** | 🟡 | `Organization.currencyCode` (ISO 4217): la pedida o, sin ella, la del país según los datos ISO del JDK (`CountryCurrency`); si se edita sin moneda y el país no cambia, se conserva la elegida; un país sin moneda propia (Antártida) la pide. Llega con el perfil (`UserSummary.currencyCode`); la web la usa con `orgCurrency` (amachi-web 0.7.0; el seguro del paciente ya no sale en dólares). El servicio de reserva sigue con su propia moneda (`BookableService.currency`, texto libre) | Validar `BookableService.currency` como ISO 4217 y, sin ella, tomar la de la organización |
| 11 | **Identificador fiscal** | 🟡 | `Organization.taxId` texto libre, único en la plataforma («NIT, RUC, NEQ…») | Validar el formato según el país (fila 9, ya existe) y su nombre en pantalla por país (NIT, RUT, RFC). Pendiente: los formatos se toman de la fuente oficial de cada país (Impuestos Nacionales, SII, SAT, SUNAT, Revenu Québec), no de memoria |
| 12 | **Nombres** | ✅ | Nombre, segundo nombre, apellido y segundo apellido; el segundo apellido es opcional | — |
| 13 | **Unidades clínicas** | 🟡 | Métricas fijas: kg, m, cm, °C, mmHg (la API guarda el peso en kg y la estatura en m) | Correcto para Latinoamérica y Québec. Un cliente de EE. UU. pediría lb, °F e in: convertir solo al mostrar, nunca al guardar. No verificado: unidad de cada tipo de signo vital en el catálogo |
| 14 | **Códigos clínicos** | 🟡 | CIE-10 en el catálogo de diagnósticos (`Icd10Api`); la IA clínica devuelve CIE-10 | No verificado: idioma de las descripciones de la CIE-10 (¿solo español?) y si el catálogo cubre todos los capítulos. Medicamentos y vacunas son catálogos propios, no por país |
| 15 | **Ley de privacidad** | 🟡 | `core-privacy` sigue Ley 25 (Québec), GDPR e ISO 27701: consentimiento, acceso, rectificación, supresión, incidentes en 72 h, responsable de privacidad (`seguridad/cumplimiento.md` §14) | Mapa por país de venta: Bolivia (Constitución art. 21 y 130, sin ley general de datos; ley del ejercicio profesional médico para la historia clínica), Perú (Ley 29733), Chile (Ley 21.719), México (LFPDPPP), Colombia (Ley 1581), Brasil (LGPD). Plazos de respuesta y de conservación de la historia clínica distintos por país: hoy son configuración global |
| 16 | **Correos y plantillas** | ✅ | La invitación (antes solo en español y con «48 horas» fijo) usa claves `mail.invitation.*` en el idioma de quien invita, también en el alta masiva, con la duración real del enlace (`InvitationMailTemplateTest`). Los avisos llegan escritos por quien los manda (reserva: es, en, fr) | — |

## 16.3 Hallazgos a corregir primero

Errores que se ven hoy, sin esperar a un segundo país:

1. **Montos del seguro en dólares** (`vitalia-web`, `patient-insurance.component.ts`): `| currency` sin código. **Corrección:**
   `defaultCurrency` en la configuración de la web (`amachi-web` 0.6.1, AMW-016), que entrega `DEFAULT_CURRENCY_CODE` de
   Angular; Medovit declara `defaultCurrency: 'BOB'` (VIT-149). **Corregido.** Cuando exista la moneda de la organización
   (fila 10), cada monto llevará la suya.
2. **Campo «moneda» del país que no se guarda** (`amachi-web`, `countries-crud.config.ts`): la API (`CountryDto`) no lo
   tiene. **Corregido** en 0.6.1: quitado de la pantalla; la moneda irá en la organización (fila 10).
3. **Errores del servidor en inglés con la pantalla en francés** (fila 2). **Corregido** (AMA-090, VIT-051). En el camino: el
   archivo «inglés» de seguridad de Vitalia tenía 7 claves en español que nadie usaba (borradas).

## 16.4 Orden propuesto

1. Hallazgos de §16.3.
2. País de la organización (fila 9) y, de él, moneda (10), teléfono por defecto (6) e identificador fiscal (11). **Hecho** salvo el
   identificador fiscal (2026-12-14, AMA-091, AMW-017, VIT-052, VIT-150).
3. Documento de identidad por país (8).
4. Ley de privacidad por país (15): plazos y conservación como configuración de la organización, no globales.
5. Idiomas: francés en la API (2); aimara y quechua completos o retirados (1).

Cada punto que se haga se marca ✅ en §16.2 con su fecha y su rama, y su regla pasa al estándar del área (§5 o §8).

### Identidad de la organización (decidido el 2026-12-15; 1, 3 y 4 hechos el 2026-12-17, 2 pendiente)

1. **Identificador fiscal único por país**: único (`COUNTRY_CODE`, `TAX_ID`), no en todo el sistema como hoy
   (`UK_ORGANIZATION_TAX_ID`). **Hecho** (AMA-093, VIT-053).
2. **Un identificador fiscal = una organización**; sus sedes van dentro de ella, nunca como otra organización con el mismo número.
   Falta analizar el modelo de sedes (dirección, teléfono, agenda y personal de cada una).
3. **El nombre se puede repetir**; el código, no. Al crear una con un nombre que ya existe en el país se avisa, sin bloquear.
   **Hecho** (AMA-094, AMW-019 → 0.9.0, VIT-153): `GET /organizations/same-name` (mismo país, sin distinguir mayúsculas) y
   `RepeatedOrganizationName.saveChecked` en la web; al editar solo avisa si cambió el nombre o el país; si la consulta falla, guarda.
4. **La lista de la entrada distingue las de igual nombre** con su ciudad («Hospital Lima — Miraflores»). **Hecho** (AMA-094):
   `Tenant.locality` = la ciudad escrita en la dirección, si no el municipio, si no la provincia.

## 16.5 Reglas para lo nuevo

- **El país se pregunta primero y una vez** (`organizationCountryFields()` y `form.country`, `@tuma01/amachi-web` 0.8.0): moneda,
  teléfonos y dirección empiezan en él y se pueden cambiar. Un teléfono puede ser de cualquier país (WhatsApp).

- Todo texto visible es una clave de traducción, en todos los idiomas de la aplicación (`check:i18n`).
- Todo teléfono en E.164 (§5.2, §8.2).
- Toda fecha y hora en UTC al guardar y con la zona de la organización al mostrar (ADR-0016).
- Todo monto con su código de moneda ISO 4217, escrito como en el país de la organización y en el idioma de la persona («Bs 1.234,50»): `| orgCurrency` (la de la organización) o `| orgCurrency: código` (la del registro);
  nunca `| currency` sin código.
- Toda organización nueva lleva su país (`countryCode`); un sector que crea organizaciones aplica `OrganizationCountryRules`.
- Toda medida se guarda en unidades del SI; la conversión, si la hay, es solo de la pantalla.
- Nada que dependa del país se escribe como constante: catálogo o configuración de la organización.
