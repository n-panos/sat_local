# Módulos y permisos

[Inicio](../README.md) · [Fases](fases.md) · [Modelo de dominio](dominio.md)

Cada fila identifica una responsabilidad del producto. La separación permite comenzar en una sola aplicación y cambiar después el despliegue. Los identificadores M01–M10 se usan también en [Soluciones de referencia](referencias.md).

## Primera versión operativa

| Módulo | Funciones propuestas | Resultado observable |
| --- | --- | --- |
| M01 · Organización y acceso | Organizaciones, pertenencias, equipos, perfiles, delegaciones opcionales y alcance por centro. | La misma persona cambia de contexto y obtiene permisos distintos en cada organización. |
| M02 · Clientes y ubicaciones | Cliente, contactos, centros, zonas opcionales y activos con historial. | Desde la orden se puede consultar la última intervención autorizada del elemento concreto. |
| M03 · Avisos y órdenes | Alta manual de solicitud, motivo, prioridad, origen, instrucciones, responsable y estado. | Una orden puede requerir varias visitas y conservar una única referencia de seguimiento. |
| M04 · Agenda | Asignación individual inicial, lista por día y técnico, cambio de fecha, cancelación motivada y aviso de solapamiento. | Una reprogramación conserva el vínculo inicial y se refleja en la agenda correcta. |
| M05 · Trabajo móvil | Lista de tareas, observaciones, materiales utilizados, fotografías, evidencias y borradores. | El técnico entrega el trabajo desde el lugar de la visita y distingue lo local de lo recibido. |
| M06 · Partes y documentos | Revisión, devolución con motivo, nueva versión, validación, documento PDF e historial. | Se conoce quién validó qué contenido. El documento del cliente excluye las notas internas. |

La primera demostración de F1 utiliza la ruta más corta de estos módulos. Los formularios por organización, la recuperación sin conexión y los PDF se completan en F2.

## Continuidad del servicio

| Módulo | Funciones propuestas | Resultado observable |
| --- | --- | --- |
| M07 · Contratos y planes | Vigencia, centros cubiertos, calendario, plantilla, excepciones y avisos de revisión o renovación. | Las revisiones previstas se pueden comparar con las realizadas y las aplazadas. |
| M08 · Incidencias y autorizaciones | Hallazgo, evidencia, responsable, respuesta, motivo y orden vinculada. | Cerrar una inspección mantiene visible una reparación que espera decisión. |
| M09 · Publicación e informes | Entrega por centro, resumen por periodo, pendientes, registro de versiones compartidas y consulta externa restringida. | Dos responsables del mismo cliente pueden tener distinta visibilidad según sus centros. |
| M10 · Facturación | Emisor, series, selección de trabajos, emisión, documentos, integración, correcciones y estado fiscal. | Se puede rastrear una factura hasta sus intervenciones y cada registro hasta la operación que lo produjo. Véase [facturación](facturacion.md). |

## Permisos propuestos

Los permisos se conceden por acción, organización y alcance de datos. Estos perfiles son ejemplos combinables. La identidad que interviene queda registrada aunque una persona tenga varios perfiles.

| Perfil | Puede hacer | Límite que conviene probar |
| --- | --- | --- |
| Gestión de organización | Configurar equipos, plantillas y pertenencias dentro de su ámbito. | Administrar el espacio de trabajo no concede por sí solo permisos de emisión fiscal. |
| Coordinación | Crear órdenes, planificar y reasignar visitas de sus centros. | No puede reasignar un trabajo a un miembro de otra organización. |
| Técnico | Consultar la agenda asignada, registrar trabajo y remitir el parte. | No puede sobrescribir una revisión validada ni publicar notas internas. |
| Supervisión | Devolver, validar, publicar y revisar incidencias en su ámbito. | No puede hacer pasar la conformidad de una visita por la autorización de otra actuación. |
| Responsable externo | Leer las publicaciones de sus centros y responder a solicitudes concretas si tiene autorización. | No accede a borradores, notas internas, otros centros ni archivos sin publicar. |
| Administración fiscal | Emitir, consultar registros y tramitar correcciones para emisores autorizados. | No puede modificar la evidencia original ni elegir credenciales de otro emisor. |

Para una empresa unipersonal se pueden combinar coordinación, ejecución y revisión. Para un equipo con separación de funciones se puede impedir que el autor valide su propio parte. La prueba debe contemplar ambos perfiles con la misma aplicación.

## Ampliaciones posteriores

| Cuando aparezca esta necesidad… | Ampliación candidata | Requisito previo |
| --- | --- | --- |
| Los clientes notifican averías desde distintos centros. | Portal de solicitudes, seguimiento y notificaciones. | Identidad externa y permisos de M01 y M09. |
| El trabajo necesita varias personas. | Cuadrillas, competencias, turnos y reasignación parcial. | Responsables y participantes diferenciados en M04. |
| Faltan materiales al llegar a la instalación. | Inventario, movimientos y asignación a vehículo o almacén. | Consumos registrados por visita en M05. |
| Las rutas se rehacen con frecuencia. | Agrupación geográfica y sugerencias de recorrido. | Ubicaciones fiables y excepciones de agenda. |
| Se exige una inspección específica. | Formularios especializados, planos o lecturas de dispositivos. | Plantillas versionadas y trazabilidad de M06. |
| Se necesitan intercambios con otros sistemas. | Exportaciones controladas, conectores y factura electrónica estructurada. | Identificadores estables, ámbito validado y pruebas de compatibilidad. |

Una ampliación entra en el núcleo cuando puede describirse con vocabulario común y probarse en más de un perfil. El comportamiento propio de un oficio puede mantenerse en su plantilla o adaptador.
