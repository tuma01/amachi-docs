# ADR-0016: Las pantallas muestran y leen las horas con el reloj de la organización

- **Estado**: Aceptada
- **Fecha**: 2026-12-03
- **Decide**: Juan Amachi
- **Controles ISO 27001**: A.8.15 (registros con hora fiable y comparable), A.8.17 (sincronización de relojes), A.8.26 (requisitos de
  seguridad de las aplicaciones: integridad de lo que se registra)
- **Completa**: ADR-0011 (regla de tiempo), que fijó la regla del lado del servidor

## Contexto

La ADR-0011 dejó el servidor correcto: los instantes se guardan en UTC y el día lo pone la organización (`TenantConfig.timezone`).
Las pantallas no seguían esa regla: mostraban cada hora y leían cada hora escrita en un formulario **con el reloj de la
computadora**. La revisión visual de la demo (2026-12-03) lo encontró en la agenda: en una computadora con otra zona, Admisión veía
ocupadas las 08:00 cuando la cita era a las 09:00, y las 09:00 libres (se podía agendar dos veces); la reserva pública decía
«cancelar hasta las 04:00» en vez de las 05:00. Una enfermera que trabaja desde otra zona, un médico de viaje o un servidor de
pruebas en UTC ven otra hora que la del hospital, y lo que escriben (la hora de una dosis, de un ingreso) se guarda corrido.

En un registro clínico, la hora es parte del dato: una dosis «a las 09:00» tiene que ser las 09:00 del hospital para todos.

## Decisión

1. **Toda hora en pantalla es la de la organización**, desde cualquier computadora. La zona se lee una vez por sesión
   (`GET /appointments/timing-policy` en Vitalia, que el paciente y el empleado también pueden leer porque no tiene datos
   personales) antes de abrir cualquier página de la organización (`hospitalClockGuard`), y vive en un solo lugar
   (`hospitalZone()` en `shared/utils/hospital-time.ts`). En las páginas de la plataforma no hay organización: se usa la zona de la
   computadora.
2. **Se muestra con la pipe `hospitalDate`**, nunca con `date`: es la `DatePipe` de Angular con el desfase de la organización
   **calculado para cada fecha**. La `DatePipe` solo acepta un desfase fijo («-0400»): uno fijo para toda la aplicación mostraría
   mal las fechas del otro período en una zona con horario de verano (Chile, Québec). Una fecha sin hora (`yyyy-MM-dd`) no lleva
   zona. Lo que se formatea con date-fns usa `LanguageService.formatInstant` (instante) o `formatDate` (día de calendario).
3. **Se lee con el reloj de la organización**: el valor de un campo de fecha y hora se convierte con `fromLocalDateTimeInput` /
   `fromHospitalDateTimeInput`, nunca con `new Date(valor)`; el valor inicial («ahora») sale de `nowDateTimeInput()`. Un día
   elegido en un calendario empieza a la medianoche de la organización (`hospitalMidnight`).
4. **Los calendarios y gráficos** (FullCalendar, ApexCharts) dibujan en UTC con la hora de la organización (`toWallUtc`) y lo que
   devuelven (rango visible, hueco elegido) vuelve al instante real (`fromWallUtc`). Esas fechas desplazadas nunca se envían al
   servidor.
5. **«Hoy», el turno de enfermería y los resúmenes** se cuentan en el día de la organización: los paneles envían su zona, no la de
   la computadora.

## Alternativas descartadas

- **Desfase fijo en `DATE_PIPE_DEFAULT_OPTIONS`**: no toca las plantillas, pero falla en las zonas con horario de verano.
- **Una biblioteca de zonas (date-fns-tz, Luxon)**: `Intl.DateTimeFormat` del navegador ya da el desfase de cualquier zona IANA;
  una dependencia más no aporta nada.
- **Pedir que la computadora esté en la zona del hospital**: fue la medida provisional de la demo. No sirve para el trabajo
  remoto ni para un servidor de pruebas.

## Consecuencias

- Una plantilla nueva usa `hospitalDate`; un formulario nuevo con fecha y hora usa las funciones de `iso-date.ts` y
  `hospital-time.ts`. La revisión de código lo vigila; falta una regla de lint que prohíba `| date`.
- Las pruebas fijan la zona de la organización (`setHospitalZone`) y escriben los valores esperados para ella, nunca para la
  computadora que las corre.
- La reserva pública no tiene sesión: muestra las horas que el servidor ya da con la zona del hospital (franjas «09:00») y el
  plazo de cancelación con el desfase de la propia reserva.
