# Transcripción técnica del hilo de origen

13 de diciembre de 2026 · Pansolvs SAT · Repositorio `sat_local`

Esta edición conserva el orden y las intervenciones del usuario y de Codex hasta la petición de abrir la documentación. Se han retirado los intercambios ajenos al alcance técnico, los adjuntos locales, los mensajes de progreso y las marcas de la interfaz. `[…]` indica un recorte. Se han ajustado títulos, listas, tablas y enlaces para su lectura en Markdown. Las notas de edición aportan contexto y no forman parte del diálogo.

La [última intervención](#6-inicio-del-repositorio) define el alcance actual. Las sugerencias anteriores reflejan la evolución de la idea. Consulta la [guía del repositorio](../README.md) para trabajar sobre las decisiones vigentes.

## 1. Origen de la idea

### Usuario

quiero que revises el tipo de proyectos que estoy desarrollando en la carpeta Codex_Folder.

Quiero que atendiendo a […] dificultad de desarrollo y cualquier otro factor que se te ocurra, me recomiendes otras aplicaciones o otro tipo de software, que podria desarrollar […]

Hazme un informe todo lo completo que puedas indicando ideas […]

### Codex

He revisado los cinco proyectos que estás desarrollando en `Codex_Folder`.

[…]

> **Nota de edición** — El usuario retomó el segundo punto de la respuesta en su siguiente intervención.

**2. Entrar en el sector del mantenimiento y los servicios técnicos.** Es mi recomendación favorita para diversificar. Podrías aprovechar la experiencia de la aplicación de árbitros para desarrollar una aplicación destinada a técnicos de climatización, piscinas, instalaciones deportivas, jardinería o mantenimiento industrial.

[…]

## 2. El trabajo de campo

### Usuario

Expande sobre el punto 2. ¿A que tipo de software te refieres exactamente?

Hablame sobre la competencia, que otras empresas hay haciendo esto? […]

Que potenciales clientes podria tener?
No tengo ni idea del tipo de negocio del que me estas hablando. ponme ejemplos y sitios donde leer sobre ello

### Codex

Me refiero a desarrollar un **software de gestión de empresas de mantenimiento y servicios técnicos**, un tipo de aplicación que […] se conoce como software SAT (*Servicio de Asistencia Técnica*) o FSM (*Field Service Management*).

[…]

Imagínate que tienes una empresa llamada **Mantenimientos García SL** con la siguiente estructura.

- 1 gerente.
- 2 administrativos.
- 8 técnicos trabajando en la calle.
- 6 furgonetas.
- 150 clientes con contratos de mantenimiento.
- 400 intervenciones mensuales.

Esta empresa se dedica a realizar mantenimientos de aire acondicionado en oficinas, restaurantes, colegios, gimnasios y comunidades de propietarios.

Tiene que resolver diariamente multitud de problemas.

- ¿Qué técnico está disponible mañana?
- ¿Qué clientes tienen pendiente su revisión trimestral?
- ¿Qué trabajos se realizaron la última vez que visitamos un restaurante?
- ¿Qué materiales utilizó el técnico?
- ¿Qué intervenciones están pendientes de facturar?
- […]
- ¿Cuándo termina cada contrato?
- ¿Cómo demuestro al cliente que se ha realizado el mantenimiento contratado?

[…]

> **Nota de edición** — La conversación pasa a las visitas de mantenimiento de instalaciones deportivas.

Cada club tiene contratado un mantenimiento periódico que incluye determinadas revisiones y trabajos.

#### Paso 1. El administrador programa las visitas

Desde un ordenador, el administrador accede a tu aplicación y organiza el trabajo de sus empleados.

[…]

#### Paso 2. El técnico recibe el trabajo en el móvil

El técnico abre la aplicación y encuentra los trabajos que tiene asignados, junto con la ubicación, las instrucciones, el historial y los datos del cliente.

Cuando llega a las instalaciones puede registrar las tareas realizadas, añadir fotografías, indicar los materiales utilizados y recoger la conformidad del cliente.

#### Paso 3. Se genera automáticamente un parte de trabajo

El técnico detecta que una red está desgastada. La revisión está incluida en el contrato. […]

La aplicación genera automáticamente el informe de la visita […]

#### Paso 4. El gerente controla el negocio

Desde su oficina puede consultar los trabajos realizados, las actuaciones pendientes […] y el historial de cada instalación.

Al finalizar el mes, el club recibe un informe de todas las intervenciones realizadas.

[…]

#### ¿Por qué pensé en ti para desarrollar esto?

Porque revisando los proyectos de `Codex_Folder` encontré muchas similitudes con lo que ya has desarrollado para TotalF7.

| Tu aplicación de árbitros | Nueva aplicación de mantenimiento |
|---|---|
| Administrador de la liga | Gerente de la empresa |
| Árbitros | Técnicos |
| Partidos asignados | Órdenes de trabajo |
| Instalaciones deportivas | Centros de clientes |
| Calendario de partidos | Agenda de intervenciones |
| Acta del partido | Parte de trabajo |
| Incidencias del partido | Averías e incidencias |
| Borrador del acta | Borrador de la intervención |
| Validación del acta | Validación del trabajo |
| Histórico de partidos | Histórico de mantenimientos |

También podrías aprovechar la experiencia de Pansolvs en gestión de clientes […]

Tendrías que desarrollar nuevas funcionalidades relacionadas con contratos, fotografías, instalaciones, mantenimiento periódico […] e informes.

[…]

He encontrado varios competidores españoles que te recomiendo investigar personalmente.

> **Nota de edición** — Se comparan Mantenim, TECNIJOB, AppSat, STEL Order y TecniCRM. Las referencias funcionales están en [Soluciones de referencia](referencias.md).

#### Mantenim

Es el primero que te recomiendo mirar. Su producto se parece muchísimo a lo que tengo en mente.

- [Página principal](https://www.mantenim.com/)
- [Aplicación móvil de los técnicos](https://www.mantenim.com/app-partes-de-trabajo/)
- [Gestión de contratos](https://www.mantenim.com/gestion-contratos/)
- [Portal de clientes](https://www.mantenim.com/portal-cliente/)

Dispone de planificación de trabajos, fotografías, formularios personalizados, gestión de instalaciones, contratos, incidencias, facturación y funcionamiento sin cobertura.

[…]

#### STEL Order

- [Vídeo de YouTube sobre cómo gestionar partes de trabajo](https://www.youtube.com/watch?v=YlU6W4nWxIw).

[…]

También existen empresas que han decidido especializarse en un único oficio.

| Software | Especialización |
| --- | --- |
| loro | Mantenimiento de piscinas |
| Piscinio | Empresas de piscinas |
| GardenPro | Jardinería |
| Natura Viva | Jardinería |
| ServisGo | Jardinería y servicios |
| GreenSync | Mantenimiento de campos de fútbol |
| MaintainX | Mantenimiento industrial |

**GreenSync merece especialmente tu atención** por su proximidad al mundo del fútbol y las instalaciones deportivas que ya conoces.

[…]

He encontrado un documento especialmente interesante del Ayuntamiento de Gandia.

Se trata de un [pliego de contratación para el mantenimiento de instalaciones deportivas de césped artificial](https://contrataciondelestado.es/wps/wcm/connect/PLACE_es/Site/area/docAccCmpnt?DocumentIdParam=d9d14050-40e3-4bfe-b75f-be63f30fe29d&cmpntname=GetDocumentsById&source=library&srv=cmpnt#page=6).

El documento contempla, entre otras cosas,

- Trabajos trimestrales y semestrales.
- Informes sobre el estado de las instalaciones.
- Partes de trabajo periódicos.
- Partes de incidencias.
- Facturas detallando los trabajos realizados.

[…]

Otro caso que te recomiendo leer es el de [Grupo IBS y la digitalización de una empresa de climatización con 14 técnicos](https://www.grupoibs.net/proyectos/digitalizacion-partes-trabajo/).

[…]

#### ¿Qué desarrollaría yo en tu situación?

Mi primera apuesta sería una aplicación especializada en **mantenimiento de instalaciones deportivas**.

[…]

- Gestión de clubes, instalaciones, campos y pistas.
- Calendario de mantenimientos preventivos.
- Asignación de trabajos a empleados.
- Aplicación móvil para técnicos.
- Fotografías del antes y el después.
- Historial individual de cada pista.
- Inventario de elementos de cada instalación.
- Generación de informes personalizados con el logotipo de la empresa.
- Portal para que cada club consulte sus intervenciones.
- Resumen mensual y anual de cada contrato.
- Avisos de renovación de contratos.

[…]

Si varias empresas coinciden en que necesitan una funcionalidad que los programas existentes resuelven mal, ahí empezaría el desarrollo.

He preparado una pequeña simulación con un club ficticio para que puedas entender el recorrido del administrador, el técnico y el cliente.

Puedes cambiar el técnico asignado, indicar el resultado de la revisión, cerrar la intervención y comprobar qué recibe el cliente y qué trabajo queda pendiente en la oficina.

> **Nota de edición** — El [caso de referencia](casos-de-uso.md) desarrolla ahora el recorrido en un centro deportivo y lo contrasta con otra estructura.

## 3. Facturación y VERI\*FACTU

### Usuario

el software que propones y los de la competencia tienen que resolver verifactu? es decir incluyen la capacidad de generar facturas de acorde con la legislacion española? De ser asi, consideras viable implementar satisfactoriamente una app con verifactu incluido?

### Codex

**Sí, considero perfectamente viable desarrollar una aplicación que incluya facturación compatible con VERI\*FACTU**, incluso siendo un único desarrollador y aprovechando Codex.

Ahora bien, después de investigar los requisitos técnicos y legales, hay una serie de cuestiones que cambian bastante mi recomendación inicial.

[…]

#### ¿Tu aplicación estaría obligada a implementar VERI\*FACTU?

Depende de las funcionalidades que desarrolles.

| Funcionalidad | ¿Implica desarrollar un sistema de facturación? |
|---|---|
| Gestión de clientes | No |
| Gestión de empleados | No |
| Calendario de intervenciones | No |
| Partes de trabajo | No |
| Informes de mantenimiento | No |
| Generación de facturas ordinarias | Sí |
| Generación de facturas simplificadas | Sí |
| Facturación automática mensual | Sí |
| Generación de facturas rectificativas | Sí |
| Integración con otro programa de facturación | Depende de la arquitectura |

La propia [Agencia Tributaria aclara qué documentos están afectados](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/preguntas-frecuentes/cuestiones-generales-conceptos-definiciones.html). También establece determinados controles para las facturas proforma y documentos preparatorios de facturación.

[…]

#### ¿La competencia incluye VERI\*FACTU?

He comprobado individualmente las cinco aplicaciones principales que te recomendé en el informe anterior.

> **Nota de edición** — La comparación original incluía Mantenim, TECNIJOB, AppSat, STEL Order y TecniCRM.

Los cinco anuncian compatibilidad. Son prestaciones declaradas por sus fabricantes, sin que haya realizado una auditoría independiente de su cumplimiento.

Incluso he localizado las declaraciones responsables de dos de ellos, que te recomiendo leer para entender qué tendrías que preparar como desarrollador.

- [Declaración responsable de STEL Order 3.24.1](https://cdn-www.stelorder.com/wp-content/uploads/2025/07/verifactu-declaracion-responsable.pdf).
- [Declaración responsable de AppSat 4.0.4](https://ayuda.appsat.net/wp-content/uploads/2025/09/DECLARACION-RESPONSABLE-DEL-SISTEMA-INFORMATICO-DE-FACTURACION-v4.0.4-2.pdf).

#### ¿Cuándo es obligatorio?

El Gobierno ha vuelto a aplazar los plazos mediante el Real Decreto-ley 43/2026, de 24 de noviembre.

A fecha de hoy, 13 de diciembre de 2026, la situación es la siguiente.

| Afectado | Plazo general |
|---|---|
| Fabricantes de software de facturación | Desde el 29 de julio de 2025 |
| Empresas sujetas al reglamento | Antes del 6 de octubre de 2028 |
| Autónomos sujetos al reglamento | Antes del 6 de octubre de 2028 |

Puedes comprobarlo en la [última nota informativa de Hacienda](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/nota-informativa-ampliacion-plazo-adaptacion-facturacion.html) y en sus [preguntas frecuentes sobre los plazos de adaptación](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/preguntas-frecuentes/cuestiones-generales-ambitos-aplicacion.html).

Existen excepciones y particularidades, entre ellas las empresas acogidas al SII y determinados regímenes forales.

> **Nota de edición** — Las fechas corresponden al momento del diálogo. Para implementar, véanse el [alcance y las fuentes de facturación](facturacion.md).

#### ¿Qué supone técnicamente implementar VERI\*FACTU?

Vamos a suponer que desarrollamos nuestra aplicación de mantenimiento con una arquitectura similar a tus proyectos actuales, utilizando PHP, MySQL y una aplicación web adaptable a dispositivos móviles.

Cuando un administrativo pulse el botón de emitir factura, el sistema deberá realizar una serie de operaciones.

1. Validar los datos fiscales del emisor y del destinatario.
2. Calcular […]
3. Asignar una numeración correlativa y una serie.
4. Generar el registro de facturación correspondiente.
5. Calcular su huella digital o *hash*.
6. Encadenarlo con el registro anterior.
7. Generar el código QR tributario correspondiente.
8. Enviar el registro a la Agencia Tributaria en modalidad VERI\*FACTU.
9. Procesar la respuesta de Hacienda.
10. Generar el documento definitivo para el cliente y conservar la trazabilidad.

También tendremos que gestionar situaciones más complejas.

- Una factura emitida incorrectamente.
- Una factura rectificativa.
- Una caída de los servidores de Hacienda.
- Una interrupción de Internet.
- Dos administrativos facturando simultáneamente.
- Un certificado digital caducado.
- Un registro rechazado por la AEAT.
- Un cliente que pulsa dos veces el botón de emitir.
- Decenas de empresas utilizando nuestra aplicación simultáneamente, cada una con sus propios datos fiscales.

La AEAT proporciona públicamente la documentación necesaria.

- [Documentación técnica oficial y entorno de pruebas](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/informacion-tecnica.html).
- [Real Decreto 1007/2023 actualizado](https://www.boe.es/buscar/act.php?id=BOE-A-2023-24840).
- [Orden HAC/1177/2024 con las especificaciones técnicas](https://www.boe.es/buscar/act.php?id=BOE-A-2024-22138).

> **Nota de edición** — La secuencia original sirve como explicación inicial. El diseño posterior distingue la generación del registro y la respuesta asíncrona de la AEAT. La elección de tecnologías sigue abierta.

#### ¿Necesitarías homologar el programa en Hacienda?

Hacienda establece un sistema de **autocertificación mediante declaración responsable del fabricante**.

Como productor del software tendrías que identificar el producto, sus funcionalidades, sus componentes, su versión y declarar que cumple con los requisitos establecidos.

Cada versión del sistema de facturación debe disponer de su correspondiente declaración responsable.

Puedes consultar los [ejemplos oficiales de declaraciones responsables publicados por Hacienda](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/informacion-tecnica/ejemplo-declaracion-responsable.html).

[…]

**Hay tres maneras de incorporar la facturación**

#### Opción A. Integrarse con un programa de facturación existente

Podríamos conectar nuestra aplicación con programas como los siguientes.

- Holded.
- [FacturaDirecta](https://www.facturadirecta.com/desarrolladores/api/guias/verifactu/).

Por ejemplo, Holded permite crear un borrador de factura mediante su API y esperar a que el administrativo lo apruebe.

[…]

Habría que revisar las responsabilidades concretas de nuestro conector según sus funciones.

#### Opción B. Desarrollar nuestra propia facturación utilizando una API especializada

He encontrado empresas que se dedican precisamente a facilitar la implantación de VERI\*FACTU a otros desarrolladores.

**Verifacti**

- [Página del producto](https://www.verifacti.com/api-verifactu).
- [Cómo preparar tu declaración responsable utilizando su API](https://www.verifacti.com/api-verifactu/declaracion-responsable).

Ofrece integración mediante JSON, generación de registros, encadenamiento, códigos QR y comunicación con Hacienda.

[…]

En este modelo, nosotros desarrollaríamos toda la interfaz de facturación, los documentos, las series, los impuestos, las correcciones y la experiencia del usuario.

El proveedor especializado gestionaría parte de la complejidad de la comunicación fiscal.

Hay un matiz importante. **Contratar una API no elimina automáticamente nuestra responsabilidad como fabricantes.** La normativa exige que cada productor aporte las declaraciones responsables correspondientes a sus componentes de facturación. [Orden HAC/1177/2024, artículo 15.4](https://www.boe.es/buscar/act.php?id=BOE-A-2024-22138).

[…]

#### Opción C. Desarrollar VERI\*FACTU completamente nosotros

Podríamos implementar directamente los servicios web de la AEAT, la generación de XML, los certificados, el encadenamiento de registros, las validaciones y la gestión de errores.

En ese caso recomendaría desarrollar exclusivamente la modalidad VERI\*FACTU con envío automático.

La [AEAT permite expresamente esta opción](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/preguntas-frecuentes/sistemas-verifactu.html), que evita algunas de las obligaciones técnicas adicionales de la modalidad NO VERI\*FACTU, como la firma individual de los registros y el registro de eventos correspondiente.

La ventaja es disponer de mayor independencia tecnológica. El inconveniente es asumir directamente el mantenimiento normativo y técnico.

[…]

VERI\*FACTU y la **facturación electrónica obligatoria entre empresas y profesionales** son dos obligaciones diferentes.

La segunda afecta al formato y al intercambio electrónico de las facturas entre empresas.

Puedes consultarlo en el [calendario oficial de la Agencia Tributaria](https://sede.agenciatributaria.gob.es/Sede/iva/factura-electronica/preguntas-frecuentes/15-inicio-aplicacion-efectiva.html).

[…]

Teniendo en cuenta los proyectos que ya has desarrollado y la posibilidad de utilizar Codex, considero viable abordar este proyecto.

Lo haría progresivamente.

1. **Primera fase.** Gestión de clientes, técnicos, contratos, visitas y partes de trabajo.
2. […]
3. **Tercera fase.** Facturación propia mediante una API especializada en VERI\*FACTU. […]
4. **Cuarta fase.** Facturación electrónica B2B […]

[…]

**Desarrollaría el módulo de facturación como un componente independiente y reutilizable en tus futuras aplicaciones.**

Cada integración tendría que revisarse fiscalmente y cumplir las obligaciones correspondientes, pero aprovecharías una parte considerable del desarrollo en varios productos.

> **Nota de edición** — La opción B es la vía inicial elegida al abrir el repositorio. La referencia preferida es Verifacti. Las otras opciones se conservan como antecedentes.

## 4. Nombre provisional

### Usuario

dime un nombre para darle al proyecto, algo que pueda usar por ahora para referirme a el y para abrir un repositorio en github nuevo

### Codex

Yo lo llamaría **Pansolvs SAT**.

[…]

Plataforma de gestión de servicios técnicos, mantenimientos, órdenes de trabajo y facturación para empresas.

SAT significa *Servicio de Asistencia Técnica*.

Es un nombre provisional que encaja con tu marca Pansolvs y te permite ampliar el producto a distintos sectores sin limitarte al mantenimiento deportivo.

## 5. Alternativa de nombre

### Usuario

dame otra opcion para tener donde elegir

### Codex

Mi segunda opción sería **ParteGo**.

[…]

Es corto, fácil de recordar y transmite movilidad y gestión de partes de trabajo.

[…]

> **Nota de edición** — El repositorio creado después por el usuario se llama `sat_local`. Su README identifica el proyecto como Pansolvs SAT.

## 6. Inicio del repositorio

### Usuario

He creado el repositorio sat_local y lo he clonado en Codex_Folder.

Quiero que iniciemos el repositorio copiando una transcripcion de este hilo, para que cuando trabaje yo, compañeros o agentes IA en el proyecto tengamos esto como base inicial del proyecto.

Quiero tambien que inicies documentacion(separarlo en varios archivos cuando corresponda) sobre todo lo importante que hemos hablado en el hilo.

- Fases iniciales de desarrolo con objetivos.
- Los diferentes modulos y funcionalidades que tendria sentido implementar en un principio, y otras recomendaciones para mas adelante.
- La opcion inicial sobre facturacion y verifactu será usar una API especializada. La opcion de "Verifacti" la verdad es que me gustó.
- Tambien me gustaria un documento en el que se listen empresas de la competencia de los que podamos usar como referencia sus soluciones para ciertos modulos y utilidades.
- El 'Foco' inicial del software, sera del tipo que hemos hablado pero sin cerrar puertas a un mercado completo. Empezaremos a desarrollar un producto valido para cualquier mercado y ajustable a distintas estructuras. Teniendo ese 'esqueleto', mas tarde podremos buscar clientes concretos y especializar la app para el mercado concreto. […] En todo caso para tener algo en mente, podemos usar "mantenimiento de instalaciones deportivas" como caso base para tener una guia conceptual de la direccion.

[…]

DIcho esto, inicia el trabajo en el repo sat_local y cualquier duda me dices
