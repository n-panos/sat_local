# Alcance del producto

[Inicio](../README.md) · [Fases](fases.md) · [Modelo de dominio](dominio.md)

Pansolvs SAT organiza el trabajo de personas que prestan un servicio en una ubicación o sobre un activo. Al consultar una orden, el equipo debe poder responder qué se pidió, quién acudió, qué se hizo, qué evidencias quedaron, a quién se informó y qué sigue pendiente.

## Qué se ha decidido

| Estado | Decisión | Consecuencia |
| --- | --- | --- |
| Confirmado | Desarrollar un núcleo para distintos tipos de organización y servicio. | Una instalación, un edificio y una finca se representan con los mismos conceptos de cliente, centro y activo. |
| Confirmado | Especializar el producto después de disponer de una base común. | Las particularidades de una actividad se introducen mediante perfiles y plantillas. Se mantiene una línea de desarrollo compartida. |
| Confirmado | Usar mantenimiento de instalaciones deportivas como caso guía. | Sirve para diseñar recorridos y pruebas. Los nombres de las instalaciones no forman parte de las reglas generales. |
| Confirmado | Usar una API especializada para VERI\*FACTU desde la primera implementación de facturación. | La lógica del servicio se mantiene separada de las llamadas al proveedor. |
| Preferencia del equipo | Evaluar primero Verifacti. | Antes de adoptar su integración se probarán alta, consulta, incidencias y correcciones en un entorno de pruebas. |
| Identidad actual | Pansolvs SAT en `sat_local`. | Es el nombre del README original. Otras denominaciones del hilo son antecedentes. |

El resto de la documentación presenta un **diseño inicial propuesto**. Las fases, los permisos concretos y los nombres de estados se pueden ajustar al contrastarlos con casos reales.

## Qué problema resuelve para cada persona

- **Coordinación** convierte un aviso o una revisión periódica en una orden, asigna responsables y detecta visitas sin completar.
- **Personal de campo** consulta sus visitas y el historial permitido, conserva borradores y entrega un parte con pruebas del trabajo.
- **Supervisión** revisa el resultado, devuelve un parte incompleto y separa una intervención terminada de los hallazgos que requieren seguimiento.
- **Responsable del cliente** consulta los documentos publicados para sus centros y responde a las solicitudes de autorización que le corresponden.
- **Administración fiscal** revisa los trabajos seleccionados, emite documentos y sigue los registros fiscales con permisos propios.

En una organización pequeña una persona puede desempeñar varias funciones. Una empresa con delegaciones puede repartirlas por equipo, zona o centro. El sistema debe registrar la identidad de quien actúa en ambos casos.

## Cómo adaptar la misma aplicación

| Capa | Ejemplo | Cómo decidir dónde ubicar un cambio |
| --- | --- | --- |
| Núcleo compartido | Asignación, estados de una visita, versiones de un parte, permisos y trazabilidad. | Si perderlo impediría identificar el trabajo o aislar datos, pertenece al núcleo. |
| Configuración de la organización | Etiquetas, logotipo, centros visibles, equipos y revisión por supervisor. | Si dos organizaciones pueden elegir valores distintos sin cambiar el significado de una acción, es configuración. |
| Plantilla de servicio | Lista de comprobaciones, campos obligatorios, evidencias e informe. | Si los datos cambian con el oficio, vincularlos a una plantilla con versión. |
| Extensión | Integración con un sistema externo o una validación técnica especializada. | Si hay un protocolo o una regla propia, aislarlo detrás de una interfaz con pruebas. |

Ejemplo de decisión. Un centro deportivo quiere señalar la zona de desgaste en una superficie. Primero añadiríamos un campo de zona al formulario de inspección. Si más adelante necesita marcarla sobre un plano, el editor de planos podría incorporarse como extensión. El estado de la visita seguiría siendo el mismo.

### Prueba de reutilización

Configura los [casos A y B](casos-de-uso.md) en la misma versión. Si hace falta cambiar el código del calendario para llamar «sala» a una ubicación, o crear una tabla por organización para guardar una observación distinta, revisa primero la configuración y el modelo. Si una nueva regla afecta a la integridad del historial o a los permisos, debe aplicarse de forma consistente a todas las organizaciones.

### Dos perfiles de ejemplo

El siguiente fragmento es una propuesta para discutir las diferencias entre organizaciones. No define todavía el formato persistente de la configuración.

```json
[
  {
    "organizacion": "A",
    "etiquetas": { "centro": "Instalación", "zona": "Sector" },
    "revision": "independiente",
    "plantilla": { "id": "inspeccion-alumbrado", "version": 1 },
    "camposObligatorios": ["foto"],
    "origenPredeterminado": "plan"
  },
  {
    "organizacion": "B",
    "etiquetas": { "centro": "Edificio", "zona": "Sala" },
    "revision": "autorrevision_permitida",
    "plantilla": { "id": "diagnostico-clima", "version": 1 },
    "camposObligatorios": ["identificador_activo", "observacion"],
    "origenPredeterminado": "aviso"
  }
]
```

El origen predeterminado facilita el alta y permite otros orígenes válidos. La política de revisión se aplica junto con el permiso de validar. Una etiqueta personalizada jamás cambia las reglas de acceso. Al iniciar una visita se conserva la referencia a la plantilla y sus requisitos. Si falta una plantilla se debe señalar la configuración incompleta en la propia organización.

## Decisiones pendientes antes de implementar

| Pregunta | Punto de partida propuesto | Qué permitiría decidir |
| --- | --- | --- |
| ¿Qué cliente de campo se utilizará? | Probar una web adaptable al móvil. | Captura de evidencias, guardado local, recuperación y sincronización en dispositivos representativos. |
| ¿Cómo separar los datos y desplegar el servicio? | Tratar siempre la organización como frontera de acceso. | Comparar aislamiento lógico, despliegues separados y necesidades de operación antes de fijar la infraestructura. |
| ¿Quién valida los partes? | Empezar con revisión explícita en oficina. | Probar un equipo con supervisión y un profesional que realiza y revisa sus propios trabajos. |
| ¿Qué tecnologías usar? | Mantener abiertas las opciones del servidor, base de datos y cliente móvil. | Decidir tras comprobar concurrencia, transacciones, archivos y funcionamiento con conectividad irregular. |

La primera demostración abarca el recorrido de una intervención. La planificación avanzada, el portal completo y las integraciones posteriores se ordenan en el [mapa de módulos](modulos.md).
