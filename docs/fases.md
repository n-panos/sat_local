# Fases iniciales y objetivos

[Inicio](../README.md) · [Módulos](modulos.md) · [Casos de uso](casos-de-uso.md)

Propuesta de desarrollo por recorridos completos. El orden permite comprobar primero que el equipo puede prestar y documentar un servicio. Las referencias a pruebas describen resultados esperados. La aplicación aún no se ha implementado.

| Fase | Entrega que se podrá demostrar | Depende de |
| --- | --- | --- |
| F0 | Dos organizaciones de ejemplo, identidades y datos aislados. | Decisiones de [alcance](alcance.md). |
| F1 | Una orden pasa de la oficina al móvil y vuelve con un parte validado. | F0. |
| F2 | El mismo recorrido funciona con distintos formularios y sin conexión continua. | F1. |
| F3 | Planes recurrentes, incidencias, autorizaciones e informes por centro. | F1 y F2. |
| F4 | Primera integración fiscal mediante API especializada. | Partes validados, selección explícita de trabajos y prueba del proveedor. |
| F5 | Extensiones seleccionadas según necesidades comprobadas. | Caso de uso y criterios de aceptación concretos para cada extensión. |

## F0. Organización y acceso

**Objetivo.** Preparar una base que permita ejecutar las mismas acciones en dos organizaciones y comprobar sus límites desde el primer cambio.

- Registrar la elección inicial de tecnologías, su justificación y las instrucciones de arranque que se hayan probado.
- Preparar datos ficticios repetibles de los casos A y B con usuarios, perfiles, clientes, centros y activos. Permitir que ambas organizaciones usen el identificador visible `OT-042`.
- Resolver el contexto de organización desde la identidad autenticada y su pertenencia. Aplicar los permisos en servidor, incluidas las descargas.

**Criterio de salida.** Los usuarios de A y B ven únicamente sus datos en búsquedas y consultas directas. Una persona con acceso a ambas cambia de contexto sin arrastrar datos. Probar también el acceso directo a un archivo ajeno.

## F1. Orden, visita y parte

**Objetivo.** Demostrar que coordinación y personal de campo pueden tramitar una intervención sin volver a introducir el mismo trabajo en oficina.

### Primer trabajo de implementación

1. Crear una orden para un cliente y una ubicación de los datos de F0. Guardar motivo, responsable y referencia visible.
2. Programar una visita y asignarla a una persona. Mostrarla en su lista móvil con instrucciones e historial autorizado.
3. Abrir la visita, completar una lista sencilla, adjuntar una evidencia y registrar una observación. Permitir guardar y retomar el borrador conectado.
4. Entregar el parte una sola vez. La oficina puede devolverlo con un motivo o validarlo. Conservar las versiones al corregirlo.
5. Mostrar la versión validada y el historial de acciones. Cerrar la orden cuando se cumplan las [reglas de cierre](dominio.md#reglas-de-cierre).

**Criterio de salida.** Probar el recorrido principal y la devolución en las dos organizaciones. Un doble envío del mismo borrador produce una sola entrega. Un técnico sin asignación no puede modificarla. El cierre deja la facturación intacta.

## F2. Plantillas, evidencias y móvil

**Objetivo.** Adaptar el trabajo a distintos servicios y conservarlo cuando desaparece la cobertura.

- Crear y versionar formularios con tipos de campo, requisitos de evidencia y validaciones. Fijar la versión que se usó en cada visita.
- Guardar localmente el borrador y los adjuntos pendientes. Hacer visible lo que falta por sincronizar, los errores y los conflictos.
- Generar un documento de cliente con campos permitidos, identidad de la organización y referencia a la revisión aprobada.

**Criterio de salida.** Completar los [casos A y B](casos-de-uso.md) con formularios diferentes. Interrumpir la transferencia de una foto y recuperar la entrega sin duplicarla. Una revisión de plantilla posterior deja intacto el parte anterior.

## F3. Repetición y seguimiento

**Objetivo.** Saber qué debía hacerse, qué se realizó y qué requiere una decisión.

- Generar revisiones a partir de un plan. Reprogramar una visita sin duplicar la obligación original.
- Crear incidencias, asignar un responsable y registrar autorizaciones. Conservar el vínculo con la orden que originó un trabajo adicional.
- Publicar el parte seleccionado y generar un informe de periodo por centro. Probar el acceso externo limitado a documentos publicados.

**Criterio de salida.** El [cierre de ejemplo](casos-de-uso.md#cierre-del-periodo) concuerda con las órdenes. El perfil sin contrato periódico sigue admitiendo actuaciones puntuales. Repetir la generación del plan mantiene una sola orden por ocurrencia.

## F4. Facturación por API especializada

**Objetivo.** Emitir desde oficina, mantener la trazabilidad fiscal y tratar respuestas inciertas sin duplicar documentos. La primera opción a probar es Verifacti.

La prueba del proveedor puede adelantarse a F2 con datos sintéticos, sin acoplar la agenda a la API. Para integrar el recorrido completo, preparar el emisor, la numeración, los permisos, el adaptador y la consulta de estados. Ejecutar la [matriz de pruebas fiscales](facturacion.md#pruebas-de-integración).

**Criterio de salida.** Probar dos emisores aislados, la pérdida de respuesta, la corrección y la conciliación de estados en simulación y en el entorno de pruebas. Registrar qué se ha comprobado en cada entorno. La activación en producción tiene sus [propias comprobaciones](facturacion.md#antes-de-activar-producción).

## F5. Evolución

Elegir la extensión que resuelva una limitación observada. Algunas candidatas son el portal con solicitudes de visita, el inventario por vehículo, la optimización de rutas y la interoperabilidad de documentos electrónicos. Ver el [orden propuesto](modulos.md#ampliaciones-posteriores). Revisar las obligaciones aplicables al emisor antes de posponer cualquier requisito necesario para su uso.

## Qué registrar al terminar una entrega

Anotar los casos probados, los comandos que los reproducen y cualquier desviación de los resultados esperados. Si cambia un límite o una transición, actualizar el modelo y su prueba en la misma entrega.
