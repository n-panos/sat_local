# Soluciones de referencia

[Inicio](../README.md) · [Módulos](modulos.md) · [Casos de uso](casos-de-uso.md)

Guía para estudiar funciones concretas antes de diseñarlas. Los enlaces llevan a páginas de producto, manuales o demostraciones de sus autores, consultados el 13 de diciembre de 2026. La última columna propone una prueba para Pansolvs SAT. Conviene distinguir las prestaciones documentadas de las que se hayan podido comprobar directamente.

## Gestión de servicios técnicos

| Producto y fuente | Módulos y aspecto que estudiar | Pregunta para el equipo |
| --- | --- | --- |
| Mantenim · [Aplicación de técnicos](https://www.mantenim.com/app-partes-de-trabajo/) | M05 y M06. Formularios, fotos, firma y trabajo sin cobertura. | ¿Cómo sabe Lucía qué quedó guardado en el dispositivo y qué recibió la oficina? |
| Mantenim · [Contratos](https://www.mantenim.com/gestion-contratos/) y [portal de cliente](https://www.mantenim.com/portal-cliente/) | M07–M09. Tareas por centro y frecuencia, trabajos adicionales y documentos compartidos. | ¿Cómo mostrar una revisión finalizada y una incidencia pendiente de autorización en el mismo centro? |
| AppSat · [Órdenes](https://www.appsat.net/ordenes-de-trabajo/) y [vista móvil](https://www.appsat.net/app-movil/) | M02–M05. Estado de la intervención, agenda, materiales e historial del activo. | ¿Qué información necesita un técnico antes de iniciar una segunda visita? |
| STEL Order · [Módulo SAT](https://help.stelorder.com/hc/es/articles/6976344517021-M%C3%B3dulo-de-SAT) y [STEL Forms](https://www.stelorder.com/forms/) | M03, M05 y M06. Formularios específicos de una intervención, evidencias y PDF. | ¿Qué campos se heredan de la orden y cuáles debe completar el técnico? |
| TecniCRM · [Partes de trabajo](https://tecnicrm.com/software-partes-de-trabajo) | M02, M04 y M06. Agenda del técnico, ficha del equipo, visitas anteriores y firma. | ¿Se puede reconstruir el historial de un activo desde una visita y también desde su ficha? |
| TECNIJOB · [Servicios técnicos](https://www.tecnijob.com/servicios-tecnicos/) | M05, M06 y M10. Registro de materiales y agrupación de varios partes cerrados. | ¿Cómo impedir que una actuación aparezca dos veces al seleccionar varios partes? |

## Especialización por actividad

Las referencias de esta sección sirven para detectar qué datos deben ser configurables. Algunas están pensadas para la entidad que mantiene sus propias instalaciones y otras para equipos que trabajan para varios clientes.

| Producto y fuente | Patrón que interesa | Aplicación al diseño común |
| --- | --- | --- |
| [GreenSync](https://greensync.app/es/football/) | Inspecciones de campos, zonas de desgaste y seguimiento de reparaciones. | M02 y M08. Relacionar hallazgo, ubicación y evidencia. El plano detallado puede incorporarse como extensión. |
| [Clubia, de G-Carma](https://gcarma.es/clubes-deportivos) | Partes por zonas de un complejo deportivo. | M01 y M02. Diferenciar permisos de centro y zona de la identidad del cliente. |
| [MaintainX](https://www.getmaintainx.com/es/casos-de-uso/listas-de-verificacion-e-inspecciones) | Listas de comprobación e inspecciones de equipos. | M05 y M06. Evaluar requisitos de evidencia y tratamiento de respuestas anómalas. |
| [loro](https://meetloro.com/es/funcionalidades) | Planificación de rutas, visitas recurrentes y puntuales. | M04 y M07. Separar el orden del recorrido de la frecuencia del servicio. |
| [Piscinio](https://piscinio.com/) | Lecturas periódicas y parte para el cliente. | M05 y M09. Conservar observaciones estructuradas y decidir qué se publica. |
| [GardenPro](https://www.gardenpro.es/) | Visitas de mantenimiento y evidencias vinculadas a la ubicación. | M02 y M05. Recuperar observaciones previas sin exponer documentos de otra organización. |
| [Natura Viva](https://appnaturaviva.com/software-jardineria.html) | Planificación de cuadrillas y trabajo por finca. | M01 y M04. Permitir asignación por equipo y distinguir participantes de responsable. |
| [ServisGo](https://servisgo.com/es/sectores/jardineria) | Actuaciones repartidas entre varias visitas y reprogramación de recorridos. | M03 y M07. Conservar la orden y las excepciones al mover una visita. |

## Referencias de integración

- **[Verifacti](https://www.verifacti.com/docs)** es la primera referencia de implementación. Contrastar el [tratamiento de errores](https://www.verifacti.com/tutoriales/verifactu/errores) con las [pruebas de M10](facturacion.md#pruebas-de-integración).
- **[AppSat](https://docs.appsat.net/categoria/verifactu)** documenta cómo presentar registros, pendientes y correcciones al usuario de oficina. Estudiar qué acción puede tomar una persona ante una respuesta fallida.
- **[TECNIJOB](https://www.tecnijob.com/verifactu/)** explica el proceso de autorización de un emisor. Útil para diseñar los estados de activación.
- **[FacturaDirecta](https://www.facturadirecta.com/desarrolladores/api/guias/verifactu/)** distingue los datos aportados por el integrador de los resultados calculados por el servidor. Sirve de contraste para la interfaz del adaptador.

## Cómo usar estas referencias

1. Abrir el [caso A](casos-de-uso.md#caso-a-revisión-programada) y elegir una sola acción, por ejemplo devolver un parte con una foto pendiente.
2. Consultar dos referencias del módulo. Anotar los datos que entran, el resultado visible, el responsable y la recuperación ante un fallo. Marcar lo que queda sin comprobar.
3. Repetir la acción con el [caso B](casos-de-uso.md#caso-b-aviso-puntual-de-climatización). Si solo cambia la terminología, ajustar una plantilla. Si cambian las reglas, definir el permiso o la transición correspondiente.
4. Redactar un criterio de aceptación propio. Anotar junto a él la fuente y el comportamiento que se quiere probar.
