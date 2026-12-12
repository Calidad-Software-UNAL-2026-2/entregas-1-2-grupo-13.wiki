# Paso 8.3 — Contrato de desarrollo de software: EmergAlert

## 1. Partes y antecedentes

Para este ejercicio de la asignatura Calidad de Software, las partes desempeñan los siguientes roles:

- **EmergAlert, Grupo 13 (proveedor):** equipo encargado de diseñar, implementar, probar y entregar EmergAlert. Su representante para el ejercicio es **Jerónimo Rúa Herrera**.
- **Cliente o adquirente:** la contraparte del ejercicio, representada en el rol de **patrocinador académico** por el profesor **Albeiro Espinosa Bedoya**.

La comunicación entre las partes será directa, de organización a organización (B2B), a través de sus representantes o contactos designados. Las notificaciones de entrega, las observaciones, la aceptación y los cambios quedarán por escrito.

El Cliente requiere un piloto que permita comunicar alertas a los ciudadanos de Cali y gestionar sus reportes. El Proveedor (Grupo 13) desarrollará y entregará EmergAlert para ese fin, con las condiciones que se indican a continuación.

## 2. Objeto y alcance

El Proveedor (Grupo 13) diseñará, desarrollará, probará, integrará y dejará desplegada para el piloto de Cali una aplicación Android/iOS, un backend con almacenamiento y un panel administrativo. El piloto abarca terremotos, incendios forestales, deslizamientos y crecientes súbitas. Incluye alertas geolocalizadas, reportes ciudadanos y seguimiento de su estado, revisión y detección de posibles duplicados, priorización, estadísticas y PQRS. La especificación aplicable será la versión del Anexo 1 acordada por ambas partes.

Las alertas procedentes de SGC o IDEAM se consideran validadas por su fuente. Un reporte ciudadano, aunque se clasifique como grave, no genera por sí solo una alerta pública: requiere validación administrativa. El sistema usa la ubicación y los permisos del dispositivo para seleccionar destinatarios; informará al usuario cuando la falta de permisos impida recibir las alertas correspondientes. No incluye despliegue fuera de Cali, amenazas distintas de las indicadas, despacho de equipos de rescate ni operación permanente después del piloto.

## 3. Obligaciones y dependencias

El **Proveedor (Grupo 13)** implementará y probará los flujos pactados, protegirá los accesos, mantendrá trazabilidad entre requisitos y pruebas, informará avances y riesgos, y entregará el código, la documentación y las instrucciones de despliegue y operación. El **Cliente** facilitará los accesos e insumos bajo su control, designará usuarios para la validación, resolverá las consultas de alcance y revisará los entregables dentro del plazo pactado.

Si cambia o falla una fuente oficial, el Proveedor (Grupo 13) registrará la incidencia, avisará al Cliente y probará los mecanismos de detección y manejo del fallo con datos controlados. Una simulación acredita el comportamiento probado, pero no sustituye una prueba de integración en vivo, salvo aceptación expresa con limitaciones documentadas. Ante fallos de notificaciones push, el Proveedor (Grupo 13) distinguirá en los registros una falla de su implementación de una caída del servicio externo o de un permiso denegado. Una dependencia externa no da lugar automáticamente a una ampliación ni exime de aplicar las medidas de mitigación. Véanse los riesgos #48–#51 y #58.

## 4. Plazos, hitos y entrega

La fecha de firma e inicio prevista en este ejercicio es el **14 de diciembre de 2026**. El plazo contractual para desarrollar, validar y entregar EmergAlert es de **20 semanas** contadas desde esa fecha. El anticipo se prevé al inicio, antes de comenzar los trabajos. Los hitos vencen en las semanas fijadas a continuación; cualquier cambio de plazo deberá aprobarse por escrito según la cláusula 7. La puesta en marcha del piloto se realizará en H-06, con la infraestructura y los entornos previstos en [[08a-pmp]] y [[06b-presupuesto-curva-s]].

| Hito | Semana | Resultado y evidencia |
|---|---:|---|
| H-01 | 1 | Cierre de la planificación y formalización: alcance, requisitos de referencia y plan de trabajo confirmados por escrito. |
| H-02 | 4 | Arquitectura y entorno base; demostración de que el entorno permite desplegar y probar. |
| H-03 | 8 | Incremento 1: reportes y gestión de emergencias; demostración de un reporte y su revisión en el panel. |
| H-04 | 12 | Incremento 2: alertas geolocalizadas; pruebas de ubicación, permisos y notificaciones en Android e iOS. |
| H-05 | 17 | Incremento 3: priorización y servicios complementarios; pruebas de reportes graves, estadísticas y PQRS, según los requisitos del incremento. |
| H-06 | 20 | Solución integrada, paquete de despliegue para Cali, manuales, informe de verificación y validación, y acta de entrega y aceptación. |

Los MVP de cada incremento se presentarán desplegados en el entorno acordado para que el Cliente pueda revisarlos. En H-06 se entregará la versión integrada y operativa, identificada y reproducible: el código fuente completo del proyecto y sus notas de versión, componentes desplegables para Android/iOS, backend y panel, instrucciones de configuración sin secretos, manuales técnicos, de usuario y administración, e informe de pruebas. El código fuente completo se entregará mediante el repositorio versionado en GitHub, con la versión de cada entrega identificada. El Proveedor (Grupo 13) dará al Cliente acceso al repositorio y a los MVP desplegados. Se entregará al Cliente una cuenta administrativa que le permitirá delegar funciones y crear usuarios con los niveles de acceso definidos para el sistema. Las credenciales se transferirán por separado por un canal seguro y no se incluirán en GitHub. El inventario final registrará la versión, ubicación, destinatario y estado de cada entregable. Referencias: [[06b-presupuesto-curva-s]], [[08a-pmp]] y #87–#90.

## 5. Aceptación

El Proveedor (Grupo 13) notificará cada entrega directamente al Cliente por escrito (B2B) e indicará la versión, los requisitos cubiertos, las condiciones de prueba y la evidencia. El Cliente tendrá un máximo de **siete días calendario desde la notificación de la entrega** para aceptar por escrito o devolver observaciones vinculadas a un criterio pactado. El Proveedor (Grupo 13) presentará las correcciones y la evidencia de las nuevas pruebas en el plazo que acuerden las partes. Recibir archivos o guardar silencio no equivale a aceptar. El acta indicará los criterios verificados y, si hubo excepciones expresamente acordadas, su alcance, responsable y fecha de cierre.

La aceptación final en H-06 se basa en los criterios del Anexo 1 y en verificar que la versión integrada está operativa en la infraestructura planificada, con documentación y acceso administrativo para el Cliente. Durante las revisiones se usarán usuarios ficticios y podrán usarse alertas simuladas o alertas reales de fuentes oficiales como insumo. Las notificaciones de prueba solo se enviarán a cuentas o dispositivos de prueba, no a la población.

## 6. Precio y pagos

El precio fijo por el alcance pactado es de **COP 400.000.000**. El esquema comprende un **anticipo de COP 118.000.000 (29,5 %)** para iniciar y **seis pagos de COP 47.000.000 (11,75 % cada uno)** al acreditarse el cumplimiento de cada hito. Todos los valores contractuales indicados se expresan **sin IVA**. El anticipo se imputa al precio total; no es un cargo adicional.

| Concepto | Condición de pago | Valor (COP) |
|---|---|---:|
| Anticipo | Al inicio, antes de comenzar los trabajos | 118.000.000 |
| H-01 | Cierre de planificación y formalización, semana 1 | 47.000.000 |
| H-02 | Arquitectura y entorno base, semana 4 | 47.000.000 |
| H-03 | Cierre del incremento 1, semana 8 | 47.000.000 |
| H-04 | Cierre del incremento 2, semana 12 | 47.000.000 |
| H-05 | Cierre del incremento 3, semana 17 | 47.000.000 |
| H-06 | Entrega y aceptación final, semana 20 | 47.000.000 |
| **Total** | | **400.000.000** |

El cierre de H-01 a H-05 se dejará por escrito con evidencia del cumplimiento del hito; el pago correspondiente no equivale a la aceptación final del software ni inicia la garantía. H-06 se acredita con el acta de aceptación final. Cada pago por hito deberá hacerse en un máximo de **siete días calendario desde su aprobación por escrito**. La responsabilidad por el costo de la nube durante la operación se establece en la cláusula 9. Las cifras son parte del ejercicio académico y no constituyen un compromiso real de pago del patrocinador.

El presupuesto del Paso 6 es una referencia de planificación: **COP 270.250.513** de línea base de costos y **COP 297.275.564** de presupuesto total incluida la reserva de gestión. Ninguna cifra se convierte por sí sola en precio ni en pago al Proveedor (Grupo 13).

## 7. Seguimiento, cambios y escalamiento

El Proveedor (Grupo 13) informará semanalmente el avance frente a los hitos, los bloqueos y las medidas correctivas. Si se solicita un cambio, registrará qué requisito, entregable, costo, plazo y riesgo se verían afectados. Los contactos operativos revisarán la solicitud; solo las personas facultadas por ambas partes podrán autorizarla por escrito mediante un **otrosí** cuando se modifiquen las condiciones del contrato. Añadir una quinta amenaza, ampliar el piloto fuera de Cali o incorporar otra fuente oficial requiere ese trámite. El contrato y sus anexos vigentes prevalecerán sobre una edición posterior no aprobada de la wiki o del PMP.

Ante una incidencia que comprometa alertas, privacidad o acceso administrativo, el Proveedor (Grupo 13) notificará directamente al Cliente de inmediato al detectar el incidente, por el canal directo B2B, y preservará la evidencia y propondrá medidas de contención y corrección. Si no hay acuerdo en el nivel operativo, se escalará a los representantes designados.

## 8. Propiedad intelectual, confidencialidad y datos

Tras la aceptación final y el pago íntegro, el Proveedor (Grupo 13) cederá al Cliente todos los derechos patrimoniales transferibles que le correspondan sobre el código y la documentación desarrollados específicamente para EmergAlert, para su explotación en todo el mundo y durante el plazo legal de protección. La cesión incluye la reproducción, el despliegue, la modificación, la adaptación, la distribución y la comunicación pública. No comprende los derechos morales ni derechos sobre componentes preexistentes o de terceros, que conservarán sus licencias. El Proveedor (Grupo 13) entregará, junto a la aplicación operativa, el **código fuente completo** de lo desarrollado y el inventario de dependencias y sus licencias, con instrucciones suficientes para compilarlo, desplegarlo y mantenerlo.

Las partes mantendrán la confidencialidad de la información reservada. Durante la operación, el Proveedor (Grupo 13) se encargará de proteger y conservar los datos del sistema y sus respaldos, y limitará el acceso al personal autorizado. El personal contratado por el Cliente accederá solo a los datos que necesite para operar el piloto. Al cierre de la operación, el Proveedor (Grupo 13) entregará al adquirente, por un canal seguro y mediante acta, los datos y respaldos cuya entrega esté autorizada, el inventario y la documentación para su uso. Después revocará sus accesos y eliminará las copias que no esté obligado a conservar. El traspaso no implica divulgar los datos ni transferir derechos sobre datos personales. Antes de usar datos reales se precisarán las finalidades, los plazos de conservación y los roles de tratamiento conforme a la Ley 1581 de 2012. No se publicarán datos reales ni credenciales en repositorios abiertos.

## 9. Garantía y soporte

La garantía y el mantenimiento correctivo tienen una duración de **un año desde el acta de aceptación final**. A partir de esa aceptación, para efectos de planificación se estima **un año de operación** sin fijar una duración contractual para el piloto en Cali. Durante ese año, el Proveedor (Grupo 13) asumirá el costo del servicio en la nube. La operación cotidiana estará a cargo del personal contratado por el Cliente. Al cumplirse el año, el Proveedor (Grupo 13) entregará al Cliente la versión actualizada del código fuente mediante GitHub y traspasará de forma segura la información y los respaldos autorizados según la cláusula 8. Completado el traspaso, apagará el servicio desplegado en la nube que financiaba. Si el Cliente quiere mantenerlo en operación, deberá desplegarlo en infraestructura bajo su responsabilidad. El mantenimiento no cubre ampliaciones o nuevas funcionalidades ni fallas de terceros que el software maneje según lo acordado.

Los defectos podrán reportarse mediante **PQRS de los usuarios o directamente por el Cliente**. El Proveedor (Grupo 13) registrará y clasificará el reporte, corregirá sin costo adicional los defectos cubiertos y entregará evidencia de prueba. Se mantiene el RNF-06 del Anexo 1: **promedio de diagnóstico y corrección no superior a 24 horas** desde el registro del defecto; no es un máximo individual por caso.

## 10. Retrasos, terminación y controversias

Ante un atraso atribuible al Proveedor (Grupo 13) en un hito sujeto a penalidad, el Cliente notificará el incumplimiento. No habrá un plazo adicional de subsanación para el cálculo: la mora se cuenta desde el vencimiento del hito. No se cobra por fracciones de semana. Se aplicará un descuento del **1 % del valor total del contrato por cada semana completa de atraso** en el hito afectado, con un tope del **5 % del valor total del contrato por cada hito atrasado**. Sobre el precio fijo de COP 400.000.000, el descuento es de **COP 4.000.000 por semana**, hasta **COP 20.000.000 por hito**. La penalidad se deducirá del pago del hito atrasado. No se duplicará el cobro si el mismo hecho genera atraso en varios hitos durante el mismo período. Si el Proveedor (Grupo 13) presentó a tiempo la entrega completa conforme a los criterios aplicables, el período de revisión del Cliente no se contará como atraso imputable al Proveedor (Grupo 13). No se aplicará automáticamente por una caída externa demostrada, por falta de accesos bajo responsabilidad del Cliente o por un cambio aprobado, en la medida en que el hecho explique el atraso y se hayan cumplido los deberes de aviso y mitigación. Un adaptador no probado, una validación administrativa omitida o una configuración incorrecta de notificaciones no se justifican como fallas externas.

Cualquiera de las partes podrá solicitar la terminación anticipada por incumplimiento material conforme al procedimiento acordado. Al liquidar el contrato se dejará por escrito el porcentaje del alcance total que quedó pendiente, con base en los entregables y la evidencia de avance. El Proveedor (Grupo 13) devolverá ese porcentaje del anticipo de COP 118.000.000, con un **tope del 50 % del anticipo (COP 59.000.000)**, sobre los valores sin IVA de la cláusula 6. **No se devolverán los pagos de hitos cumplidos y aceptados.** El acta de cierre registrará la devolución, los entregables aceptados, el estado del trabajo restante y el traspaso o eliminación de datos y accesos según la cláusula 8.

**Solución de desacuerdos.** Primero, los representantes se reunirán para tratar el desacuerdo y dejarán constancia escrita del resultado. Si llegan a un acuerdo que modifica el contrato, lo formalizarán mediante un **otrosí**. Si no hay acuerdo y el asunto es conciliable, acudirán a **conciliación ante un centro autorizado en Medellín**. Si la conciliación no prospera, podrán acudir a la autoridad competente según la naturaleza y el régimen aplicable al contrato. Se propone la ley colombiana.

## 11. Firmas

| Por el adquirente (rol académico) | Por el Proveedor (Grupo 13) |
|---|---|
| Albeiro Espinosa Bedoya, patrocinador académico | Jerónimo Rúa Herrera, representante del Grupo 13 (proveedor) |
| Constancia académica: [si aplica] | Constancia académica: [si aplica] |

## Anexo 1. Especificación y criterios de aceptación

**Base a versionar antes de firmar:** [[04b-declaracion-alcance]], [[02e-requisitos-interfaz]] y registro de RF/RNF. Los casos siguientes resumen criterios clave y no sustituyen la especificación completa.

| Criterio | Comprobación y evidencia |
|---|---|
| Alerta oficial pertinente | Inyectar un evento de fuente oficial y comprobar que la alerta se dirige al área afectada sin revisión administrativa adicional. Incluir dispositivos dentro y fuera del área y pruebas con permisos activados y desactivados. |
| Reporte ciudadano y publicación | Registrar un reporte, verificar su aparición en el panel y comprobar que un usuario sin autorización no lo pueda validar ni publicar. La alerta solo podrá partir del flujo autorizado. |
| Reporte grave | Medir desde que la plataforma recibe el reporte grave hasta que su prioridad preliminar es visible en el panel: **menos de 2 s**. Comprobar por separado que priorizar no publica el reporte (#65). |
| Rendimiento (RNF-02) | **Menos de 2 s** en cada flujo: desde que la emergencia validada se registra o publica en la base de datos hasta que la notificación llega al dispositivo; desde la acción del usuario hasta la respuesta visible de la app; y desde el envío de información hasta que está disponible para el destinatario (#40). Pactar condiciones de red, permisos y carga. |
| Disponibilidad y mantenibilidad | Disponibilidad **mínima de 99,9 %** durante la ventana acordada. Por separado, tiempo **promedio no superior a 24 h** desde el registro del defecto hasta su diagnóstico y corrección. Para la aceptación contractual rigen los umbrales expresados en este anexo. |
| Usabilidad, accesibilidad y escalabilidad | SUS **superior a 70** (#39); cobertura de accesibilidad del **100 % de funciones críticas y al menos 90 % de las demás** (#42), con funciones y método acordados; prueba de carga con los escenarios acordados y objetivos verificables (#43). |

## Anexo 2. Referencias para la entrega y la operación

- **Pagos:** precio, anticipo, seis pagos por hito, plazo e IVA excluido definidos en la cláusula 6.
- **Operación y soporte:** la cláusula 4 define la infraestructura planificada y la entrega de la cuenta administrativa con permisos por nivel. La comunicación directa con el Cliente se define en la cláusula 1. La cláusula 9 define el año de mantenimiento, la operación estimada y el costo de nube a cargo del Proveedor (Grupo 13).
- **Cambios y controversias:** los incidentes críticos se notifican de inmediato por el canal B2B, según la cláusula 7. La cláusula 10 establece reunión directa, conciliación y otrosí cuando se acuerde modificar el contrato. La penalidad no tiene plazo adicional de subsanación.
- **Propiedad y datos:** anexar el inventario de componentes propios y de terceros y, antes del tratamiento de datos reales, precisar las finalidades, los roles y el plazo de conservación conforme a la cláusula 8.

**Referencias de preparación:** Albeiro Espinosa Bedoya, *Gestión de Proveedores y Acuerdos*, diapositivas 37–43; [[05a-intro-gestion-riesgos]], [[06b-presupuesto-curva-s]] y [[08a-pmp]]. Referencias legales para revisión: Ley 1581 de 2012; Ley 23 de 1982, arts. 30 y 183, este último modificado por el art. 181 de la Ley 1955 de 2019; Ley 2220 de 2022, art. 3.

