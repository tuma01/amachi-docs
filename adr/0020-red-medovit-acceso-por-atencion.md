# ADR-0020: Red Medovit, historia compartida con acceso «por atención»

- **Estado**: Aceptada (2026-12-18)
- **Fecha**: 2026-12-18
- **Decide**: Juan Amachi
- **Aplica a**: Vitalia (Medovit). Es el primer caso de datos de una persona compartidos entre organizaciones de la plataforma; otro sector
  que lo necesite sigue la misma forma.
- **Controles ISO 27001**: A.5.15 (control de acceso), A.5.34 (privacidad y protección de datos personales), A.8.15 (registro de
  actividad), A.8.3 (restricción del acceso a la información)
- **Ley 25 (Québec)**: art. 12 (uso para el fin con que se recogió), art. 27 (derecho de acceso: quién consultó), art. 8.1 (información a
  la persona)
- **Documento funcional**: `vitalia-web/docs/modules/red-medovit.md`

## Contexto

Medovit es una red de hospitales independientes en una sola base (`vitalia_db`, una fila por organización con `@TenantId`). La identidad
(`Person`) ya era única en la red y el expediente (`Patient`) era de cada hospital. La historia de otro hospital solo se abría con un
consentimiento explícito `DATA_SHARING` o con un acceso de emergencia. En la práctica casi nadie lo daba, cada hospital volvía a inscribir a
la persona y el médico no veía alergias ni internaciones anteriores.

La idea del producto, según el usuario: los hospitales de la red gestionan a sus pacientes y usan, con permisos, lo pertinente de una
persona que ya está en la red (visitas, altas, alergias), sin inscribirla dos veces. No es una app aislada para un solo hospital.

Opciones evaluadas:

1. **Solo con consentimiento** (lo que había): seguro, pero casi nunca se usa.
2. **Siempre abierta en la red**: útil, pero cualquier usuario de cualquier hospital vería la historia sin motivo. No cumple el art. 12 ni
   A.5.15.
3. **Por atención** (elegida): se abre solo mientras el paciente es atendido en el hospital que consulta, como el modelo «treatment
   relationship» de Epic Care Everywhere y del DSQ de Québec.

## Decisión

1. **Identidad única en la red.** Al registrar, Admisión busca a la persona por documento **y** fecha de nacimiento
   (`POST /clinical/patients/network-identity`). El documento se busca por su índice ciego. Si la fecha no coincide, la respuesta es «no
   está». Si está en la red, se cargan sus datos de identidad y el expediente nuevo se crea sobre la misma `Person`. Cada búsqueda queda en
   la bitácora (`NETWORK_IDENTITY_LOOKUP`).
2. **Regla «por atención»** (`NetworkAccessService.decide`), en este orden:
   - Una emergencia abierta por ese profesional (4 horas, con justificación) abre la red.
   - Si el paciente se negó, la red queda cerrada.
   - Un consentimiento `DATA_SHARING` vigente abre la red.
   - Una atención abierta en el hospital que consulta abre la red: cita en curso, urgencia, internación o nota sin firmar.
   - En cualquier otro caso, la red queda cerrada.
3. **Quién ve el contenido**: solo el médico y la enfermería. El administrador ve que existe expediente en otros hospitales y cuántos son,
   nunca el contenido.
4. **Solo lo firmado** cruza de hospital: notas firmadas, recetas firmadas, altas firmadas, diagnósticos de notas firmadas, observaciones
   finales. Cada dato dice su hospital, su fecha y quién lo firmó.
5. **Resumen de la red** (`GET /patients/{id}/network-summary`). Muestra, en este orden: alergias, problemas activos, medicamentos
   vigentes, internaciones con su alta, últimas visitas, antecedentes y grupo sanguíneo.
6. **Registro de accesos** (`MED_NETWORK_ACCESS`, una fila por profesional, paciente y motivo, sin repetir dentro de la misma hora). El
   paciente lo ve en su portal: cuándo, qué hospital, si fue médico o enfermería y por qué.
7. **Negativa del paciente** (`MED_NETWORK_PREFERENCE`, auditada con Envers). Se registra en dos lugares:
   - El paciente la registra en su portal.
   - Admisión, el médico o la enfermería la registran en nombre del paciente, porque muchos pacientes no tienen correo ni portal.

   La negativa cierra la red salvo emergencia.
8. **El paciente ve siempre su propia historia** de todos los hospitales en su portal. Esa lectura no pasa por la regla ni deja registro.

## Consecuencias

- La red se usa en el trabajo diario sin pedir nada al paciente, y el acceso queda limitado al tiempo en que el paciente se atiende en ese
  hospital.
- Toda lectura de otro hospital deja una fila que el paciente puede ver. El registro de accesos es parte del producto, no solo de la
  auditoría.
- Las tablas nuevas entran en la supresión por persona (`PersonalDataEraser`) cuando se borre la identidad: **pendiente**, se revisa con
  la supresión de Vitalia.
- No está hecho todavía: un módulo del portal «Mi historia en el teléfono» con todas las internaciones de todos los hospitales, que el
  usuario dejó para después de la gestión hospitalaria.
- La búsqueda en la red solo se ofrece en el alta del administrador (`/admin/patients/add`), la única pantalla de registro que hay hoy.
