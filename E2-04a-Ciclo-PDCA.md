# Entrega 2 — Paso 4a: Ciclo PDCA

El ciclo PDCA (Planificar, Hacer, Verificar y Actuar) constituye una metodología de mejora continua orientada a identificar problemas en los procesos, analizar sus causas, implementar acciones de mejora y evaluar los resultados obtenidos.

En EmergAlert, su aplicación se centra en el proceso A02 — Evaluación y control del proyecto, con el objetivo de reducir el tiempo de respuesta ante desviaciones y mejorar la gestión de las acciones correctivas.

Para el desarrollo del presente ejercicio académico se simula una situación de incumplimiento del KPI-3 durante el segundo incremento de EmergAlert, tomando como referencia las actividades del cronograma, los requisitos, los indicadores, las metas y los criterios de evaluación previamente establecidos para el proyecto.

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

  Las demoras en la aprobación de las acciones correctivas dificultaron la atención oportuna de las desviaciones y pusieron en riesgo el cumplimiento del cronograma, debido a que las actividades afectadas pertenecen a la ruta crítica del proyecto.

  Ante esta situación, se inició un ciclo PDCA con el propósito de identificar las causas de las demoras, implementar acciones de mejora y evaluar su efectividad en la reducción de los tiempos de respuesta.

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

Este resultado constituye la línea base del ciclo PDCA, puesto que representa el desempeño inicial del proceso A02 antes de implementar las acciones de mejora y servirá como referencia para evaluar los resultados obtenidos.

- **Por qué es una señal real de desviación y no una variación normal:**

  El tiempo promedio de respuesta de 7 días laborables supera en 2 días el umbral de alerta y en 4 días la meta establecida para el KPI-3. Asimismo, las cinco desviaciones analizadas presentan tiempos de respuesta superiores a 5 días laborables, con una mediana de 7 días y una desviación estándar muestral de 1 día.

  El incumplimiento se presenta en las cinco desviaciones analizadas y en las tres actividades involucradas, por lo que las demoras no corresponden a un caso aislado.

  Dado que el seguimiento del proyecto se realiza semanalmente, los tiempos de respuesta superiores a 5 días laborables retrasan la toma de decisiones y el tratamiento oportuno de las desviaciones. Esta situación adquiere mayor relevancia al involucrar actividades pertenecientes a la ruta crítica, cuya demora puede afectar el cumplimiento del cronograma y los objetivos de calidad del incremento.

  El incumplimiento del umbral de alerta y la recurrencia de las demoras justifican el inicio del ciclo PDCA, orientado a identificar las causas del problema y mejorar el desempeño del proceso A02 en la aprobación de acciones correctivas.

---

## 1. Planificar

### 1.1 Diagrama de Ishikawa

El diagrama de Ishikawa permite identificar y organizar las posibles causas de un problema, facilitando el análisis de los factores que afectan el desempeño de un proceso.

En el proceso A02 — Evaluación y control del proyecto, el problema identificado corresponde al tiempo promedio de respuesta ante desviaciones, cuyo valor de 7 días laborables supera el umbral de alerta de 5 días establecido para el KPI-3.

Para analizar las causas de este incumplimiento, se revisaron los registros de las cinco desviaciones, la información utilizada para su análisis, las responsabilidades de aprobación y los mecanismos de seguimiento establecidos en el proceso.

A partir de esta revisión, se organizaron las posibles causas en cuatro categorías: personas, proceso, herramientas e información.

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

El análisis permite establecer que las demoras en la aprobación de las acciones correctivas están relacionadas principalmente con la falta de una definición detallada del procedimiento para el tratamiento de las desviaciones.

### 1.3 Hipótesis de causa raíz

**Causa raíz identificada:** Definición insuficiente del procedimiento de aprobación de acciones correctivas del proceso A02 — Evaluación y control del proyecto, particularmente en lo relacionado con la asignación de responsabilidades, la información requerida para la toma de decisiones, los plazos de aprobación y los mecanismos de escalamiento.

Esta causa permite explicar los problemas identificados en las cuatro categorías del diagrama de Ishikawa. La ausencia de un procedimiento común dificulta la coordinación entre los integrantes del equipo, genera diferencias en los registros de las desviaciones y retrasa la disponibilidad de la información necesaria para aprobar las acciones correctivas.

La causa identificada se encuentra dentro del alcance de gestión del equipo de EmergAlert, por lo que puede abordarse mediante la organización de los procedimientos de trabajo y el aprovechamiento de las herramientas existentes, sin requerir modificaciones en los servicios externos del SGC o del IDEAM.

Para abordar el problema se establecen tres niveles de intervención:

| **Tipo de intervención** | **Aplicación en EmergAlert** |
|---|---|
| Corrección | Revisar el estado de las cinco acciones correctivas aprobadas durante la situación inicial y priorizar su ejecución y verificación cuando corresponda. |
| Acción correctiva sobre el proceso | Establecer un procedimiento común para atender las causas de las demoras en la aprobación de las acciones correctivas y prevenir su recurrencia. |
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
| **A2. Estandarizar el registro de desviaciones.** Elaborar una plantilla en GitHub Issues que incluya la identificación de la desviación, la actividad o requisito afectado, la descripción del problema, las evidencias, el análisis de impacto, la acción propuesta, el responsable de aprobación, las fechas de registro, límite y aprobación, y el estado de la desviación. | Analista de calidad y mejora continua. | Día laborable 2 del ciclo. |
| **A3. Establecer plazos y mecanismos de seguimiento.** Definir un plazo interno de aprobación de 3 días laborables y revisar las decisiones pendientes al finalizar el segundo día desde su registro. Cuando una desviación permanezca sin aprobación, se notificará al responsable autorizado para priorizar su atención. | Responsable del proceso A02, designado mediante la acción A1. | Día laborable 2 del ciclo. |
| **A4. Implementar una prueba piloto.** Socializar el procedimiento con los integrantes del equipo y aplicarlo al tratamiento de cinco nuevas desviaciones relacionadas con las actividades ACT-12 (#79), ACT-13 (#80) y ACT-15 (#82). | Responsable del proceso A02 y responsables técnicos de las actividades involucradas. | Días laborables 3 a 7 del ciclo. |
| **A5. Evaluar los resultados.** Verificar el cumplimiento del procedimiento, consolidar los registros de las desviaciones atendidas y calcular el tiempo promedio de respuesta obtenido durante la prueba piloto. | Analista de calidad y mejora continua. | Al cierre de la prueba piloto. |

Durante la prueba piloto, el equipo designará al responsable del proceso A02 como autoridad encargada de aprobar las acciones correctivas. Los responsables técnicos de las actividades afectadas estarán encargados de registrar las desviaciones, realizar el análisis técnico, formular las acciones correctivas y ejecutarlas una vez aprobadas.

El analista de calidad y mejora continua verificará la aplicación del procedimiento y evaluará los resultados obtenidos.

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

El plan de acción se implementó mediante una prueba piloto durante el segundo incremento de EmergAlert, específicamente en el seguimiento de las actividades ACT-12 (#79), ACT-13 (#80) y ACT-15 (#82).

Durante los dos primeros días laborables del ciclo, el equipo definió el procedimiento para el tratamiento de las desviaciones, estableció las responsabilidades correspondientes y elaboró una plantilla común para su registro en GitHub Issues.

Asimismo, se estableció un plazo interno de aprobación de 3 días laborables y un mecanismo de seguimiento de las decisiones pendientes al finalizar el segundo día desde su registro.

Entre los días laborables 3 y 7 del ciclo se aplicó el procedimiento a cinco nuevas desviaciones relacionadas con las actividades objeto de seguimiento.

### Implementación del plan de acción

| **Acción** | **Actividad realizada** | **Responsable** | **Día laborable del ciclo** |
|---|---|---|:---:|
| A1. Definir el procedimiento para el tratamiento de desviaciones. | Se establecieron las actividades de registro, análisis, aprobación, ejecución y verificación de las acciones correctivas. Se designó al responsable del proceso A02 como autoridad de aprobación. | Equipo del proyecto, con apoyo del analista de calidad y mejora continua. | 1 |
| A2. Estandarizar el registro de desviaciones. | Se elaboró una plantilla común para documentar las desviaciones en GitHub Issues, incorporando los campos necesarios para su análisis y seguimiento. | Analista de calidad y mejora continua. | 2 |
| A3. Establecer plazos y mecanismos de seguimiento. | Se estableció el plazo de aprobación de 3 días laborables y la revisión de las decisiones pendientes al finalizar el segundo día desde su registro. | Responsable del proceso A02. | 2 |
| A4. Implementar una prueba piloto. | Se socializó el procedimiento con los integrantes del equipo y se aplicó al tratamiento de cinco nuevas desviaciones relacionadas con las actividades ACT-12, ACT-13 y ACT-15. | Responsable del proceso A02 y responsables técnicos de las actividades involucradas. | 3 a 7 |

Como parte de la preparación de la prueba piloto, se revisó el estado de las cinco acciones correctivas correspondientes a las desviaciones iniciales D-01 a D-05. Dado que estas ya contaban con aprobación, se mantuvo el seguimiento de su ejecución y verificación, sin modificar los tiempos de respuesta registrados en la línea base.

### Procedimiento implementado

A partir de las acciones A1, A2 y A3, se estableció el siguiente procedimiento para el tratamiento de las desviaciones:

1. El responsable técnico registra la desviación en GitHub Issues y la relaciona con la actividad, requisito o riesgo correspondiente.

2. Se incorporan las evidencias, se realiza el análisis de impacto y se formula la acción correctiva.

3. Se asigna al responsable del proceso A02 como autoridad de aprobación y se establece la fecha límite correspondiente a 3 días laborables desde el registro.

4. Al finalizar el segundo día laborable, se revisa el estado de la desviación. Si la acción correctiva permanece pendiente de aprobación, se notifica al responsable autorizado para priorizar su atención.

5. El responsable del proceso A02 revisa la información disponible y aprueba la acción correctiva cuando cuenta con los elementos necesarios para tomar la decisión.

6. Se registra la fecha de aprobación en GitHub Issues y se asigna la ejecución de la acción correctiva al responsable técnico correspondiente.

7. Una vez ejecutada la acción correctiva, se verifica su efectividad antes de cerrar la desviación.

### Registro de las desviaciones

Durante la prueba piloto se identificaron cinco nuevas desviaciones. Cada una fue registrada mediante la plantilla establecida en GitHub Issues, incorporando la información necesaria para analizar el problema, formular una acción correctiva y realizar el seguimiento de su aprobación.

Para el seguimiento de los registros se emplearon días laborables relativos al inicio del ciclo PDCA.

#### Desviación D-06

| **Campo** | **Información registrada** |
|---|---|
| Identificación | D-06. |
| Origen | ACT-12 (#79) — Implementar la integración con SGC e IDEAM. |
| Descripción | El sistema intenta procesar registros provenientes de las fuentes oficiales que presentan campos requeridos sin información. Se esperaba que estos registros fueran identificados antes de su procesamiento. |
| Fecha de registro | Día laborable 3 del ciclo. |
| Evidencia | Durante una prueba de integración se evaluaron 10 registros provenientes de las fuentes oficiales. Dos registros presentaban campos requeridos sin información y el sistema intentó procesarlos sin realizar una validación previa. |
| Análisis de impacto | El procesamiento de registros incompletos puede generar inconsistencias en la información utilizada para identificar eventos y generar alertas, afectando la calidad de los datos. |
| Acción correctiva propuesta | Incorporar validaciones de los campos requeridos antes de procesar la información recibida y registrar los casos que presenten datos incompletos. |
| Responsable de aprobación | Responsable del proceso A02. |
| Fecha límite de aprobación | Día laborable 6 del ciclo. |
| Fecha de aprobación | Día laborable 5 del ciclo. |
| Estado al cierre de la prueba piloto | Acción correctiva aprobada, pendiente de ejecución y verificación. |

#### Desviación D-07

| **Campo** | **Información registrada** |
|---|---|
| Identificación | D-07. |
| Origen | ACT-12 (#79) — Implementar la integración con SGC e IDEAM. |
| Descripción | El sistema no realiza nuevos intentos de consulta ni registra adecuadamente los errores cuando se presentan interrupciones temporales en la comunicación con las fuentes oficiales. |
| Fecha de registro | Día laborable 3 del ciclo. |
| Evidencia | Durante una prueba de integración se interrumpió temporalmente la comunicación con una fuente oficial. Al restablecerse la conexión, se comprobó que el sistema no había realizado nuevos intentos de consulta ni registrado una notificación del error. |
| Análisis de impacto | Posibles retrasos en la actualización de la información requerida para generar alertas y dificultades para identificar fallas de comunicación con las fuentes oficiales. |
| Acción correctiva propuesta | Incorporar mecanismos de reintento y registro de errores de comunicación, de manera que las interrupciones temporales puedan ser identificadas y gestionadas oportunamente. |
| Responsable de aprobación | Responsable del proceso A02. |
| Fecha límite de aprobación | Día laborable 6 del ciclo. |
| Fecha de aprobación | Día laborable 6 del ciclo. |
| Estado al cierre de la prueba piloto | Acción correctiva aprobada, pendiente de ejecución y verificación. |

#### Desviación D-08

| **Campo** | **Información registrada** |
|---|---|
| Identificación | D-08. |
| Origen | ACT-13 (#80) — Implementar la identificación de áreas de afectación. |
| Descripción | La delimitación obtenida por el sistema para determinadas áreas de afectación no coincide con las áreas definidas como referencia en las pruebas funcionales. |
| Fecha de registro | Día laborable 4 del ciclo. |
| Evidencia | Se evaluaron cinco áreas de afectación mediante pruebas funcionales. En una de ellas, la delimitación obtenida no coincidió con el área establecida como referencia para la prueba. |
| Análisis de impacto | La delimitación incorrecta de las áreas de afectación puede generar errores en la identificación de las zonas afectadas por un evento y en la determinación de las ubicaciones asociadas. |
| Acción correctiva propuesta | Revisar y ajustar los criterios utilizados para delimitar las áreas de afectación y repetir las pruebas funcionales correspondientes. |
| Responsable de aprobación | Responsable del proceso A02. |
| Fecha límite de aprobación | Día laborable 7 del ciclo. |
| Fecha de aprobación | Día laborable 6 del ciclo. |
| Estado al cierre de la prueba piloto | Acción correctiva aprobada, pendiente de ejecución y verificación. |

#### Desviación D-09

| **Campo** | **Información registrada** |
|---|---|
| Identificación | D-09. |
| Origen | ACT-13 (#80) — Implementar la identificación de áreas de afectación. |
| Descripción | Se presentaron inconsistencias en la clasificación de ubicaciones próximas a los límites de un área de afectación. Algunas ubicaciones fueron clasificadas de manera diferente a la esperada. |
| Fecha de registro | Día laborable 3 del ciclo. |
| Evidencia inicial | Los resultados preliminares de las pruebas mostraron inconsistencias en la clasificación de ubicaciones próximas al límite de un área de afectación. Sin embargo, el registro inicial no incluía las coordenadas de las ubicaciones evaluadas ni las condiciones completas de la prueba. |
| Evidencia complementaria | Durante el día laborable 6 se incorporaron las coordenadas de las ubicaciones evaluadas, las condiciones de la prueba y la comparación entre los resultados esperados y los obtenidos. |
| Análisis de impacto | La clasificación incorrecta de ubicaciones puede generar errores en la identificación de usuarios asociados a las áreas de afectación, ocasionando que determinadas ubicaciones sean incluidas o excluidas incorrectamente. |
| Acción correctiva propuesta | Revisar los criterios de inclusión de ubicaciones y ampliar las pruebas funcionales correspondientes a puntos interiores, exteriores y próximos a los límites de las áreas de afectación. |
| Responsable de aprobación | Responsable del proceso A02. |
| Fecha límite de aprobación | Día laborable 6 del ciclo. |
| Fecha de aprobación | Día laborable 7 del ciclo. |
| Estado al cierre de la prueba piloto | Acción correctiva aprobada fuera del plazo interno, pendiente de ejecución y verificación. |

#### Desviación D-10

| **Campo** | **Información registrada** |
|---|---|
| Identificación | D-10. |
| Origen | ACT-15 (#82) — Implementar la consulta y gestión de alertas. |
| Descripción | El estado presentado durante la consulta de determinadas alertas no coincide con el estado almacenado por el sistema. |
| Fecha de registro | Día laborable 5 del ciclo. |
| Evidencia | Durante una prueba funcional se consultaron cinco alertas y se comparó la información presentada al usuario con los datos almacenados. En dos de ellas, el estado mostrado no coincidió con el estado registrado por el sistema. |
| Análisis de impacto | La presentación de estados incorrectos puede generar confusión durante la consulta y gestión de alertas, afectando la confiabilidad de la información disponible para los usuarios. |
| Acción correctiva propuesta | Revisar el procesamiento y la presentación de los datos durante la consulta de alertas y verificar la correspondencia entre la información almacenada y la presentada al usuario. |
| Responsable de aprobación | Responsable del proceso A02. |
| Fecha límite de aprobación | Día laborable 8 del ciclo. |
| Fecha de aprobación | Día laborable 7 del ciclo. |
| Estado al cierre de la prueba piloto | Acción correctiva aprobada, pendiente de ejecución y verificación. |

### Seguimiento de las decisiones pendientes

Como parte del procedimiento implementado, se revisó el estado de las desviaciones al finalizar el segundo día laborable desde su registro.

Cuando una acción correctiva permanecía pendiente de aprobación, se notificó al responsable del proceso A02 mediante el registro correspondiente en GitHub Issues.

| **Desviación** | **Día de seguimiento** | **Situación identificada** | **Decisión adoptada** |
|---|:---:|---|---|
| D-06 | 5 | La información registrada fue suficiente para completar el análisis de impacto. | Se aprobó la acción correctiva durante el mismo día. |
| D-07 | 5 | La acción correctiva se encontraba pendiente de aprobación. | Se notificó al responsable del proceso A02, quien revisó y aprobó la acción durante el día 6. |
| D-08 | 6 | Se disponía de los resultados de las pruebas y del análisis de impacto correspondiente. | Se aprobó la acción correctiva durante el mismo día. |
| D-09 | 5 | Las evidencias registradas no eran suficientes para completar el análisis técnico. | Se notificó al responsable del proceso A02 y se solicitó información adicional al responsable técnico de ACT-13. |
| D-10 | 7 | Se disponía de la comparación entre los datos almacenados y los presentados al usuario. | Se aprobó la acción correctiva durante el mismo día. |

En el caso de la desviación D-09, la información incorporada inicialmente no permitió establecer con suficiente claridad las condiciones en las que se presentaba el problema.

Durante el día laborable 6, el responsable técnico de la actividad ACT-13 complementó el registro con las coordenadas de las ubicaciones evaluadas, las condiciones de la prueba y la comparación entre los resultados esperados y obtenidos.

Durante el día laborable 7, el responsable del proceso A02 revisó la información complementaria y aprobó la acción correctiva. Como consecuencia, el tiempo de respuesta de esta desviación fue de 4 días laborables, superando en un día el plazo interno establecido.

La situación presentada permitió identificar que, aunque la plantilla establecía un campo para registrar las evidencias, el procedimiento no incluía una revisión de su suficiencia desde el momento en que se documentaba la desviación.

### Consolidación de los registros de la prueba piloto

Al finalizar la prueba piloto se consolidaron los registros de las cinco desviaciones atendidas.

Para cada desviación, el tiempo de respuesta se determinó mediante la diferencia entre el día laborable de aprobación de la acción correctiva y el día laborable de registro.

$$
t_i=D_{aprobación,i}-D_{registro,i}
$$

| **Desviación** | **Actividad relacionada** | **Día de registro** | **Día límite** | **Día de aprobación** | **Tiempo de respuesta (días laborables)** | **Cumplimiento del plazo** |
|---|---|:---:|:---:|:---:|:---:|:---:|
| D-06 | ACT-12 (#79) | 3 | 6 | 5 | 2 | Sí |
| D-07 | ACT-12 (#79) | 3 | 6 | 6 | 3 | Sí |
| D-08 | ACT-13 (#80) | 4 | 7 | 6 | 2 | Sí |
| D-09 | ACT-13 (#80) | 3 | 6 | 7 | 4 | No |
| D-10 | ACT-15 (#82) | 5 | 8 | 7 | 2 | Sí |
| **Total** | | | | | **13** | **4 de 5** |

Cuatro de las cinco acciones correctivas fueron aprobadas dentro del plazo interno de 3 días laborables. Únicamente la desviación D-09 requirió un tiempo adicional debido a la necesidad de complementar las evidencias técnicas.

Al cierre de la prueba piloto, las cinco acciones correctivas se encontraban aprobadas y asignadas para su ejecución. Las desviaciones permanecieron abiertas hasta la posterior verificación de la efectividad de las acciones correctivas, de acuerdo con el procedimiento establecido en [[07d-Proceso-Evaluacion-control-proyecto]].

Los tiempos correspondientes a la ejecución y verificación no se incluyen en la medición del KPI-3, puesto que este indicador considera únicamente el tiempo transcurrido entre el registro de la desviación y la aprobación de su acción correctiva.

Los registros consolidados constituyen la información de entrada para la evaluación del desempeño del proceso en la siguiente etapa del ciclo PDCA.

---

## 3. Verificar

Una vez finalizada la prueba piloto, el analista de calidad y mejora continua realizó la evaluación de los registros obtenidos, dando cumplimiento a la acción A5 del plan de acción. Para ello, se verificó la aplicación del procedimiento y se calculó el KPI-3 — Tiempo de respuesta ante desviaciones.

Para garantizar la comparabilidad de los resultados, se conservó la definición operativa del indicador, la unidad de medida y los criterios de evaluación establecidos en [[E2-03c-KPI-Evaluacion-Control]]. Asimismo, se mantuvo la cantidad de desviaciones consideradas y su distribución por actividad respecto a la línea base.

### Resultados obtenidos

A partir de los registros consolidados durante la etapa Hacer, se obtuvieron los siguientes tiempos de respuesta:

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
KPI_{nuevo}=\frac{2+3+2+4+2}{5}=\frac{13}{5}=2.6\text{ días laborables}
$$

Por lo tanto, el tiempo promedio de respuesta ante desviaciones durante la prueba piloto fue de **2,6 días laborables**.

### Comparación con la línea base y la meta

| **Línea base** | **Umbral de alerta** | **Meta** | **Resultado del piloto** |
|:---:|:---:|:---:|:---:|
| 7 días laborables | Más de 5 días laborables | 3 días laborables o menos | 2,6 días laborables |

La reducción absoluta del tiempo promedio de respuesta se determina mediante la diferencia entre la línea base y el resultado obtenido después de implementar el procedimiento.

$$
\Delta KPI=KPI_{inicial}-KPI_{nuevo}
$$

$$
\Delta KPI=7-2.6=4.4\text{ días laborables}
$$

Se obtiene una reducción de **4,4 días laborables** respecto a la línea base.

La reducción porcentual se calcula mediante:

$$
\text{Mejora}=\frac{KPI_{inicial}-KPI_{nuevo}}{KPI_{inicial}}\times100
$$

$$
\text{Mejora}=\frac{7-2.6}{7}\times100=62.86\%
$$

Después de implementar el procedimiento, el tiempo promedio de respuesta presentó una reducción del **62,86 %** respecto a la línea base. El resultado obtenido se encuentra 0,4 días laborables por debajo de la meta y 2,4 días laborables por debajo del valor de referencia del umbral de alerta.

### Análisis complementario de los resultados

Además del tiempo promedio de respuesta, se analizan la mediana, la desviación estándar muestral, el tiempo máximo de aprobación y la cantidad de casos que cumplen los límites establecidos.

Estos parámetros permiten evaluar la distribución de los tiempos de respuesta y complementar la interpretación del indicador.

| **Parámetro** | **Línea base** | **Resultado del piloto** |
|---|:---:|:---:|
| Número de desviaciones | 5 | 5 |
| Tiempo promedio de respuesta | 7 días | 2,6 días |
| Mediana | 7 días | 2 días |
| Desviación estándar muestral | 1 día | 0,89 días |
| Tiempo máximo de respuesta | 8 días | 4 días |
| Casos con tiempo de respuesta de 3 días o menos | 0 de 5 | 4 de 5 |
| Porcentaje de casos aprobados en 3 días o menos | 0 % | 80 % |
| Casos con tiempo de respuesta superior a 5 días | 5 de 5 | 0 de 5 |

La reducción de la mediana y del tiempo máximo de respuesta indica que la mejora no se concentra únicamente en la disminución del promedio, sino que también se refleja en los tiempos individuales de aprobación.

Antes de implementar el procedimiento, ninguna de las cinco desviaciones recibió aprobación dentro de los 3 días laborables. Después de su implementación, cuatro de las cinco desviaciones cumplieron este plazo y ninguna presentó un tiempo de respuesta superior a 5 días laborables.

Aunque la desviación D-09 superó el plazo interno de aprobación, el tiempo promedio obtenido durante la prueba piloto cumplió la meta establecida para el KPI-3.

### Verificación del cumplimiento del plan de acción

Además de evaluar el comportamiento del indicador, se verificó el cumplimiento de las actividades y condiciones establecidas en el plan de acción.

| **Aspecto verificado** | **Resultado obtenido** | **Cumplimiento** |
|---|---|:---:|
| Definición del procedimiento para el tratamiento de desviaciones. | Se establecieron las actividades y responsabilidades correspondientes durante el primer día laborable del ciclo. | Sí |
| Definición de la autoridad de aprobación. | Se designó al responsable del proceso A02 como autoridad de aprobación antes de iniciar la prueba piloto. | Sí |
| Utilización de la plantilla común de registro. | La plantilla se utilizó en las cinco desviaciones identificadas durante la prueba piloto. | Sí |
| Identificación del responsable y la fecha límite de aprobación. | Se incorporó esta información en los cinco registros. | Sí |
| Revisión de las decisiones pendientes al finalizar el segundo día laborable. | Se revisaron las cinco desviaciones y se notificaron los casos D-07 y D-09, cuyas acciones correctivas permanecían pendientes de aprobación. | Sí |
| Registro de la aprobación de las acciones correctivas. | Se documentó la fecha de aprobación de las cinco acciones correctivas. | Sí |
| Disponibilidad de evidencias suficientes desde el registro inicial. | Cuatro registros contenían información suficiente y la desviación D-09 requirió información adicional. | Parcial |
| Cumplimiento del plazo interno de aprobación. | Cuatro de las cinco acciones correctivas fueron aprobadas dentro del plazo de 3 días laborables. | Parcial |
| Evaluación de los resultados de la prueba piloto. | Se consolidaron los registros y se calculó el KPI-3. | Sí |
| Cumplimiento de la meta del KPI-3 durante el piloto. | Se obtuvo un tiempo promedio de respuesta de 2,6 días laborables. | Sí |

La verificación muestra que las cinco acciones establecidas en el plan fueron desarrolladas dentro de los plazos previstos.

Sin embargo, la disponibilidad de evidencias suficientes desde el registro inicial y el cumplimiento individual del plazo de aprobación presentaron resultados parciales, debido a la situación identificada durante la atención de la desviación D-09.

### ¿Se confirma la hipótesis?

Los resultados obtenidos durante la prueba piloto respaldan la hipótesis de mejora formulada en la etapa de planificación.

La implementación de un procedimiento común, con responsabilidades definidas, registros estandarizados y mecanismos de seguimiento, estuvo acompañada de una reducción del tiempo promedio de respuesta de 7 a 2,6 días laborables, alcanzando la meta establecida para el KPI-3.

La asignación de una autoridad de aprobación permitió establecer con claridad quién debía tomar las decisiones relacionadas con las acciones correctivas. Asimismo, la utilización de una plantilla común facilitó la organización de la información necesaria para realizar el análisis de las desviaciones.

El mecanismo de seguimiento permitió identificar oportunamente las decisiones pendientes de aprobación. Esto se evidenció en las desviaciones D-07 y D-09, para las cuales se notificó al responsable del proceso A02 al finalizar el segundo día laborable desde su registro.

No obstante, la demora presentada en la desviación D-09 permitió identificar que la disponibilidad de información técnica suficiente desde el registro inicial continúa siendo un factor determinante en el tiempo de aprobación.

Por lo tanto, se considera que la hipótesis cuenta con resultados favorables y que el procedimiento puede incorporarse a la forma habitual de trabajo del proceso A02, incluyendo un ajuste relacionado con la revisión inicial de las evidencias.

Debido a que la prueba piloto comprende únicamente cinco desviaciones, se requiere continuar con el seguimiento del indicador durante los siguientes incrementos para comprobar si la mejora se mantiene.

### Control de los efectos de la mejora

La reducción del tiempo de aprobación no debe afectar la calidad ni la efectividad de las acciones correctivas seleccionadas. Una acción aprobada dentro del plazo establecido debe contar con un análisis suficiente que permita atender adecuadamente la desviación identificada.

Por esta razón, se mantendrá el seguimiento del KPI-2 — Eficacia de las acciones correctivas sobre requisitos de calidad, cuya meta es del 100 % y cuyo umbral de alerta corresponde a valores inferiores al 80 %, según lo establecido en [[E2-03c-KPI-Evaluacion-Control]].

Este indicador permitirá evaluar si las acciones correctivas asociadas a requisitos de calidad, además de ser aprobadas oportunamente, resuelven las desviaciones que las originaron.

Al finalizar la prueba piloto, las cinco acciones correctivas se encontraban aprobadas, pero todavía no se disponía de los resultados de su ejecución y posterior verificación. Por esta razón, no se calcula un nuevo valor del KPI-2 ni se concluye que las acciones correctivas hayan sido efectivas.

La evaluación del presente ciclo se concentra en el KPI-3. La eficacia de las acciones correctivas se verificará posteriormente, una vez se disponga de los resultados de su ejecución y reevaluación.

El análisis de los resultados y la evaluación de las acciones implementadas se encuentran alineados con la tarea 6.3.2.3 b.9 de ISO/IEC/IEEE 12207:2017 y con la práctica CAR SP 2.2 de CMMI-DEV v1.3.

### Resultado acumulado del incremento

El resultado de 2,6 días laborables corresponde exclusivamente a las cinco desviaciones atendidas durante la prueba piloto y permite evaluar el desempeño del procedimiento después de implementar las acciones de mejora.

Dado que las desviaciones de la línea base y las de la prueba piloto pertenecen al segundo incremento, se calcula también el tiempo promedio de respuesta acumulado para los diez casos registrados hasta el momento.

$$
KPI_{3,\text{acumulado}}=\frac{35+13}{5+5}
$$

$$
KPI_{3,\text{acumulado}}=\frac{48}{10}=4.8\text{ días laborables}
$$

| **Medición** | **Tiempo promedio de respuesta** | **Interpretación** |
|---|:---:|---|
| Línea base | 7 días laborables | Supera el umbral de alerta. |
| Prueba piloto | 2,6 días laborables | Cumple la meta del KPI-3. |
| Acumulado de las diez desviaciones | 4,8 días laborables | No supera el umbral de alerta, pero no cumple la meta. |

El resultado acumulado conserva el efecto de las demoras presentadas antes de implementar el procedimiento. Por esta razón, aunque la prueba piloto cumple la meta establecida, el promedio de las diez desviaciones registradas todavía se encuentra por encima de los 3 días laborables.

La medición general del indicador se realizará al cierre del incremento, considerando todas las desviaciones que correspondan de acuerdo con su definición operativa.

Para efectos de la evaluación del ciclo PDCA, la mejora se determina mediante la comparación entre la línea base y los resultados de la prueba piloto.

---

## 4. Actuar

A partir de los resultados obtenidos durante la prueba piloto y del cumplimiento de la meta del KPI-3, el equipo decide incorporar el procedimiento de aprobación y seguimiento de acciones correctivas a la forma habitual de trabajo del proceso A02 — Evaluación y control del proyecto.

La estandarización tiene como propósito mantener la mejora alcanzada, garantizar que los integrantes del equipo apliquen criterios comunes para el tratamiento de las desviaciones y prevenir la recurrencia de los problemas identificados.

Adicionalmente, se establece la necesidad de verificar que las evidencias incorporadas desde el registro inicial sean suficientes para realizar el análisis de impacto y aprobar oportunamente las acciones correctivas, considerando la situación presentada durante la atención de la desviación D-09.

### Estandarización de las acciones de mejora

Para incorporar el procedimiento a la metodología de trabajo del proyecto, se establecen las siguientes modificaciones en los artefactos existentes:

| **Artefacto** | **Modificación requerida** |
|---|---|
| [[07d-Proceso-Evaluacion-control-proyecto]] — Narrativa de implementación consolidada. | Incorporar el procedimiento para registrar, analizar, aprobar, ejecutar y verificar las acciones correctivas, incluyendo el mecanismo de seguimiento de las decisiones pendientes. |
| [[08a-PMP]] — Sección 4.6.3. Autoridades y responsabilidades. | Formalizar al responsable del proceso A02 como autoridad encargada de aprobar las acciones correctivas y establecer las responsabilidades asociadas al tratamiento de las desviaciones. |
| [[08a-PMP]] — Sección 6. Evaluación y control. | Incorporar el plazo interno de aprobación de 3 días laborables, la revisión de las decisiones pendientes al finalizar el segundo día desde su registro y el seguimiento del KPI-3. |
| [[08a-PMP]] — Sección 4.2. Mejora de los procesos. | Documentar el ciclo PDCA, los resultados obtenidos, las lecciones aprendidas y las medidas establecidas para mantener la mejora. |
| Plantilla de registro de desviaciones en GitHub Issues. | Incorporar como formato común los campos de identificación, origen, descripción, fecha de registro, evidencias, análisis de impacto, acción propuesta, responsable de aprobación, fecha límite, fecha de aprobación y estado. Incluir una revisión de la suficiencia de las evidencias desde el registro inicial. |
| Prácticas de seguimiento del equipo. | Incorporar la revisión de las desviaciones pendientes de aprobación como complemento de las revisiones semanales del proceso A02. |

Las modificaciones correspondientes al Plan de Gestión del Proyecto se incorporarán durante el Paso 6 de la Entrega 2, manteniendo la trazabilidad con los procesos y compromisos establecidos en la documentación del proyecto.

### Ajuste del procedimiento a partir de la prueba piloto

La situación presentada durante la atención de la desviación D-09 permitió identificar que la existencia de una plantilla común no garantiza por sí sola que la información registrada sea suficiente para aprobar una acción correctiva.

Por esta razón, se decide complementar el procedimiento mediante una revisión inicial de las evidencias.

El responsable técnico de la actividad afectada deberá verificar, desde el momento en que se registra la desviación, que la información incorporada permita identificar el problema, establecer sus posibles consecuencias y formular una acción correctiva.

Para realizar esta revisión se establecen los siguientes criterios:

| **Criterio de revisión** | **Condición requerida** |
|---|---|
| Descripción del problema. | Identificar la situación observada y la condición esperada. |
| Condiciones de ocurrencia. | Especificar las circunstancias bajo las cuales se presentó la desviación. |
| Evidencias. | Incorporar los resultados de las pruebas, registros o documentos que respalden el problema identificado. |
| Análisis de impacto. | Disponer de información suficiente para determinar las posibles consecuencias sobre los requisitos, la calidad, el cronograma o los riesgos del proyecto. |
| Acción correctiva propuesta. | Contar con información que permita formular una medida adecuada para atender la desviación. |

Cuando la información sea insuficiente, se solicitará su complementación desde el registro inicial, evitando que esta necesidad se identifique únicamente cuando se aproxima el vencimiento del plazo de aprobación.

La solicitud de información adicional no modificará la fecha inicial de registro de la desviación ni reiniciará el plazo de aprobación. De esta manera, el KPI-3 continuará representando el tiempo total transcurrido desde la identificación registrada del problema hasta la aprobación de la acción correctiva.

Este ajuste se incorpora al procedimiento y su efectividad deberá evaluarse durante las siguientes mediciones del proceso.

### Seguimiento de la mejora

El KPI-3 continuará midiéndose al cierre de cada incremento, de acuerdo con la periodicidad y la metodología de cálculo establecidas en [[E2-03c-KPI-Evaluacion-Control]].

El seguimiento permitirá determinar si el procedimiento mantiene el tiempo promedio de respuesta dentro de la meta de 3 días laborables o menos.

Asimismo, se mantendrá el seguimiento del KPI-2 para verificar que la reducción del tiempo de aprobación no afecte la eficacia de las acciones correctivas relacionadas con los requisitos de calidad.

| **Aspecto de seguimiento** | **Criterio de control** | **Responsable** | **Momento de revisión** |
|---|---|---|---|
| Tiempo promedio de respuesta ante desviaciones. | Mantener el KPI-3 en 3 días laborables o menos. | Analista de calidad y mejora continua. | Al cierre de cada incremento. |
| Decisiones pendientes de aprobación. | Identificar y notificar las acciones correctivas que permanezcan pendientes al finalizar el segundo día laborable. | Responsable del proceso A02. | Segundo día laborable desde el registro de cada desviación. |
| Suficiencia de las evidencias. | Verificar que la información registrada permita realizar el análisis de impacto y formular una acción correctiva. | Responsable técnico de la actividad afectada. | Durante el registro de cada desviación. |
| Eficacia de las acciones correctivas sobre requisitos de calidad. | Mantener la meta del 100 % establecida para el KPI-2 y atender los incumplimientos de su umbral de alerta. | Analista de calidad y mejora continua, con apoyo de los responsables técnicos. | Durante las reevaluaciones y conforme a la periodicidad del indicador. |

Si el KPI-3 presenta valores superiores a 3 días laborables, se revisarán las causas que dificultan el cumplimiento de la meta. Si supera el umbral de alerta de 5 días laborables, se evaluará la necesidad de iniciar un nuevo ciclo PDCA.

De igual manera, si el KPI-2 presenta resultados inferiores a su meta, se revisará la eficacia de las acciones correctivas ejecutadas. En caso de superar su condición de alerta, correspondiente a valores inferiores al 80 %, se analizarán las causas del incumplimiento y se establecerán las medidas correspondientes.

La incorporación del procedimiento a la documentación del proyecto se encuentra alineada con las prácticas GP 2.2 y CAR SP 2.3 de CMMI-DEV v1.3, relacionadas con el mantenimiento de la planificación del proceso y el registro de los resultados del análisis y resolución de causas.

### Lección aprendida

La identificación y el registro de una desviación no garantizan que esta sea atendida oportunamente. Para lograr un tratamiento adecuado es necesario establecer responsabilidades claras, disponer de información suficiente para la toma de decisiones y contar con mecanismos de seguimiento que permitan atender las acciones correctivas dentro de los plazos establecidos.

La aplicación del ciclo PDCA permitió identificar que las demoras en la aprobación de las acciones correctivas estaban relacionadas principalmente con la organización del proceso de evaluación y control, y no exclusivamente con la complejidad técnica de las desviaciones.

La definición de una autoridad de aprobación, la utilización de registros estandarizados y el seguimiento de las decisiones pendientes facilitaron la atención de las desviaciones durante la prueba piloto.

Sin embargo, la necesidad de complementar las evidencias técnicas de la desviación D-09 permitió reconocer que la calidad de la información registrada es tan importante como el cumplimiento de los plazos establecidos.

Como resultado, se incorporó una revisión inicial de las evidencias al procedimiento, con el propósito de reducir las consultas adicionales y evitar demoras durante el análisis y la aprobación de las acciones correctivas.

### Cierre del ciclo PDCA

El tiempo promedio de respuesta ante desviaciones pasó de 7 a 2,6 días laborables, obteniéndose una reducción de 4,4 días laborables, equivalente al 62,86 % respecto a la línea base.

La prueba piloto alcanzó la meta establecida para el KPI-3 y permitió que cuatro de las cinco acciones correctivas fueran aprobadas dentro del plazo interno de 3 días laborables.

En consecuencia, se decide estandarizar el procedimiento de tratamiento de desviaciones, incorporar la revisión inicial de las evidencias y mantener el seguimiento de los indicadores KPI-3 y KPI-2 durante los siguientes incrementos.

El cierre del ciclo PDCA no implica el cierre de las desviaciones registradas durante la prueba piloto. Cada una deberá continuar su tratamiento hasta que la acción correctiva correspondiente sea ejecutada y se compruebe su efectividad.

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