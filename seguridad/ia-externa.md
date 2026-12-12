# Inteligencia artificial de un proveedor externo

> Regla común del ecosistema para toda función que envía datos de una organización cliente a un modelo de IA de un
> tercero (hoy: el asistente clínico de Vitalia con Anthropic). Lo que cada aplicación pone en su contrato con el cliente
> está en su propia documentación (Vitalia: `vitalia-web/docs/legal/anexo-ia-contrato-hospital.md`).

## 1. Por qué es un caso aparte

Cada llamada al modelo **saca datos de nuestro servidor** y los envía a otra empresa, a menudo en otro país. Para la
Ley 25 (Québec) es una **comunicación a un tercero fuera de Québec**: exige una evaluación de los factores relativos a la
privacidad (EFVP, art. 17) y un contrato con el proveedor. Para la ISO 27001 es un **proveedor que trata información**
(A.5.19 – A.5.23). Para el cliente es además un **costo por uso** (cada llamada se paga al proveedor).

## 2. Reglas técnicas (las cumple el código)

| Regla | Control |
|---|---|
| **Servicio que se activa por organización** (catálogo de servicios de la plataforma). Apagado por defecto: ninguna organización envía datos sin haberlo contratado | A.5.15 · Ley 25 (finalidad) |
| **Datos mínimos**: al modelo solo va lo necesario para la tarea, nunca el nombre, el documento, el contacto ni otro identificador directo de la persona | A.8.11 · Ley 25 (minimización) |
| **Solo los roles que lo necesitan piden una sugerencia** (en Vitalia: médico y enfermería), con `@PreAuthorize` y la comprobación del servicio contratado | A.5.15, A.8.3 |
| **Sugerencia, nunca decisión**: el resultado se muestra como sugerencia para un profesional, que decide | Ley 25 (art. 12.1, decisión automatizada) |
| **Registro de cada consulta** en la base de la organización (quién, cuándo, modelo, tokens usados, resultado o error), sin escribir en los logs el texto que el modelo devuelve | A.8.15 |
| **Sin respuestas inventadas en producción**: sin clave o sin saldo, la función responde «no configurado» o queda en error; el modo de demostración solo existe en desarrollo | A.8.31 |
| **La clave del proveedor** solo en el `.env` del servidor (nunca en el repositorio), probada antes de guardarla | A.8.24, A.5.17 |

## 3. Lo que el operador hace antes de encenderlo (fuera del software)

1. **Contrato con el proveedor**: aceptar sus términos comerciales y su acuerdo de tratamiento de datos (DPA); comprobar
   en los términos vigentes que los datos de la API **no se usan para entrenar** y **cuánto tiempo los conserva**.
   Archivar la versión aceptada y la fecha.
2. **EFVP** (Ley 25, art. 17) de la comunicación fuera de Québec, con el país del proveedor y las garantías del contrato.
   Se revisa cuando cambia el proveedor, el modelo o los datos enviados.
3. **Registro del proveedor** en la lista de subencargados que se entrega a los clientes.
4. **Límite de gasto mensual** en la consola del proveedor y un responsable que vigila el consumo.
5. **Contrato con el cliente**: el anexo de IA de cada aplicación (finalidad, datos enviados, proveedor, país,
   responsabilidad del profesional, costo, cómo apagarlo).

## 4. Brechas conocidas

- El campo de texto libre (síntomas, motivo) lo escribe una persona: podría escribir un nombre o un documento. Hoy no se
  filtra; se cubre con la formación del personal y el anexo del contrato. Un filtro automático de identificadores es una
  mejora pendiente.
- El costo por organización se ve en el registro de consultas (tokens), pero todavía no hay un tope por organización
  dentro de la aplicación: solo el límite global de la cuenta del proveedor.
