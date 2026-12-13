# Facturación y VERI\*FACTU

[Inicio](../README.md) · [Fase de integración](fases.md#f4-facturación-por-api-especializada) · [Modelo de dominio](dominio.md)

**Decisión inicial.** Pansolvs SAT gestionará la emisión desde la aplicación mediante una API fiscal especializada. **Verifacti es el primer proveedor que se probará.** El conector a un programa externo de oficina y la implementación directa de los servicios de la AEAT quedan como alternativas históricas. Ninguna integración está activa en este repositorio.

## Qué hace cada parte

| Participante | Responsabilidad en el diseño propuesto |
| --- | --- |
| Módulo de servicios | Proporciona referencias a los trabajos validados y a las autorizaciones pertinentes. Sigue operativo aunque una organización no use el módulo fiscal. |
| Módulo de facturación de Pansolvs SAT | Comprueba permisos y emisor, valida los datos, controla series y numeración, crea documentos y vincula correcciones. Mantiene el historial y distingue el estado del documento del estado del registro. |
| Adaptador de Verifacti | Convierte las operaciones internas al formato del proveedor, selecciona las credenciales del emisor, guarda referencias externas y traduce las respuestas. |
| Verifacti | Según su [descripción de la API](https://www.verifacti.com/api-verifactu), genera y encadena los registros, obtiene el QR y los remite a la AEAT con la representación correspondiente. |
| AEAT | Recibe y procesa los registros. Se consulta el resultado de cada operación sin confundirlo con la entrega del documento al destinatario. |

Una organización puede tener varias delegaciones. El emisor se configura y autoriza de forma explícita. Los registros, credenciales, series y permisos se aíslan por organización, emisor y entorno. El servidor resuelve esa asociación. Las claves del proveedor no llegan al dispositivo de campo.

## Del parte al documento

En el [caso A](casos-de-uso.md), la revisión del alumbrado termina y la sustitución queda pendiente. Si se autoriza y ejecuta más adelante, su orden conserva una referencia a la inspección. Ningún cambio de estado del parte inicia la emisión por sí solo.

1. Administración selecciona los trabajos validados que corresponden al documento. Se comprueba que todos pertenecen al mismo ámbito y se impide vincular dos veces la misma actuación por error.
2. El sistema comprueba emisor, destinatario, serie, autorización, versión de configuración y representación. La propuesta permanece en borrador hasta la confirmación expresa.
3. Al confirmar, el servidor conserva una operación con identificador estable, referencia de numeración y una copia de los datos que enviará. Las solicitudes concurrentes no pueden reservar el mismo número para documentos distintos.
4. El adaptador solicita el alta en el flujo de emisión. La generación del registro de alta tiene que preceder inmediatamente a la expedición o coincidir con ella. Véase el [RD 1007/2023, art. 9](https://www.boe.es/buscar/act.php?id=BOE-A-2023-24840#a9).
5. Se conservan el identificador de registro, el resultado y los elementos necesarios para componer el documento definitivo. Un QR o una respuesta HTTP correcta de la API no demuestran la aceptación por la AEAT.
6. La recepción de una notificación o una consulta posterior actualiza el estado del registro. Se guarda la secuencia de respuestas. La entrega al destinatario queda registrada aparte.

El borrador de un parte es operativo. Si el producto genera borradores de factura o proformas, se aplican los controles de conservación y vinculación descritos por la [AEAT sobre documentos preparatorios](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/preguntas-frecuentes/cuestiones-generales-conceptos-definiciones.html). Guardar una visita sin conexión no equivale a emitir una factura sin conexión.

## Contrato técnico a validar con Verifacti

Los nombres internos de la primera columna son propuestas. Las rutas pertenecen al proveedor y deben quedar en su adaptador. Las referencias son la [documentación de la API](https://www.verifacti.com/docs), la [gestión de emisores y notificaciones](https://www.verifacti.com/nifs-docs) y la [guía de incidencias](https://www.verifacti.com/tutoriales/verifactu/errores).

| Operación interna | Interfaz a comprobar | Comportamiento esperado |
| --- | --- | --- |
| Comprobar emisor | API de gestión de NIF y representación | Confirmar habilitación, representación y entorno correctos antes de operar. |
| Registrar alta | `POST /verifactu/create` | Correlacionar la solicitud, el documento y el UUID del registro devuelto. |
| Consultar registro | `GET /verifactu/status` por UUID | Recuperar el estado de una operación concreta. |
| Conciliar documento | `POST /verifactu/status` por serie, número y fecha | Resolver una respuesta perdida cuando falte el UUID. Evitar una segunda alta a ciegas. |
| Subsanar registro | `PUT /verifactu/modify` | Conservar el vínculo con la operación anterior y distinguir el rechazo previo cuando proceda. |
| Anular registro | `POST /verifactu/cancel` | Comprobar el supuesto y conservar el historial. No borrar el documento original ni reutilizar su número. |
| Recibir cambios | Notificación del proveedor y consulta de respaldo | Validar la autenticidad, asociar el emisor y deduplicar antes de actualizar la vista local. |

Una factura puede tener más de un registro. Guardar para cada operación su tipo, emisor, entorno, clave de idempotencia, huella de la solicitud, referencia interna, UUID si existe y resultado original. Mantener las credenciales y los documentos íntegros fuera de los registros de diagnóstico.

### Reintentos y estados inciertos

- **Petición repetida.** Persistir `Idempotency-Key` antes de enviar y reutilizarla solo con el mismo contenido y la misma operación. Mantener la deduplicación local aunque expire la ventana del proveedor.
- **Respuesta perdida.** Marcar la operación como pendiente de conciliación. Consultar el registro o el documento antes de reintentar fuera de la ventana. Si sigue sin resolverse, solicitar revisión sin emitir otra factura.
- **Operación en curso o clave reutilizada con datos distintos.** Ante `409` por concurrencia, esperar y consultar. Ante `422` por cambio de contenido, detener la repetición y revisar el origen. Una corrección autorizada constituye otra operación.
- **Registro pendiente.** Cuando Verifacti ya lo ha generado y espera a la AEAT, seguir su estado. Si el proveedor gestiona el reenvío, evitar duplicarlo desde la aplicación.
- **Aceptado con errores, rechazado o duplicado.** Conservar la respuesta y abrir una tarea de revisión. Diferenciar una subsanación del registro, una factura rectificativa y una anulación. Consultar el [criterio de la AEAT sobre anulaciones](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/preguntas-frecuentes/registros-facturacion-anulacion.html).
- **Notificaciones repetidas o desordenadas.** Procesar una sola vez cada evento. Si se contradicen, consultar el estado actual por UUID antes de modificarlo.

### Contingencia pendiente de validar

La indisponibilidad de la AEAT después de generar el registro y la caída de Verifacti antes de generarlo son situaciones distintas. En el primer caso, comprobar el reenvío periódico y la señalización de incidencia conforme al [criterio oficial de VERI\*FACTU](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/preguntas-frecuentes/sistemas-verifactu.html).

En el segundo caso, acordar y probar con el proveedor cómo mantener la continuidad, la generación del registro, el encadenamiento y la numeración. No dar por expedida una factura con solo una solicitud local ni iniciar una segunda cadena independiente de la del proveedor. Este escenario queda abierto para la prueba técnica.

## Pruebas de integración

Usar datos sintéticos, un simulador determinista y después el entorno de pruebas de Verifacti. Identificar qué resultados se han reproducido en cada entorno. No se han ejecutado estas pruebas en esta entrega documental.

| ID | Prueba | Criterio observable |
| --- | --- | --- |
| VF01 | Dos emisores con la misma referencia de serie y documento | Cada operación usa las credenciales, referencias e historial del emisor correcto. |
| VF02 | Doble confirmación y dos documentos concurrentes | Una única alta por operación y numeración correlativa independiente por emisor y serie. |
| VF03 | Respuesta perdida tras crear el registro | Se recupera el registro original sin consumir otro número ni crear un duplicado. |
| VF04 | Error de validación local, fallo del proveedor y rechazo de la AEAT | Se distinguen las tres causas y la actuación de recuperación correspondiente. |
| VF05 | Notificación duplicada, antigua, no auténtica o de otro emisor | Una única transición válida, sin degradar un estado confirmado ni mezclar datos. |
| VF06 | Subsanación, rectificativa y anulación | Cada camino conserva el original, su referencia y la secuencia de operaciones. |
| VF07 | Pérdida de conectividad antes y después del alta | Se demuestra el procedimiento de contingencia de cada caso y la reconciliación posterior. |
| VF08 | Emisor inactivo o representación revocada | Se impide el envío bajo una identidad no autorizada y se conserva la tarea para revisión. |
| VF09 | Cambio de versión y restauración de una copia de seguridad | Se preservan las referencias de versión y se concilian operaciones externas antes de reanudar envíos. |

## Antes de activar producción

- Confirmar el alcance de cada emisor y operación, incluidos los supuestos de SII y regímenes forales. Revisar la [guía de ámbito de la AEAT](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/preguntas-frecuentes/cuestiones-generales-ambitos-aplicacion.html).
- Verificar numeración, contenido documental, QR, leyenda y correcciones según el [Reglamento de facturación](https://www.boe.es/buscar/act.php?id=BOE-A-2012-14696) y las [especificaciones de la AEAT](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/informacion-tecnica.html).
- Documentar qué componente realiza cada función. Si Pansolvs SAT dirige la expedición, su declaración responsable debe cubrir el componente propio y la versión utilizada. Conservar también la del proveedor. Consultar la [Orden HAC/1177/2024, art. 15](https://www.boe.es/buscar/act.php?id=BOE-A-2024-22138#a1-7), las [preguntas de la AEAT sobre certificación](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/preguntas-frecuentes/certificacion-sistemas-informaticos-declaracion-responsable.html) y el [reparto descrito por Verifacti](https://www.verifacti.com/api-verifactu/declaracion-responsable).
- Comprobar representación, custodia y rotación de credenciales, conservación, exportación, restauración y procedimiento ante incidencias. Mantener separados los entornos y sus colas de operaciones.
- Tratar el intercambio de factura electrónica entre empresas como una obligación diferenciada. Revisar la aplicabilidad del [RD 238/2026](https://www.boe.es/eli/es/rd/2026/03/25/238/con) y del [calendario oficial](https://sede.agenciatributaria.gob.es/Sede/iva/factura-electronica/preguntas-frecuentes/15-inicio-aplicacion-efectiva.html) para cada implantación.

Referencias consultadas el 13 de diciembre de 2026. Volver a contrastarlas al implementar y antes de activar la emisión real. Esta propuesta de integración no acredita cumplimiento ni sustituye la revisión fiscal de la versión final.
