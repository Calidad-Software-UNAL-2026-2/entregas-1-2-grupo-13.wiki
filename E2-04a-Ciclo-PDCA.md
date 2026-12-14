# Entrega 2 — Paso 4a: Ciclo PDCA

El ciclo PDCA (Planificar, Hacer, Verificar y Actuar) constituye una metodología de mejora continua orientada a identificar problemas en los procesos, analizar sus causas, implementar acciones de mejora y evaluar los resultados obtenidos.

En EmergAlert, su aplicación se centra en el proceso A02 — Evaluación y control del proyecto, con el objetivo de reducir el tiempo de respuesta ante desviaciones y mejorar la gestión de las acciones correctivas.

El desarrollo del ciclo parte del análisis de los resultados del KPI-3, considerando las metas y los umbrales de alerta establecidos para el proceso, así como su incidencia en el cumplimiento del cronograma y los objetivos de calidad del proyecto.


---

## 0. Disparo

- **Proceso crítico elegido y por qué:** A02 — Evaluación y control del proyecto, caracterizado en [[07d-Proceso-Evaluacion-control-proyecto]] y cuyos indicadores se encuentran definidos en [[E2-03c-KPI-Evaluacion-Control]].

  Se selecciona este proceso debido a su relación con la calidad, los riesgos y la ruta crítica de EmergAlert. Una gestión inadecuada de las desviaciones puede ocasionar que los problemas identificados durante el desarrollo permanezcan sin atención, comprometiendo el cumplimiento de los requisitos de calidad y los plazos establecidos en el cronograma.

- **Momento del cronograma en que ocurre:** Durante el desarrollo del segundo incremento de EmergAlert, correspondiente al hito H-04 — Alertas geolocalizadas, específicamente en el seguimiento de las siguientes actividades:

  - ACT-12 (#79): Implementar la integración con SGC e IDEAM.
  - ACT-13 (#80): Implementar la identificación de áreas de afectación.
  - ACT-15 (#82): Implementar la consulta y gestión de alertas.

  Durante el seguimiento de estas actividades se identificaron demoras en la aprobación de las acciones correctivas. Esta situación requiere atención prioritaria, debido a que las tres actividades pertenecen a la ruta crítica del proyecto y no cuentan con holgura para absorber posibles retrasos.

- **KPI que cruzó su umbral de alerta:** KPI-3 — Tiempo de respuesta ante desviaciones.

  Este indicador responde a la pregunta P3 del objetivo GQM definido en [[E2-03c-KPI-Evaluacion-Control]]: ¿Las desviaciones detectadas reciben una acción correctiva a tiempo?

- **Qué pasó:** Durante el desarrollo del segundo incremento de EmergAlert se identificaron cinco desviaciones relacionadas con la integración de fuentes oficiales, la identificación de áreas de afectación y la consulta y gestión de alertas.

  Las desviaciones fueron registradas en GitHub Issues; sin embargo, transcurrió un promedio de 7 días laborables entre su registro y la aprobación de las acciones correctivas correspondientes, superando el umbral de alerta de 5 días establecido para el KPI-3 del proceso A02.

  Esta demora dificulta la atención oportuna de los problemas y pone en riesgo el cumplimiento del cronograma, dado que las actividades afectadas pertenecen a la ruta crítica del proyecto. Ante esta situación, se inicia un ciclo PDCA para identificar las causas de las demoras y mejorar el procedimiento de aprobación de las acciones correctivas.

- **Valor observado del KPI (línea base del ciclo):** 7 días laborables.

- **Umbral de alerta del KPI:** Más de 5 días laborables.

- **Meta del KPI:** 3 días laborables o menos.

La línea base se obtiene a partir de los tiempos de respuesta de las cinco desviaciones identificadas durante el segundo incremento. Para cada desviación se contabilizan los días laborables transcurridos entre su registro y la aprobación de la acción correctiva correspondiente.

| **Desviación** | **Problema identificado** | **Actividad relacionada** | **Tiempo de respuesta (días laborables)** |
|---|---|---|---:|
| D-01 | Inconsistencias en el procesamiento de información proveniente del SGC y del IDEAM. | ACT-12 (#79) | 6 |
| D-02 | Manejo insuficiente de los errores de comunicación con las fuentes oficiales. | ACT-12 (#79) | 8 |
| D-03 | Inconsistencias en los criterios de identificación de áreas de afectación. | ACT-13 (#80) | 7 |
| D-04 | Diferencias entre las áreas de afectación esperadas y las obtenidas. | ACT-13 (#80) | 6 |
| D-05 | Inconsistencias en la información presentada durante la consulta y gestión de alertas. | ACT-15 (#82) | 8 |
| **Total** | | | **35** |

De acuerdo con la definición operativa del KPI-3 establecida en [[E2-03c-KPI-Evaluacion-Control]], el tiempo promedio de respuesta se calcula mediante:

$$
KPI_3=\frac{\sum_{i=1}^{n}t_i}{n}
$$

Donde:

- $t_i$: tiempo transcurrido entre el registro de cada desviación y la aprobación de su acción correctiva, expresado en días laborables.
- $n$: número de desviaciones consideradas en la medición.

Sustituyendo los valores registrados:

$$
KPI_3=\frac{6+8+7+6+8}{5}=\frac{35}{5}=7\text{ días laborables}
$$

Este resultado constituye la línea base del ciclo PDCA, puesto que representa el desempeño inicial del proceso A02 antes de implementar las acciones de mejora y servirá como referencia para evaluar su efectividad.

- **Por qué es una señal real de desviación y no una variación normal:**

  El tiempo promedio de respuesta de 7 días laborables supera en 2 días el umbral de alerta y en 4 días la meta establecida para el KPI-3. Asimismo, las cinco desviaciones analizadas presentan tiempos de respuesta superiores al umbral de alerta, con una mediana de 7 días y una desviación estándar muestral de 1 día. Estos resultados evidencian que las demoras son recurrentes y no corresponden a un caso aislado.

  Dado que el seguimiento del proyecto se realiza semanalmente, los tiempos de respuesta superiores a 5 días laborables retrasan la toma de decisiones y el tratamiento oportuno de las desviaciones. Esta situación adquiere mayor relevancia al involucrar actividades pertenecientes a la ruta crítica, cuya demora puede afectar el cumplimiento del cronograma y los objetivos de calidad del incremento.

  El incumplimiento del umbral de alerta y la recurrencia de las demoras justifican el inicio del ciclo PDCA, orientado a identificar las causas del problema y mejorar el desempeño del proceso A02 en la aprobación de acciones correctivas.

---

## 1. Planificar

### 1.1 Diagrama de Ishikawa

El diagrama de Ishikawa permite identificar y organizar las posibles causas de un problema, facilitando el análisis de los factores que afectan el desempeño de un proceso.

En el proceso A02 — Evaluación y control del proyecto, el problema identificado corresponde al tiempo promedio de respuesta ante desviaciones, cuyo valor de 7 días laborables supera el umbral de alerta de 5 días establecido para el KPI-3.

Para analizar las causas de este incumplimiento, se consideran cuatro categorías: personas, proceso, herramientas e información. Estas permiten evaluar los factores organizativos y operativos que intervienen en el registro, análisis y aprobación de las acciones correctivas.

**Figura 1. Diagrama de Ishikawa — Demoras en la aprobación de acciones correctivas.**

<p align="center">
  <img width="850" alt="Diagrama de Ishikawa - Evaluación y control" src="https://github.com/user-attachments/assets/ccc9ea9f-38c3-484c-98c0-b31a29a60cc9" />
</p>


A continuación, se describen las posibles causas identificadas en cada categoría y su relación con el problema.

| **Categoría** | **Causa** | **Explicación** |
|---|---|---|
| Personas | Falta de claridad en la asignación de responsabilidades de aprobación. | Los integrantes del equipo identifican y registran las desviaciones, pero no existe suficiente claridad sobre quién tiene la autoridad para aprobar las acciones correctivas. Esto genera consultas adicionales entre los responsables y retrasa la toma de decisiones. |
| Proceso | Ausencia de plazos de aprobación y mecanismos de escalamiento. | El procedimiento de evaluación y control no establece un plazo interno para aprobar las acciones correctivas ni determina cómo proceder cuando una decisión permanece pendiente. Como consecuencia, algunas desviaciones continúan sin atención hasta la siguiente reunión de seguimiento. |
| Herramientas | Falta de estandarización en el registro de desviaciones. | Los registros realizados mediante GitHub Issues no cuentan con una estructura uniforme que permita identificar fácilmente la acción correctiva propuesta, el responsable de su aprobación, el plazo y el estado de la decisión. Esto dificulta el seguimiento de las acciones pendientes. |
| Información | Dispersión de las evidencias y de la información sobre el impacto de las desviaciones. | La información necesaria para evaluar las desviaciones se encuentra distribuida entre los registros de actividades, los resultados de las evaluaciones y los comentarios de seguimiento. Por tanto, los responsables deben recopilar y revisar información adicional antes de aprobar las acciones correctivas. |

Las causas identificadas están relacionadas principalmente con la organización del procedimiento de aprobación de acciones correctivas. La falta de responsabilidades claramente definidas, plazos de aprobación, registros estandarizados e información consolidada dificulta la toma oportuna de decisiones y contribuye al aumento del tiempo de respuesta del proceso A02.

A partir de estas posibles causas, se aplica la técnica de los cinco porqués para profundizar en el origen del problema y determinar la causa raíz sobre la cual se deben orientar las acciones de mejora.

### 1.2 Cinco porqués

La técnica de los cinco porqués consiste en analizar sucesivamente las causas de un problema hasta identificar su origen. Su aplicación permite orientar las acciones de mejora hacia los factores que generan el problema, en lugar de atender únicamente sus consecuencias.

A partir del diagrama de Ishikawa, se profundiza en la falta de claridad en las responsabilidades de aprobación y en la ausencia de un procedimiento que establezca los plazos y mecanismos de seguimiento de las acciones correctivas.

| **N.º** | **¿Por qué?** | **Respuesta** |
|:---:|---|---|
| 1 | ¿Por qué el tiempo promedio de respuesta ante desviaciones alcanzó 7 días laborables? | Porque las acciones correctivas permanecieron pendientes de aprobación durante varios días después del registro de las desviaciones. |
| 2 | ¿Por qué las acciones correctivas permanecieron pendientes de aprobación? | Porque los integrantes del equipo tuvieron que realizar consultas adicionales para determinar quién debía aprobarlas y recopilar la información necesaria para tomar una decisión. |
| 3 | ¿Por qué fue necesario realizar consultas adicionales? | Porque los registros de las desviaciones no incluían de manera uniforme las evidencias, el análisis de impacto, el responsable de aprobación y el plazo correspondiente. |
| 4 | ¿Por qué los registros no incluían esta información de manera uniforme? | Porque el proceso de evaluación y control no contaba con un procedimiento común que estableciera cómo registrar, analizar y aprobar las acciones correctivas. |
| 5 | ¿Por qué no se había establecido un procedimiento común? | Porque, durante la planificación del proceso A02, se definieron las actividades generales de evaluación y control, pero no se detallaron las responsabilidades de aprobación, los plazos internos de respuesta ni los mecanismos de escalamiento de las decisiones pendientes. |

El análisis permite identificar que las demoras en la aprobación de las acciones correctivas están relacionadas principalmente con la falta de una definición detallada del procedimiento para el tratamiento de las desviaciones.


### 1.3 Hipótesis de causa raíz

**Causa raíz identificada:** Definición insuficiente del procedimiento de aprobación de acciones correctivas del proceso A02 — Evaluación y control del proyecto, particularmente en lo relacionado con la asignación de responsabilidades, la información requerida para la toma de decisiones, los plazos de aprobación y los mecanismos de escalamiento.

Esta causa permite explicar los problemas identificados en las cuatro categorías del diagrama de Ishikawa. La ausencia de un procedimiento común dificulta la coordinación entre los integrantes del equipo, genera diferencias en los registros de las desviaciones y retrasa la disponibilidad de la información necesaria para aprobar las acciones correctivas.

La causa identificada se encuentra dentro del alcance de gestión del equipo de EmergAlert, por lo que puede abordarse mediante la organización de los procedimientos de trabajo y el aprovechamiento de las herramientas existentes, sin requerir modificaciones en los servicios externos del SGC o del IDEAM.

Para abordar el problema se establecen tres niveles de intervención:

| **Tipo de intervención** | **Aplicación en EmergAlert** |
|---|---|
| Corrección | Gestionar la aprobación de las acciones correctivas que se encuentran pendientes. |
| Acción correctiva sobre el proceso | Establecer un procedimiento común que permita eliminar las causas de las demoras en la aprobación de las acciones correctivas y prevenir su recurrencia. |
| Mejora continua | Realizar el seguimiento periódico del KPI-3, evaluar el desempeño del procedimiento e incorporar las prácticas que permitan mantener y mejorar los resultados obtenidos. |

**Hipótesis de mejora:** Si se establece un procedimiento común para el registro, análisis y aprobación de las acciones correctivas, con responsabilidades, plazos y mecanismos de escalamiento claramente definidos, el tiempo promedio de respuesta ante desviaciones podrá reducirse de 7 días laborables a 3 días laborables o menos.

La hipótesis se evaluará mediante una prueba piloto, utilizando la definición operativa, la unidad de medida y los criterios de evaluación del KPI-3 establecidos en [[E2-03c-KPI-Evaluacion-Control]].

Este análisis se encuentra alineado con las prácticas de selección de resultados e identificación de causas establecidas en el área de proceso de Análisis y Resolución de Causas (CAR) de CMMI-DEV v1.3.


### 1.4 Plan de acción

El plan de acción tiene como objetivo reducir el tiempo promedio de respuesta ante desviaciones mediante la implementación de un procedimiento que establezca las responsabilidades, la información requerida, los plazos de aprobación y los mecanismos de seguimiento de las acciones correctivas.

El procedimiento se implementará inicialmente mediante una prueba piloto en las actividades del segundo incremento, con el propósito de evaluar su desempeño antes de incorporarlo a la metodología de trabajo del proyecto.

| **Acción** | **Responsable** | **Plazo** |
|---|---|---|
| **A1. Definir el procedimiento para el tratamiento de desviaciones.** Establecer las actividades de registro, análisis, aprobación, ejecución y verificación de las acciones correctivas, así como los responsables de cada una. | Equipo del proyecto, con apoyo del analista de calidad y mejora continua. | Día laborable 1 del ciclo. |
| **A2. Estandarizar el registro de desviaciones.** Elaborar una plantilla en GitHub Issues que incluya la actividad o requisito afectado, la descripción del problema, las evidencias, el análisis de impacto, la acción propuesta, el responsable de aprobación y la fecha límite. | Analista de calidad y mejora continua. | Día laborable 2 del ciclo. |
| **A3. Establecer plazos y mecanismos de seguimiento.** Definir un plazo interno de aprobación de 3 días laborables y revisar las decisiones pendientes al finalizar el segundo día. Cuando una desviación permanezca sin aprobación, se notificará al responsable autorizado para priorizar su atención. | Responsable del proceso A02, designado mediante la acción A1. | Día laborable 2 del ciclo. |
| **A4. Implementar una prueba piloto.** Socializar el procedimiento con los integrantes del equipo y aplicarlo al tratamiento de cinco nuevas desviaciones relacionadas con las actividades ACT-12 (#79), ACT-13 (#80) y ACT-15 (#82). | Responsable del proceso A02 y responsables técnicos de las actividades involucradas. | Días laborables 3 a 7 del ciclo. |
| **A5. Evaluar los resultados.** Verificar el cumplimiento del procedimiento, consolidar los registros de las desviaciones atendidas y calcular el tiempo promedio de respuesta obtenido durante la prueba piloto. | Analista de calidad y mejora continua. | Al cierre de la prueba piloto. |

La asignación de responsabilidades se realiza de acuerdo con las funciones requeridas para la ejecución del procedimiento. La autoridad encargada de aprobar las acciones correctivas deberá quedar formalmente establecida en el Plan de Gestión del Proyecto (PMP).

El plazo interno de 3 días laborables se establece como una medida de control orientada al cumplimiento de la meta del KPI-3. La revisión de las decisiones pendientes al finalizar el segundo día permite identificar oportunamente los casos que requieren atención prioritaria.

**Valor del KPI que se espera alcanzar:** 3 días laborables o menos, correspondiente a la meta establecida en [[E2-03c-KPI-Evaluacion-Control]].

#### Fundamentación normativa del plan de acción

Las acciones propuestas se encuentran alineadas con las disposiciones normativas aplicables al proceso de evaluación y control del proyecto, así como con las prácticas de análisis y resolución de causas.

| **Referencia normativa** | **Aplicación en el plan de acción** |
|---|---|
| ISO/IEC/IEEE 12207:2017 — 6.3.2.3 a.1 | Complementar la estrategia de evaluación y control mediante la definición del procedimiento para el tratamiento de desviaciones. |
| ISO/IEC/IEEE 12207:2017 — 6.3.2.3 b.10 | Estandarizar el registro y la comunicación de los resultados de las actividades de evaluación. |
| ISO/IEC/IEEE 12207:2017 — 6.3.2.3 c.1 | Establecer las acciones necesarias para atender los problemas identificados. |
| CMMI-DEV v1.3 — GP 2.4 | Asignar las responsabilidades y autoridades necesarias para la ejecución del proceso. |
| CMMI-DEV v1.3 — PMC SP 2.1 y SP 2.2 | Analizar los problemas identificados y establecer las acciones correctivas correspondientes. |
| CMMI-DEV v1.3 — CAR SP 2.1 | Implementar las acciones propuestas a partir del análisis de las causas del problema. |

El alcance del plan se limita a mejorar la ejecución del proceso A02, sin modificar los requisitos funcionales, los requisitos no funcionales ni los compromisos contractuales establecidos para EmergAlert.


---

## 2. Hacer

El plan de acción se implementó mediante una prueba piloto simulada durante el segundo incremento de EmergAlert, específicamente en el seguimiento de las actividades ACT-12 (#79), ACT-13 (#80) y ACT-15 (#82).

Durante los dos primeros días laborables del ciclo, el equipo definió el procedimiento para el tratamiento de las desviaciones, estableció las responsabilidades correspondientes y elaboró una plantilla común para su registro en GitHub Issues. Asimismo, se estableció un plazo interno de aprobación de 3 días laborables y un mecanismo de seguimiento de las decisiones pendientes al finalizar el segundo día desde su registro.

Entre los días laborables 3 y 7 del ciclo se aplicó el procedimiento a cinco nuevas desviaciones, conservando la cantidad de casos y su distribución por actividad respecto a la línea base.

### Implementación del plan de acción

| **Acción** | **Actividad realizada durante la simulación** | **Día laborable del ciclo** |
|---|---|---|
| A1. Definir el procedimiento para el tratamiento de desviaciones. | Se establecieron las actividades de registro, análisis, aprobación, ejecución y verificación de las acciones correctivas, junto con las responsabilidades correspondientes. | 1 |
| A2. Estandarizar el registro de desviaciones. | Se elaboró una plantilla común para documentar las desviaciones en GitHub Issues. | 2 |
| A3. Establecer plazos y mecanismos de seguimiento. | Se estableció el plazo de aprobación de 3 días laborables y la revisión de las decisiones pendientes al finalizar el segundo día. | 2 |
| A4. Implementar una prueba piloto. | Se socializó el procedimiento y se aplicó al tratamiento de cinco nuevas desviaciones relacionadas con las actividades ACT-12, ACT-13 y ACT-15. | 3 a 7 |

### Registro de las desviaciones

Durante la prueba piloto se simularon cinco registros mediante la plantilla establecida para GitHub Issues. En cada registro se incorporó la información necesaria para analizar la desviación, formular una acción correctiva y realizar el seguimiento de su aprobación.

#### Desviación D-06

| **Campo** | **Información registrada** |
|---|---|
| Identificación | D-06. |
| Origen | ACT-12 (#79) — Implementar la integración con SGC e IDEAM. |
| Descripción | Se identificaron registros provenientes de las fuentes oficiales con campos incompletos, lo que dificulta el procesamiento de la información. |
| Fecha de registro | Día laborable 3 del ciclo. |
| Evidencia | Resultado de una prueba de integración en la que se identificaron registros con información faltante. |
| Análisis de impacto | Posibles errores en el procesamiento y presentación de la información utilizada para generar alertas. |
| Acción correctiva propuesta | Incorporar validaciones de los campos requeridos antes de procesar la información recibida. |
| Responsable de aprobación | Responsable autorizado del proceso A02. |
| Fecha límite de aprobación | Día laborable 6 del ciclo. |
| Fecha de aprobación | Día laborable 5 del ciclo. |
| Estado | Acción correctiva aprobada, pendiente de ejecución y verificación. |

#### Desviación D-07

| **Campo** | **Información registrada** |
|---|---|
| Identificación | D-07. |
| Origen | ACT-12 (#79) — Implementar la integración con SGC e IDEAM. |
| Descripción | El sistema no gestiona adecuadamente las interrupciones temporales en la comunicación con las fuentes oficiales. |
| Fecha de registro | Día laborable 3 del ciclo. |
| Evidencia | Resultado de una prueba de integración en la que se simuló la interrupción temporal de la comunicación con una fuente oficial. |
| Análisis de impacto | Posibles retrasos en la actualización de la información requerida para generar alertas. |
| Acción correctiva propuesta | Incorporar mecanismos de reintento y notificación de errores de comunicación con las fuentes oficiales. |
| Responsable de aprobación | Responsable autorizado del proceso A02. |
| Fecha límite de aprobación | Día laborable 6 del ciclo. |
| Fecha de aprobación | Día laborable 6 del ciclo. |
| Estado | Acción correctiva aprobada, pendiente de ejecución y verificación. |

#### Desviación D-08

| **Campo** | **Información registrada** |
|---|---|
| Identificación | D-08. |
| Origen | ACT-13 (#80) — Implementar la identificación de áreas de afectación. |
| Descripción | Se identificaron inconsistencias en la delimitación de las áreas de afectación para determinadas ubicaciones geográficas. |
| Fecha de registro | Día laborable 4 del ciclo. |
| Evidencia | Comparación entre las áreas de afectación esperadas y las obtenidas durante una prueba funcional. |
| Análisis de impacto | Posible identificación incorrecta de las zonas afectadas por un evento. |
| Acción correctiva propuesta | Revisar y ajustar los criterios utilizados para delimitar las áreas de afectación. |
| Responsable de aprobación | Responsable autorizado del proceso A02. |
| Fecha límite de aprobación | Día laborable 7 del ciclo. |
| Fecha de aprobación | Día laborable 6 del ciclo. |
| Estado | Acción correctiva aprobada, pendiente de ejecución y verificación. |

#### Desviación D-09

| **Campo** | **Información registrada** |
|---|---|
| Identificación | D-09. |
| Origen | ACT-13 (#80) — Implementar la identificación de áreas de afectación. |
| Descripción | Se identificaron diferencias en los resultados obtenidos al evaluar ubicaciones próximas a los límites de un área de afectación. |
| Fecha de registro | Día laborable 3 del ciclo. |
| Evidencia | Resultados preliminares de pruebas funcionales que no permitieron determinar completamente las condiciones en las que se presentaba el problema. |
| Análisis de impacto | Posible inclusión o exclusión incorrecta de ubicaciones dentro de las áreas de afectación. |
| Acción correctiva propuesta | Revisar los criterios de inclusión de ubicaciones y complementar las pruebas correspondientes a los límites de las áreas de afectación. |
| Responsable de aprobación | Responsable autorizado del proceso A02. |
| Fecha límite de aprobación | Día laborable 6 del ciclo. |
| Fecha de aprobación | Día laborable 7 del ciclo. |
| Estado | Acción correctiva aprobada fuera del plazo interno, pendiente de ejecución y verificación. |

#### Desviación D-10

| **Campo** | **Información registrada** |
|---|---|
| Identificación | D-10. |
| Origen | ACT-15 (#82) — Implementar la consulta y gestión de alertas. |
| Descripción | La información presentada durante la consulta de determinadas alertas no coincide con la información almacenada por el sistema. |
| Fecha de registro | Día laborable 5 del ciclo. |
| Evidencia | Resultado de una prueba funcional en la que se comparó la información presentada al usuario con los datos almacenados. |
| Análisis de impacto | Posible presentación de información incorrecta durante la consulta de alertas. |
| Acción correctiva propuesta | Revisar el procesamiento y la presentación de los datos durante la consulta de alertas. |
| Responsable de aprobación | Responsable autorizado del proceso A02. |
| Fecha límite de aprobación | Día laborable 8 del ciclo. |
| Fecha de aprobación | Día laborable 7 del ciclo. |
| Estado | Acción correctiva aprobada, pendiente de ejecución y verificación. |

### Seguimiento de las decisiones pendientes

Como parte del procedimiento implementado, se revisó el estado de las desviaciones al finalizar el segundo día laborable desde su registro. Cuando una acción correctiva permanecía pendiente de aprobación, se notificó al responsable autorizado para priorizar su atención.

| **Desviación** | **Día de seguimiento** | **Resultado del seguimiento** |
|---|---|---|
| D-06 | Día 5 | La información registrada fue suficiente para completar el análisis y aprobar la acción correctiva. |
| D-07 | Día 5 | La acción permanecía pendiente de aprobación. Se notificó al responsable autorizado y se obtuvo su aprobación al día siguiente. |
| D-08 | Día 6 | Se completó el análisis de impacto y se aprobó la acción correctiva. |
| D-09 | Día 5 | Se notificó al responsable autorizado y se solicitó información técnica adicional para completar el análisis de impacto. |
| D-10 | Día 7 | Se revisó la información registrada y se aprobó la acción correctiva. |

En el caso de la desviación D-09, las evidencias incorporadas inicialmente no fueron suficientes para completar el análisis de impacto. Durante el día laborable 6 se complementó la información mediante pruebas adicionales sobre los límites de las áreas de afectación. La revisión de estos resultados permitió aprobar la acción correctiva durante el día laborable 7, superando en un día el plazo interno establecido.

### Consolidación de los resultados de la prueba piloto

Al finalizar la prueba piloto se consolidaron los registros de las cinco desviaciones atendidas. Para cada caso se calculó el tiempo transcurrido entre el registro de la desviación y la aprobación de su acción correctiva, mediante la diferencia entre el día laborable de aprobación y el día laborable de registro.

| **Desviación** | **Actividad relacionada** | **Día de registro** | **Día límite** | **Día de aprobación** | **Tiempo de respuesta (días laborables)** |
|---|---|---:|---:|---:|---:|
| D-06 | ACT-12 (#79) | 3 | 6 | 5 | 2 |
| D-07 | ACT-12 (#79) | 3 | 6 | 6 | 3 |
| D-08 | ACT-13 (#80) | 4 | 7 | 6 | 2 |
| D-09 | ACT-13 (#80) | 3 | 6 | 7 | 4 |
| D-10 | ACT-15 (#82) | 5 | 8 | 7 | 2 |
| **Total** | | | | | **13** |

Durante la simulación, cuatro de las cinco acciones correctivas fueron aprobadas dentro del plazo interno de 3 días laborables. Únicamente la desviación D-09 requirió un tiempo adicional debido a la necesidad de complementar las evidencias técnicas.

Al cierre de la prueba piloto, las cinco acciones correctivas se encontraban aprobadas, quedando pendientes su ejecución y posterior verificación de efectividad, de acuerdo con el procedimiento establecido en 07d-Proceso-Evaluacion-control-proyecto.

Los tiempos correspondientes a la ejecución y verificación no se incluyen en la medición del KPI-3, puesto que este indicador considera únicamente el tiempo transcurrido entre el registro de la desviación y la aprobación de la acción correctiva.

Los registros consolidados constituyen la información de entrada para la evaluación del desempeño del proceso en la siguiente etapa del ciclo PDCA.

---

## 3. Verificar

Una vez finalizada la prueba piloto, se evalúa el desempeño del procedimiento implementado mediante el cálculo del KPI-3 — Tiempo de respuesta ante desviaciones.

Para garantizar la comparabilidad de los resultados, se conserva la definición operativa del indicador, la unidad de medida y los criterios de evaluación establecidos en [[E2-03c-KPI-Evaluacion-Control]]. Asimismo, se mantiene la cantidad de desviaciones consideradas en la línea base.

### Resultados obtenidos

| **Desviación** | **Actividad relacionada** | **Tiempo de respuesta (días laborables)** |
|---|---|---:|
| D-06 | ACT-12 (#79) | 2 |
| D-07 | ACT-12 (#79) | 3 |
| D-08 | ACT-13 (#80) | 2 |
| D-09 | ACT-13 (#80) | 4 |
| D-10 | ACT-15 (#82) | 2 |
| **Total** | | **13** |

El tiempo promedio de respuesta obtenido durante la prueba piloto se calcula mediante:

$$
KPI_{nuevo}=\frac{\sum_{i=1}^{n}t_i}{n}
$$

Sustituyendo los valores registrados:

$$
KPI_{nuevo}=\frac{2+3+2+4+2}{5}=\frac{13}{5}=2.6
$$

Por lo tanto, el tiempo promedio de respuesta ante desviaciones durante la prueba piloto es de **2,6 días laborables**.

### Comparación con la línea base y la meta

| **Línea base** | **Umbral de alerta** | **Meta** | **Resultado del piloto** |
|:---:|:---:|:---:|:---:|
| 7 días laborables | Más de 5 días laborables | 3 días laborables o menos | 2,6 días laborables |

La reducción absoluta del tiempo promedio de respuesta se determina mediante la diferencia entre la línea base y el resultado obtenido después de implementar el procedimiento.

$$
\Delta KPI=KPI_{inicial}-KPI_{nuevo}
$$

$$
\Delta KPI=7-2.6=4.4
$$

Se obtiene una reducción de **4,4 días laborables** respecto a la línea base.

La reducción porcentual se calcula mediante:

$$
\text{Mejora}=\frac{KPI_{inicial}-KPI_{nuevo}}{KPI_{inicial}}\times100
$$

$$
\text{Mejora}=\frac{7-2.6}{7}\times100=62.86\%
$$

La implementación del procedimiento permite reducir en un **62,86 %** el tiempo promedio de respuesta respecto a la línea base. El resultado obtenido se encuentra 0,4 días laborables por debajo de la meta y 2,4 días laborables por debajo del umbral de alerta.

### Análisis complementario de los resultados

Además del tiempo promedio de respuesta, se analizan la mediana, la desviación estándar muestral, el tiempo máximo de aprobación y la cantidad de casos que cumplen los límites establecidos. Estos parámetros permiten evaluar la distribución de los tiempos de respuesta y complementar la interpretación del indicador.

| **Parámetro** | **Línea base** | **Resultado del piloto** |
|---|:---:|:---:|
| Número de desviaciones | 5 | 5 |
| Tiempo promedio de respuesta | 7 días | 2,6 días |
| Mediana | 7 días | 2 días |
| Desviación estándar muestral | 1 día | 0,89 días |
| Tiempo máximo de respuesta | 8 días | 4 días |
| Casos con tiempo de respuesta de 3 días o menos | 0 de 5 | 4 de 5 |
| Casos con tiempo de respuesta superior a 5 días | 5 de 5 | 0 de 5 |

La reducción de la mediana y del tiempo máximo de respuesta indica que la mejora no se concentra únicamente en la disminución del promedio, sino que también se refleja en los tiempos individuales de aprobación.

Antes de implementar el procedimiento, ninguna de las cinco desviaciones recibía aprobación dentro de los 3 días laborables. Después de su implementación, cuatro de las cinco desviaciones cumplen este plazo y ninguna presenta un tiempo de respuesta superior a 5 días laborables.

Aunque una desviación supera el plazo interno de aprobación, el tiempo promedio obtenido durante el piloto cumple la meta establecida para el KPI-3.

### Verificación del cumplimiento del plan de acción

| **Aspecto verificado** | **Resultado obtenido** | **Cumplimiento** |
|---|---|:---:|
| Definición de la autoridad de aprobación. | Se establece el responsable autorizado antes de iniciar la prueba piloto. | Sí |
| Utilización de la plantilla común de registro. | La plantilla se utiliza en las cinco desviaciones. | Sí |
| Identificación del responsable y la fecha límite de aprobación. | Se incorpora esta información en los cinco registros. | Sí |
| Revisión de las decisiones pendientes al finalizar el segundo día laborable. | Se aplica el mecanismo de seguimiento establecido. | Sí |
| Registro de la aprobación de las acciones correctivas. | Se documenta la fecha de aprobación de las cinco acciones correctivas. | Sí |
| Disponibilidad de evidencias suficientes desde el registro inicial. | Cuatro registros contienen información suficiente y uno requiere información adicional. | Parcial |
| Cumplimiento de la meta del KPI-3 durante el piloto. | Se obtiene un tiempo promedio de respuesta de 2,6 días laborables. | Sí |

### ¿Se confirma la hipótesis?

Los resultados obtenidos respaldan la hipótesis de mejora formulada durante la planificación del ciclo PDCA. La implementación de un procedimiento común, con responsabilidades definidas, registros estandarizados y mecanismos de seguimiento, coincide con una reducción del tiempo promedio de respuesta de 7 a 2,6 días laborables.

La organización de la información y la asignación de responsables facilitan el análisis de las desviaciones y reducen las consultas necesarias para aprobar las acciones correctivas. Asimismo, la revisión de las decisiones pendientes permite identificar los casos que requieren atención prioritaria antes de superar el plazo establecido.

No obstante, la demora presentada en una de las desviaciones evidencia que la disponibilidad de información técnica suficiente continúa siendo un factor determinante en el tiempo de aprobación.

Los resultados son favorables para la hipótesis planteada, aunque el número limitado de casos requiere continuar con el seguimiento del indicador para determinar si la mejora se mantiene durante los siguientes incrementos.

### Control de los efectos de la mejora

La reducción del tiempo de aprobación no debe afectar la calidad ni la efectividad de las acciones correctivas seleccionadas. Una acción aprobada dentro del plazo establecido debe contar con un análisis suficiente que permita atender adecuadamente la desviación identificada.

Por esta razón, se mantendrá el seguimiento del KPI-2 — Eficacia de las acciones correctivas sobre requisitos de calidad, cuya meta es del 100 % y cuyo umbral de alerta corresponde a valores inferiores al 80 %, según lo establecido en [[E2-03c-KPI-Evaluacion-Control]].

Este indicador permitirá evaluar si las acciones correctivas asociadas a requisitos de calidad, además de ser aprobadas oportunamente, resuelven las desviaciones que las originaron.

La evaluación del presente ciclo se concentra en el KPI-3. La eficacia de las acciones correctivas se verificará posteriormente, una vez se disponga de los resultados de su ejecución y reevaluación.

El análisis de los resultados y la evaluación de las acciones implementadas se encuentran alineados con la tarea 6.3.2.3 b.9 de ISO/IEC/IEEE 12207:2017 y con la práctica CAR SP 2.2 de CMMI-DEV v1.3.

El resultado de 2,6 días laborables corresponde exclusivamente a la prueba piloto. La medición general del KPI-3 se realizará al cierre del incremento, considerando todas las desviaciones que correspondan de acuerdo con su definición operativa.


---

## 4. Actuar

A partir de los resultados obtenidos durante la prueba piloto, se establece la incorporación del procedimiento de aprobación y seguimiento de acciones correctivas a la forma habitual de trabajo del proceso A02 — Evaluación y control del proyecto.

La estandarización tiene como propósito mantener la mejora alcanzada, garantizar que los integrantes del equipo apliquen criterios comunes para el tratamiento de las desviaciones y prevenir la recurrencia de los problemas identificados.

### Estandarización de las acciones de mejora

| **Artefacto** | **Modificación requerida** |
|---|---|
| [[07d-Proceso-Evaluacion-control-proyecto]] — Narrativa de implementación consolidada. | Incorporar el procedimiento para registrar, analizar, aprobar, ejecutar y verificar las acciones correctivas, incluyendo el mecanismo de seguimiento de las decisiones pendientes. |
| [[08a-PMP]] — Sección 4.6.3. Autoridades y responsabilidades. | Formalizar la autoridad encargada de aprobar las acciones correctivas y establecer las responsabilidades asociadas al seguimiento de las desviaciones. |
| [[08a-PMP]] — Sección 6. Evaluación y control. | Incorporar el plazo interno de aprobación de 3 días laborables, la revisión de las decisiones pendientes al finalizar el segundo día y el seguimiento del KPI-3. |
| [[08a-PMP]] — Sección 4.2. Mejora de los procesos. | Documentar el ciclo PDCA, los resultados obtenidos, las lecciones aprendidas y las medidas establecidas para mantener la mejora. |
| Plantilla de registro de desviaciones en GitHub Issues. | Incorporar como formato común los campos de identificación, origen, descripción, evidencias, análisis de impacto, acción propuesta, responsable de aprobación, fecha límite, fecha de aprobación y estado. |
| Prácticas de seguimiento del equipo. | Incorporar la revisión de las desviaciones pendientes de aprobación como complemento de las revisiones semanales del proceso A02. |

Las modificaciones correspondientes al Plan de Gestión del Proyecto se incorporarán durante el Paso 6 de la Entrega 2, manteniendo la trazabilidad con los procesos y compromisos establecidos en la documentación del proyecto.

### Seguimiento de la mejora

El KPI-3 continuará midiéndose al cierre de cada incremento, de acuerdo con la periodicidad y la metodología de cálculo establecidas en [[E2-03c-KPI-Evaluacion-Control]].

El seguimiento permitirá determinar si el procedimiento mantiene el tiempo promedio de respuesta dentro de la meta de 3 días laborables o menos. En caso de presentarse nuevos incumplimientos, se analizarán sus causas y se establecerán las acciones de mejora correspondientes.

Asimismo, se mantendrá el seguimiento del KPI-2 para verificar que la reducción del tiempo de aprobación no afecte la eficacia de las acciones correctivas relacionadas con los requisitos de calidad.

La incorporación del procedimiento a la documentación del proyecto se encuentra alineada con las prácticas GP 2.2 y CAR SP 2.3 de CMMI-DEV v1.3, relacionadas con el mantenimiento de la planificación del proceso y el registro de los resultados del análisis y resolución de causas.

### Lección aprendida

La identificación y el registro de una desviación no garantizan que esta sea atendida oportunamente. Para lograr un tratamiento adecuado es necesario establecer responsabilidades claras, disponer de información suficiente para la toma de decisiones y contar con mecanismos de seguimiento que permitan atender las acciones correctivas dentro de los plazos establecidos.

La aplicación del ciclo PDCA permitió identificar oportunidades de mejora en la organización del proceso A02 y establecer un procedimiento orientado a reducir los tiempos de respuesta ante desviaciones.

Aunque los resultados de la prueba piloto son favorables, la necesidad de complementar las evidencias técnicas en uno de los casos demuestra la importancia de verificar la calidad de la información desde el registro inicial. Este aspecto deberá considerarse en el seguimiento del procedimiento y podrá constituir una oportunidad de mejora en futuros ciclos PDCA.


---

## Referencias

### Material académico

- Espinosa Bedoya, A. (s. f.). *Mejora del proceso de software*. Material de clase, asignatura Calidad de Software. Universidad Nacional de Colombia, Facultad de Minas.

- Espinosa Bedoya, A. (s. f.). *Método GQM — Goal Question Metric*. Material de clase, asignatura Calidad de Software. Universidad Nacional de Colombia, Facultad de Minas.

- Espinosa Bedoya, A. (s. f.). *CMMI*. Material de clase, asignatura Calidad de Software. Universidad Nacional de Colombia, Facultad de Minas.

### Referencias normativas

- ISO/IEC/IEEE. (2017). *Systems and software engineering — Software life cycle processes*. ISO/IEC/IEEE 12207:2017. Cláusula 6.3.2, Evaluación y control del proyecto.

- CMMI Product Team. (2010). *CMMI for Development, Version 1.3* (Technical Report CMU/SEI-2010-TR-033). Software Engineering Institute, Carnegie Mellon University.

### Documentación del proyecto EmergAlert

- [[07a-Aplicacion-Normativa]]
- [[07d-Proceso-Evaluacion-control-proyecto]]
- [[06a-Intro-Estimacion]]
- [[08a-PMP]]
- [[E2-03c-KPI-Evaluacion-Control]]

### Actividades del cronograma relacionadas

- [ACT-12 — Integración con SGC e IDEAM (#79)](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-13/issues/79).
- [ACT-13 — Identificación de áreas de afectación (#80)](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-13/issues/80).
- [ACT-15 — Consulta y gestión de alertas (#82)](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-13/issues/82).
