# Casos de uso y pruebas de aceptación

[Inicio](../README.md) · [Modelo](dominio.md) · [Fases](fases.md)

Todos los datos son ficticios. Los escenarios sirven para diseñar pantallas y preparar pruebas. Los resultados son expectativas que aún deben demostrarse en la aplicación.

## Caso A. Revisión programada

**Organización A** mantiene instalaciones deportivas. **Complejo Ribera** es su cliente, con centros Norte y Sur. Hay una coordinadora, una técnica llamada Lucía, un supervisor y un responsable externo cuyo acceso se limita al centro Norte.

Para la primera demostración de F1 se usan A1–A5 con una revisión sin hallazgos y una devolución por falta de detalle. En F2 se prueba la foto interrumpida. En F3 se ejecuta la secuencia completa con la incidencia, la autorización y la publicación. Así se puede trabajar por fases sin adelantar el portal ni el módulo fiscal.

### Recorrido principal

| Paso | Acción | Resultado esperado |
| --- | --- | --- |
| A1 | Coordinación crea `OT-042` para revisar el alumbrado de la zona de atletismo de Norte. | Se conoce el alcance, la ubicación y el origen. En F1 se crea a mano. En F3 puede nacer de un plan. |
| A2 | Asigna una visita a Lucía. | Lucía encuentra la visita y las instrucciones en su agenda móvil. Un técnico ajeno a la asignación no puede editarla. |
| A3 | Lucía completa la lista, registra una luminaria deteriorada y adjunta una fotografía. | Queda documentada la revisión. El hallazgo conserva la referencia al activo y a la visita. |
| A4 | Lucía entrega el parte. El supervisor pide aclarar la zona y lo devuelve. | El motivo es visible para Lucía. El cliente aún no ve el documento. |
| A5 | Lucía corrige la zona. El supervisor valida la segunda revisión y cierra la orden de inspección. | Se conservan ambas revisiones. El hallazgo queda asignado a coordinación con la acción de solicitar autorización. |
| A6 | El supervisor publica la versión validada. | El responsable de Norte ve su parte. Ni las notas internas ni la actividad de Sur aparecen en su documento. |
| A7 | El responsable confirma la recepción del parte. | La sustitución sigue pendiente. Confirmar la recepción no equivale a autorizar otra intervención. |

### Parte esperado para el cliente

> **Complejo Ribera · Centro Norte · OT-042**
>
> Se revisó el alumbrado de la zona de atletismo. Se observó deterioro en la luminaria L-03. La revisión ha terminado y queda pendiente la autorización para sustituirla.
>
> Documento validado, revisión 2. Se adjunta la fotografía autorizada de la luminaria.

### Dos desenlaces independientes

- **Autorización aceptada.** Coordinación abre una orden relacionada con `OT-042`. Repetir la misma respuesta no genera una segunda orden. Se mantiene la incidencia hasta confirmar su resolución.
- **Autorización rechazada.** Se guarda la respuesta y su motivo. Coordinación registra el seguimiento que proceda. No aparece una orden de sustitución ni se altera el parte original.

### Cierre del periodo

Fijar el cierre antes de que llegue la respuesta sobre L-03. La siguiente tabla muestra la vista interna consolidada. Cada revisión prevista de este ejemplo tiene una única visita.

| Centro | Referencia | Origen | Situación al cierre |
| --- | --- | --- | --- |
| Norte | OT-039 | Plan | Revisión realizada y validada. |
| Sur | OT-041 | Plan | Revisión realizada y validada. Generó una actuación posterior. |
| Norte | OT-042 | Plan | Revisión validada. La sustitución de L-03 espera autorización. |
| Sur | OT-044 | Autorización ligada a OT-041 | Actuación adicional realizada y validada. |
| Sur | OT-045 | Plan | Visita aplazada al siguiente periodo. |

**Resultado esperado.** De cuatro revisiones previstas se completaron tres. Hay una revisión aplazada y una actuación adicional terminada. El total de visitas realizadas es cuatro. Queda una decisión pendiente. Si se filtra por Norte, se ven dos revisiones realizadas y la decisión sobre L-03. La vista externa solo incluye documentos publicados y autorizados para ese centro.

Al regenerar el plan, `OT-045` conserva su referencia. El informe del periodo siguiente distingue la revisión arrastrada de las nuevas. Las respuestas posteriores no reescriben el informe ya publicado.

## Caso B. Aviso puntual de climatización

**Organización B** es un profesional que coordina y ejecuta sus trabajos. Su cliente, **Biblioteca Alameda**, comunica un aviso en una sala. La organización utiliza también `OT-042` como referencia visible.

1. El profesional registra el aviso, localiza la sala y selecciona el equipo de climatización. El alta no exige contrato ni periodicidad.
2. Programa una visita propia y abre la plantilla de diagnóstico. El formulario solicita identificación del equipo, observación y acción pendiente. No aparecen campos del perfil deportivo.
3. El profesional guarda una observación sin conexión. Tras recuperar cobertura, la aplicación comprueba la asignación y sincroniza una única entrega.
4. Si el perfil permite autorrevisión, la misma persona valida el parte mediante una acción explícita. Si se configura revisión independiente, el sistema exige otro supervisor autorizado.
5. Se genera el documento con la identidad de B. El historial de `OT-042` de A permanece intacto y es inaccesible desde B.

## Qué debe poder cambiarse por configuración

| Propiedad | Organización A | Organización B |
| --- | --- | --- |
| Estructura | Coordinación, campo y supervisión separados. | Una persona reúne varias funciones. |
| Ubicación | Centro y zona de instalación deportiva. | Edificio y sala. |
| Activo | Luminaria. | Equipo de climatización. |
| Origen | Revisión periódica. | Aviso puntual. |
| Plantilla | Inspección con evidencia fotográfica. | Diagnóstico con identificación del equipo. |
| Revisión | Independiente del autor. | Autorrevisión permitida por perfil. |

## Pruebas que deben fallar de forma controlada

| ID | Preparación y acción | Resultado esperado |
| --- | --- | --- |
| P01 | Un responsable de Norte abre un enlace directo a un adjunto de Sur. | Acceso denegado sin mostrar metadatos ni el contenido. |
| P02 | Se pierde la respuesta después de recibir el parte y el móvil reintenta. | Una entrega y una copia de cada adjunto. |
| P03 | La oficina reasigna la visita mientras queda un borrador local. | Se conserva el borrador aislado. Se bloquea la entrega sin permiso y se comunica el conflicto. |
| P04 | Se publica una nueva plantilla mientras la anterior está en uso. | La visita iniciada conserva su versión. Las nuevas usan la nueva definición. |
| P05 | Un supervisor intenta cerrar una orden con una visita pendiente. | La orden sigue abierta y muestra el motivo del bloqueo. |
| P06 | Se valida un parte y se publica dos veces la misma revisión. | Se identifica la publicación existente. No se crea ninguna factura automáticamente. |

Las pruebas del proveedor se encuentran en [Facturación](facturacion.md#pruebas-de-integración).
