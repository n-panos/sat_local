# Modelo de dominio propuesto

[Inicio](../README.md) · [Módulos](modulos.md) · [Ejemplos](casos-de-uso.md)

Este modelo fija el significado de los términos para discutir el diseño. Describe relaciones y condiciones que se pueden probar con distintas tecnologías. No presupone un esquema de tablas.

## Quién presta el servicio y dónde

| Concepto | Significado y relaciones |
| --- | --- |
| Organización | Espacio de trabajo de la entidad que presta el servicio. Aísla sus datos y configuración. Puede tener varias delegaciones y equipos. |
| Usuario y pertenencia | La identidad de una persona puede tener distintas pertenencias. Cada pertenencia especifica organización, acciones permitidas y alcance. |
| Cliente | Persona o entidad destinataria del servicio dentro de una organización. Puede tener varios contactos y centros. |
| Centro, zona y activo | El centro identifica el lugar. Una zona agrupa espacios si hace falta. Un activo identifica aquello sobre lo que se trabaja, como una luminaria. Una visita puede afectar al centro sin señalar un activo. |
| Emisor | Identidad fiscal autorizada para expedir un documento. Se comprueba expresamente dentro de la organización. Una delegación operativa no implica un emisor nuevo. |

Un cliente con dos centros puede asignar responsables distintos a cada uno. Un contacto en la ficha del cliente solo accede al portal cuando tiene una identidad autorizada y un ámbito asociado.

## Qué se pide y qué queda documentado

```text
Aviso puntual ───────────────┐
Revisión prevista por plan ──┼── Orden de trabajo ── Visitas ── Parte y versiones
Actuación autorizada ────────┘          │                │              │
                                        │                │              └─ Publicación para el cliente
                                        │                └─ Incidencia y seguimiento
                                        └─ Referencia a la orden de origen, si existe
```

- **Aviso**. Solicitud que coordinación puede clasificar, relacionar con una orden existente o convertir en una nueva.
- **Plan**. Define qué debe repetirse, dónde, con qué plantilla y en qué periodo. Puede depender de un contrato. Un aviso puntual no necesita un plan.
- **Orden de trabajo (OT)**. Encargo con un resultado esperado. Puede existir antes de tener fecha y agrupar varias visitas.
- **Visita**. Una ejecución concreta de una orden, con ubicación, asignación e historial de cambios. Las fechas previstas y las de ejecución se conservan por separado.
- **Parte**. Documento lógico de la visita. Guarda tareas, evidencias, incidencias y la versión de plantilla empleada. Se propone un parte por visita con revisiones sucesivas.
- **Incidencia**. Hallazgo que puede requerir una decisión o una actuación posterior. Identifica su origen, responsable, siguiente acción y resolución.
- **Publicación**. Versión concreta del documento compartida con una audiencia determinada. Se diferencia del borrador y de la copia interna.
- **Factura y registro fiscal**. La factura conserva el vínculo con los trabajos seleccionados. Cada operación fiscal sobre ella conserva su propio registro y resultado. [Detalle de integración](facturacion.md).

### Ejemplo de relaciones

Una revisión trimestral genera una OT. En la primera visita se inspecciona el exterior y queda una zona inaccesible. El técnico documenta lo realizado y oficina programa una segunda visita en la misma OT. Si al terminar se propone otra reparación, la nueva actuación tendrá su orden vinculada tras la autorización correspondiente.

## Estados y transiciones

| Objeto | Recorrido habitual | Excepciones |
| --- | --- | --- |
| Orden | Abierta → Planificada → En ejecución → Cerrada | Puede cancelarse con motivo si procede. La planificación cambia al añadir o aplazar visitas. |
| Visita | Programada → En curso → Realizada | Reprogramar modifica su planificación y deja rastro. Cancelar requiere motivo. No se cuenta como realizada. |
| Parte | Borrador → Entregado → Validado | Si se devuelve, se registra el motivo y se prepara otra revisión antes de entregarlo de nuevo. |
| Incidencia | Abierta → En evaluación → En seguimiento → Resuelta | Puede requerir autorización, quedar descartada con motivo o relacionarse con una nueva orden. |
| Autorización | Solicitada → Aceptada o rechazada | Una respuesta se aplica al alcance solicitado. Un cambio de alcance exige otra decisión. |
| Publicación | Preparada → Publicada | Una corrección genera una nueva versión con referencia a la anterior. La anterior queda identificada como sustituida. |

Una visita puede estar realizada mientras su parte sigue en revisión. La aplicación distingue el estado de trabajo del de sincronización. En el móvil, «pendiente de envío» significa que el servidor todavía no ha confirmado la recepción.

## Reglas de cierre

1. **Terminar la visita.** El técnico registra el resultado y las excepciones. El servidor comprueba la asignación y los requisitos de la plantilla al recibir la entrega. Si falta una evidencia obligatoria, el borrador queda recuperable.
2. **Validar el parte.** Se conserva la versión exacta revisada. Si hay una devolución, la nueva entrega queda vinculada a la anterior. Una corrección posterior a la validación tampoco borra la versión histórica.
3. **Cerrar la orden.** Requiere al menos una visita realizada, los partes de todas las visitas realizadas validados y ninguna visita pendiente. Las tareas del alcance original deben estar resueltas o contar con una excepción documentada y aprobada. Una orden sin ejecución se cancela con motivo.
4. **Mantener el seguimiento.** Un hallazgo fuera del encargo original puede seguir abierto si tiene responsable y siguiente acción. Aceptar su tratamiento crea como máximo una nueva orden por autorización.
5. **Compartir y emitir por separado.** Validar no publica automáticamente. Publicar no autoriza trabajos adicionales. Ninguna de estas acciones emite una factura.

## Integridad de los datos

| Riesgo | Regla propuesta | Cómo observarla |
| --- | --- | --- |
| Cruce entre organizaciones | Comprobar pertenencia y alcance en servidor para consultas, cambios, archivos, informes y procesos automáticos. | Usar la misma referencia visible en dos organizaciones y solicitar un adjunto ajeno. |
| Duplicados al regenerar el plan | Identificar la ocurrencia por organización, plan y referencia estable del periodo previsto. Mantenerla al cambiar de fecha. | Ejecutar dos veces el generador y reprogramar. Sigue existiendo una única obligación. |
| Doble envío desde el móvil | Identificar cada entrega y adjunto de forma estable. Un reintento idéntico recupera el resultado original. | Cortar la respuesta después de guardar y repetir la petición. |
| Dos personas editan la misma visita | Verificar la revisión de origen y los permisos vigentes. Mostrar el conflicto si ha cambiado el responsable o la versión. | Una actualización antigua no sobrescribe la revisión nueva. |
| Un formulario cambia durante una visita | Conservar la definición utilizada al iniciar el trabajo y asociarla al parte. | Abrir el histórico tras modificar la plantilla. Los campos siguen siendo interpretables. |
| Cambio de identidad o centro | Separar borradores y adjuntos locales por organización y usuario. Evitar exponerlos a la sesión siguiente. | Cambiar de usuario con una entrega aún pendiente. |

Para cambios de estado y autorizaciones, registrar organización, actor, acción, referencia de objeto, versión, momento y motivo cuando proceda. Los documentos publicados se generan a partir de una lista de campos permitidos. Las notas internas se excluyen también de exportaciones y adjuntos compartidos.
