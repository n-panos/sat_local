# Trabajar en Pansolvs SAT

Lee el [README](README.md) y el [alcance](docs/alcance.md) antes de proponer un cambio. La [transcripción](docs/transcripcion.md) es un registro histórico. Las alternativas que recoge pueden haber quedado descartadas.

- Identifica la [fase](docs/fases.md), el [módulo](docs/modulos.md) y el [caso observable](docs/casos-de-uso.md) afectados. Si falta una decisión, señálala como propuesta y explica su efecto en el recorrido del usuario.
- Mantén el vocabulario de [dominio](docs/dominio.md). Comprueba que una segunda organización pueda realizar el mismo recorrido con sus propios permisos y plantillas, sin exponer datos de la primera.
- Al cambiar estados o permisos, prueba tanto la acción permitida como el acceso denegado y el reintento. Los ejemplos del repositorio usan datos ficticios.
- Para facturación, consulta [el diseño de integración](docs/facturacion.md). Usa simulación o pruebas aisladas durante el desarrollo. Mantén fuera del repositorio las credenciales, los certificados y los datos fiscales reales.
- Actualiza el documento que define el comportamiento modificado. Distingue lo que está diseñado de lo que ya se ha ejecutado y verificado. Mantén las conversaciones históricas separadas de las decisiones nuevas.

El proyecto está en fase documental. Cuando exista código, documenta en el README los comandos de instalación, ejecución y pruebas que hayas verificado.
