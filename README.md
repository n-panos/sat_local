# Pansolvs SAT

Plataforma de gestión de servicios técnicos, mantenimientos, órdenes de trabajo y facturación para empresas.

SAT significa **Servicio de Asistencia Técnica**. El repositorio es `sat_local`. Esta primera entrega define el producto y los criterios para construirlo. Todavía no hay aplicación ejecutable ni una tecnología elegida.

## Por dónde empezar

El primer recorrido que queremos demostrar es sencillo. La oficina asigna una visita, el técnico registra el trabajo en el móvil y la oficina valida el parte. Si el técnico descubre otra necesidad, queda una acción pendiente con responsable propio. El cliente recibe únicamente la información que se ha publicado para su centro.

| Si necesitas… | Abre… |
| --- | --- |
| Entender el propósito y distinguir decisiones de propuestas | [Alcance del producto](docs/alcance.md) |
| Elegir la primera tarea y saber cuándo darla por terminada | [Fases y objetivos](docs/fases.md) |
| Ubicar una función o decidir si puede esperar | [Módulos y permisos](docs/modulos.md) |
| Diseñar datos, estados y límites entre organizaciones | [Modelo de dominio](docs/dominio.md) |
| Preparar una demostración o escribir pruebas de aceptación | [Casos de uso](docs/casos-de-uso.md) |
| Integrar la API especializada y entender las responsabilidades | [Facturación, VERI\*FACTU y Verifacti](docs/facturacion.md) |
| Estudiar cómo resuelven funciones concretas otras aplicaciones | [Soluciones de referencia](docs/referencias.md) |
| Recuperar el diálogo original y sus cambios de dirección | [Transcripción técnica editada](docs/transcripcion.md) |

## Decisiones de partida

- Una base común para distintos sectores y estructuras. Las diferencias entre organizaciones se expresan mediante configuración, plantillas y permisos.
- El mantenimiento de instalaciones deportivas guía los ejemplos. Un segundo caso de climatización permite detectar supuestos específicos del primero.
- La primera integración de facturación usará una API especializada. **Verifacti** es el proveedor preferido para la prueba técnica. La aplicación conservará un límite claro entre los trabajos y la emisión fiscal.

Prepara los [dos perfiles de ejemplo](docs/alcance.md#dos-perfiles-de-ejemplo) y el acceso de F0. Después aborda la [primera entrega funcional](docs/fases.md#f1-orden-visita-y-parte) y el [caso de la revisión programada](docs/casos-de-uso.md#caso-a-revisión-programada). Si trabajas con un agente, consulta también [AGENTS.md](AGENTS.md).
