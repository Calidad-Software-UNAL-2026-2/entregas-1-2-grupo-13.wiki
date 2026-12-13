
# Entrega 2 · Paso 4a — Ciclo PDCA

El ciclo PDCA se desarrolla sobre el proceso de Evaluación y Control del Proyecto (A02) de EmergAlert, siguiendo la metodología de mejora continua presentada en la Sesión 18 de Calidad de Software (Espinosa Bedoya, diap. 13–17).

Se conservan los indicadores, metas, umbrales de alerta, actividades y requisitos establecidos en las entregas anteriores. Las desviaciones, los tiempos de respuesta y los resultados del ciclo corresponden a una simulación académica.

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

La técnica de los cinco porqués permite profundizar desde el problema observado hasta una posible causa raíz, evitando que las acciones de mejora se concentren únicamente en sus síntomas (Espinosa Bedoya, Sesión 18, diap. 24).

**Causas seleccionadas del Ishikawa:** autoridad de aprobación no delimitada y ausencia de un procedimiento operativo con plazos y mecanismos de escalamiento.

| **#** | **¿Por qué?** | **Respuesta** |
|---|---|---|
| 1 | ¿Por qué el tiempo promedio de respuesta ante desviaciones alcanzó 7 días laborables? | Porque las acciones correctivas permanecieron pendientes de aprobación durante varios días después del registro de las desviaciones. |
| 2 | ¿Por qué las acciones correctivas permanecieron pendientes de aprobación? | Porque los integrantes tuvieron que realizar consultas adicionales para determinar quién debía aprobarlas y obtener la información necesaria para tomar la decisión. |
| 3 | ¿Por qué fue necesario realizar consultas adicionales? | Porque los registros de desviaciones no contenían de manera uniforme el análisis de impacto, las evidencias, el responsable de aprobación y el plazo correspondiente. |
| 4 | ¿Por qué los registros no contenían esta información de manera uniforme? | Porque el proceso de evaluación y control no contaba, dentro del escenario simulado, con un flujo operativo común que estableciera cómo registrar, analizar y aprobar las acciones correctivas. |
| 5 | ¿Por qué no se había establecido un flujo operativo común? | Porque la planificación del proceso A02 definió las actividades generales de evaluación y control, pero no concretó completamente las autoridades de aprobación, los plazos internos de respuesta y los mecanismos de escalamiento necesarios para atender oportunamente las desviaciones. |

### 1.3 Hipótesis de causa raíz

La causa raíz propuesta corresponde a una definición operativa insuficiente del procedimiento de aprobación de acciones correctivas del proceso A02, particularmente en lo relacionado con las autoridades de aprobación, la información requerida para tomar decisiones, los plazos internos y los mecanismos de escalamiento.

Se selecciona esta hipótesis porque permite explicar conjuntamente las causas identificadas en las categorías personas, proceso, herramientas e información del diagrama de Ishikawa. Asimismo, guarda relación con la brecha documentada en la sección 4.6.3 de [[08a-PMP]], donde se identifica la necesidad de precisar las autoridades y responsabilidades de los procesos de apoyo.

La hipótesis se concentra en una causa que puede ser controlada directamente por el equipo mediante la mejora de sus procedimientos y el aprovechamiento de las herramientas existentes, sin depender de modificaciones en los servicios externos del SGC o del IDEAM.

De acuerdo con la distinción entre corrección, acción correctiva y mejora continua presentada en la Sesión 18, diapositiva 8, se establecen los siguientes niveles de intervención:

| Tipo de intervención | Aplicación en EmergAlert |
|---|---|
| Corrección | Tramitar las acciones correctivas que permanecen pendientes de aprobación. |
| Acción correctiva sobre el proceso | Establecer un procedimiento uniforme que permita atender las causas de las demoras de aprobación. |
| Mejora continua | Realizar seguimiento periódico al KPI-3, evaluar la efectividad del procedimiento y estandarizar las prácticas que permitan mantener la mejora. |

**Hipótesis de mejora:** si se establece un procedimiento común para registrar, analizar y aprobar las acciones correctivas, con responsabilidades, plazos y mecanismos de escalamiento definidos, entonces el tiempo promedio de respuesta ante desviaciones se reducirá de 7 días laborables a 3 días laborables o menos.

La hipótesis se evaluará mediante una prueba piloto y una nueva medición del KPI-3, conservando su definición operativa y los criterios de interpretación establecidos en el Paso 3.

El análisis se apoya en el área de proceso de Análisis y Resolución de Causas (CAR) de CMMI-DEV v1.3, particularmente en las prácticas CAR SP 1.1 y SP 1.2, relacionadas con la selección de resultados para su análisis y la identificación de sus causas.

### 1.4 Plan de acción

El plan de acción se orienta a intervenir la causa raíz propuesta, mediante una prueba piloto que permita evaluar la mejora antes de extenderla a todo el proyecto, siguiendo la metodología PDCA presentada en la Sesión 18, diapositivas 14–15.

| **Acción** | **Responsable** | **Plazo** |
|---|---|---|
| A1. Definir el flujo operativo para el tratamiento de desviaciones, diferenciando las responsabilidades de registro, análisis, aprobación, ejecución y verificación. Formalizar la autoridad encargada de aprobar las acciones correctivas. | Equipo del proyecto, con apoyo del analista de calidad / mejora continua. | Día laborable 1 del ciclo. |
| A2. Establecer una plantilla común para registrar desviaciones en GitHub Issues, incluyendo actividad o requisito afectado, descripción, evidencia, análisis de impacto, acción propuesta, responsable de aprobación y fecha límite. | Analista de calidad / mejora continua. | Día laborable 2 del ciclo. |
| A3. Establecer un plazo interno de aprobación de 3 días laborables y revisar las desviaciones pendientes al finalizar el segundo día desde su registro. Cuando una desviación permanezca sin decisión, se comunicará al responsable autorizado para su atención. | Responsable del proceso A02, cuya autoridad se formaliza mediante la acción A1. | Día laborable 2 del ciclo. |
| A4. Socializar el procedimiento y aplicar una prueba piloto sobre cinco nuevas desviaciones relacionadas con las actividades ACT-12 (#79), ACT-13 (#80) y ACT-15 (#82). | Responsable de A02 y responsables técnicos de las actividades involucradas. | Días laborables 3 a 7 del ciclo. |
| A5. Verificar la aplicación del procedimiento, consolidar los registros del piloto y calcular nuevamente el KPI-3. | Analista de calidad / mejora continua. | Al cierre del piloto, con consolidación al cierre del incremento. |

La asignación de responsabilidades se plantea por función. La formalización de la autoridad de aprobación constituye una de las acciones de mejora y deberá quedar documentada en la actualización del PMP.

El plazo interno de 3 días para cada aprobación se propone como mecanismo de gestión para favorecer el cumplimiento de la meta promedio del KPI-3. No corresponde a un plazo contractual ni a una exigencia establecida directamente por la ISO o CMMI.

- **Valor del KPI que se espera alcanzar:** 3 días laborables o menos, correspondiente a la meta establecida en [[E2-03c-KPI-Evaluacion-Control]].

El plan de acción se relaciona con las siguientes disposiciones normativas:

| Referencia normativa | Aplicación en el plan de acción |
|---|---|
| ISO/IEC/IEEE 12207:2017, 6.3.2.3 a.1 | Complementar la estrategia de evaluación y control del proyecto. |
| ISO/IEC/IEEE 12207:2017, 6.3.2.3 b.10 | Estandarizar el registro y comunicación de las desviaciones identificadas. |
| ISO/IEC/IEEE 12207:2017, 6.3.2.3 c.1 | Establecer acciones para atender los problemas identificados. |
| CMMI-DEV v1.3, GP 2.4 | Definir responsabilidades y autoridades para la ejecución del proceso. |
| CMMI-DEV v1.3, PMC SP 2.1 y SP 2.2 | Analizar los problemas y establecer las acciones correctivas correspondientes. |
| CMMI-DEV v1.3, CAR SP 2.1 | Implementar las propuestas de acción derivadas del análisis de causas. |

El plan de acción no modifica los requisitos funcionales, los requisitos no funcionales ni los compromisos contractuales de EmergAlert. Su alcance se concentra en mejorar la ejecución del proceso de evaluación y control del proyecto.

---

## 2. Hacer

Se simula la implementación del plan de acción mediante una prueba piloto dentro del segundo incremento de EmergAlert, limitada a las actividades ACT-12, ACT-13 y ACT-15.

Inicialmente, el equipo establece el flujo operativo para el tratamiento de las desviaciones y define las responsabilidades correspondientes. Se diferencia la aprobación de una acción correctiva de su ejecución y posterior verificación, con el propósito de conservar la definición del KPI-3.

El flujo propuesto comprende las siguientes actividades:

1. Registrar la desviación en GitHub Issues.
2. Relacionarla con la actividad, requisito o riesgo correspondiente.
3. Incorporar la evidencia y el análisis de impacto.
4. Proponer una acción correctiva.
5. Asignar el responsable autorizado para aprobarla.
6. Revisar las decisiones pendientes al finalizar el segundo día laborable.
7. Registrar la aprobación y continuar con la ejecución y verificación de la acción correctiva.

Para facilitar la aplicación del procedimiento, se propone utilizar la siguiente estructura de registro:

| Campo | Información que se registra |
|---|---|
| Identificación | Identificador de la desviación. |
| Origen | Actividad, requisito o riesgo relacionado. |
| Descripción | Situación observada y condición esperada. |
| Fecha de registro | Fecha en la que se identifica y documenta la desviación. |
| Evidencia | Información que respalda la existencia de la desviación. |
| Análisis de impacto | Posibles consecuencias sobre la calidad, el cronograma, el costo o los riesgos. |
| Acción correctiva propuesta | Medida planteada para atender el problema y sus causas. |
| Responsable de aprobación | Rol autorizado para aprobar la acción correctiva. |
| Fecha límite de aprobación | Plazo interno establecido para tomar la decisión. |
| Fecha de aprobación | Fecha en la que se aprueba formalmente la acción correctiva. |
| Estado | Situación actual de la desviación y de su tratamiento. |

El procedimiento se aplica de manera simulada a cinco nuevas desviaciones comparables con las utilizadas para establecer la línea base, manteniendo el mismo número de casos y la distribución de actividades relacionadas.

Durante el piloto se presenta una dificultad: uno de los registros requiere complementar su evidencia técnica antes de aprobar la acción correctiva. Por esta razón, el tiempo de respuesta de dicho caso alcanza 4 días laborables, superando el plazo interno propuesto de 3 días. Los demás casos reciben una aprobación dentro del plazo establecido.

Esta situación permite identificar que la definición de responsabilidades, la estandarización de los registros y la revisión de decisiones pendientes pueden reducir las demoras, aunque todavía existe una oportunidad de mejora relacionada con la suficiencia de las evidencias desde el registro inicial.

La aprobación de las acciones correctivas no implica su cierre. Su ejecución y la comprobación de su efectividad continúan realizándose conforme a la caracterización de A02 en [[07d-Proceso-Evaluacion-control-proyecto]], particularmente a las prácticas PMC SP 2.2 y SP 2.3 de CMMI-DEV v1.3.

---

## 3. Verificar

Una vez aplicado el procedimiento propuesto, se realiza una nueva medición simulada del KPI-3.

Se conserva la definición operativa, la unidad de medida, los criterios de interpretación y la cantidad de desviaciones consideradas en la línea base. De esta manera, se evita que las diferencias entre los resultados se deban a una modificación de la fórmula o del método de medición.

| Desviación simulada del piloto | Actividad relacionada | Tiempo de respuesta (días laborables) |
|---|---|---:|
| D-06 | ACT-12 (#79) | 2 |
| D-07 | ACT-12 (#79) | 3 |
| D-08 | ACT-13 (#80) | 2 |
| D-09 | ACT-13 (#80) | 4 |
| D-10 | ACT-15 (#82) | 2 |
| **Total** | | **13** |

El nuevo valor del indicador es:

$$
KPI_{nuevo}=\frac{2+3+2+4+2}{5}=2,6\text{ días laborables}
$$

| **Línea base** | **Meta** | **Valor nuevo (simulado)** |
|---|---|---|
| 7 días laborables | 3 días laborables o menos | 2,6 días laborables |

- **Comparación con la línea base y con la meta:**

  La reducción absoluta del tiempo promedio de respuesta corresponde a:

$$
\Delta KPI=7-2,6=4,4\text{ días laborables}
$$

La reducción porcentual respecto a la línea base se calcula como:

$$
Mejora=\frac{KPI_{inicial}-KPI_{nuevo}}{KPI_{inicial}}\times100
$$

$$
Mejora=\frac{7-2,6}{7}\times100=62,86\%
$$

El resultado simulado representa una reducción del 62,86 % en el tiempo promedio de respuesta ante desviaciones. El nuevo valor se encuentra 0,4 días laborables por debajo de la meta y 2,4 días laborables por debajo del umbral de alerta.

Como complemento al análisis del promedio, se realiza la siguiente comparación descriptiva:

| Parámetro | Línea base | Después del PDCA |
|---|---:|---:|
| Número de desviaciones | 5 | 5 |
| Tiempo promedio de respuesta | 7 días | 2,6 días |
| Mediana | 7 días | 2 días |
| Desviación estándar muestral | 1 día | 0,89 días |
| Tiempo máximo de respuesta | 8 días | 4 días |
| Casos con tiempo de respuesta de 3 días o menos | 0 de 5 | 4 de 5 |
| Casos con tiempo de respuesta superior a 5 días | 5 de 5 | 0 de 5 |

Estos parámetros complementarios permiten interpretar la distribución de los tiempos de respuesta y no constituyen nuevos KPI del Paso 3. Su incorporación responde a lo presentado en la Sesión 13, diapositivas 38–41, respecto a la importancia de considerar la dispersión y los casos fuera de los límites establecidos.

Aunque uno de los casos supera el plazo interno propuesto de 3 días laborables, el indicador promedio cumple con la meta establecida y ninguno de los casos del piloto supera los 5 días laborables.

### Verificación del cumplimiento del plan de acción

| Aspecto verificado | Resultado simulado |
|---|---|
| Definición de la autoridad de aprobación. | Se formaliza antes de iniciar el piloto. |
| Utilización del formato común de registro. | Se aplica en las cinco desviaciones. |
| Identificación del responsable y la fecha límite. | Se incorpora en los cinco registros. |
| Revisión de las desviaciones pendientes al segundo día. | Se aplica el mecanismo de seguimiento previsto. |
| Registro de la aprobación de las acciones correctivas. | Se documenta para las cinco desviaciones. |
| Suficiencia de las evidencias desde el registro inicial. | Cuatro registros contienen información suficiente; uno requiere información adicional. |
| Cumplimiento de la meta del KPI-3. | Se obtiene un promedio de 2,6 días laborables. |

- **¿Se confirma la hipótesis?**

  Los resultados obtenidos son consistentes con la hipótesis de causa raíz formulada, puesto que la aplicación del procedimiento propuesto coincide con una reducción del tiempo promedio de respuesta de 7 a 2,6 días laborables, alcanzando la meta establecida para el KPI-3.

  La definición de responsabilidades, la disponibilidad de información uniforme y el seguimiento oportuno de las decisiones pendientes permiten explicar la mejora representada en el escenario.

  Sin embargo, uno de los casos presenta un tiempo de respuesta de 4 días laborables debido a la necesidad de complementar su evidencia técnica. Esto indica que, aunque se alcanzó la meta del indicador promedio, permanece una oportunidad de mejora relacionada con la calidad de la información registrada.

  Debido a que los resultados corresponden a una simulación académica y a una muestra reducida, no constituyen una confirmación empírica de la causa raíz ni permiten garantizar que se obtendrán los mismos resultados durante la ejecución real del proyecto.

### Control de los efectos de la mejora

La reducción del tiempo de aprobación no debe conseguirse a costa de la calidad de las decisiones adoptadas. Una aprobación rápida no garantiza que la acción correctiva seleccionada sea efectiva.

Por esta razón, durante la ejecución real del proyecto se mantendrá el seguimiento del KPI-2 — Eficacia de las acciones correctivas sobre requisitos de calidad, definido en [[E2-03c-KPI-Evaluacion-Control]], cuya meta es del 100 % y cuyo umbral de alerta corresponde a valores inferiores al 80 %.

Este indicador permitirá verificar que las acciones correctivas asociadas a requisitos de calidad, además de ser aprobadas oportunamente, resuelvan las desviaciones que las originaron.

No se realiza una medición adicional del KPI-2 en este ciclo, dado que el alcance del ejercicio se concentra en el KPI-3 y la eficacia de las acciones requiere disponer de los resultados posteriores a su ejecución y reevaluación.

La verificación del ciclo se relaciona con la tarea 6.3.2.3 b.9 de ISO/IEC/IEEE 12207:2017, correspondiente al análisis de resultados de medición y formulación de recomendaciones, y con la práctica CAR SP 2.2 de CMMI-DEV v1.3, relacionada con la evaluación del efecto de las acciones implementadas.

---

## 4. Actuar

Dado que el valor simulado del KPI-3 alcanza la meta establecida, se propone estandarizar el procedimiento de aprobación y seguimiento de las acciones correctivas dentro del proceso A02.

De acuerdo con lo presentado en la Sesión 18, diapositiva 17, la estandarización consiste en incorporar los cambios exitosos a la forma habitual de trabajo, evitando que el proceso regrese a sus condiciones anteriores.

| **Artefacto** | **Cambio que se estandariza** |
|---|---|
| [[07d-Proceso-Evaluacion-control-proyecto]] — Narrativa de implementación consolidada. | Incorporar el flujo operativo para registrar, analizar, aprobar, ejecutar y verificar las acciones correctivas, incluyendo el mecanismo de escalamiento de decisiones pendientes. |
| [[08a-PMP]] — Sección 4.6.3, Autoridades y responsabilidades. | Definir explícitamente la autoridad encargada de aprobar las acciones correctivas y las responsabilidades asociadas al seguimiento de las desviaciones. |
| [[08a-PMP]] — Sección 6, Evaluación y control. | Incorporar el plazo interno de aprobación de 3 días laborables, la revisión de desviaciones pendientes al finalizar el segundo día y el seguimiento del KPI-3. |
| [[08a-PMP]] — Sección 4.2, Mejora de los procesos. | Documentar la aplicación del ciclo PDCA, los resultados obtenidos, la lección aprendida y el procedimiento de seguimiento de las mejoras. |
| Plantilla de registro de desviaciones en GitHub Issues. | Estandarizar los campos de identificación, origen, evidencia, análisis de impacto, acción propuesta, responsable, fecha límite y fecha de aprobación. |
| Prácticas de seguimiento del equipo. | Incorporar la revisión de las desviaciones pendientes de aprobación como complemento de las revisiones semanales establecidas para A02. |

Las modificaciones propuestas deberán incorporarse en la actualización del PMP correspondiente al Paso 6 de la Entrega 2, conservando la trazabilidad respecto a la documentación de la Entrega 1.

Durante la ejecución real del proyecto se continuará midiendo el KPI-3 al cierre de cada incremento, conforme a su definición operativa. También se mantendrá el seguimiento del KPI-2 para evitar que una reducción del tiempo de respuesta afecte la eficacia de las acciones correctivas sobre los requisitos de calidad.

La estandarización propuesta se relaciona con la práctica GP 2.2 de CMMI-DEV v1.3, correspondiente a la planificación y mantenimiento del proceso, y con CAR SP 2.3, relacionada con el registro de los datos obtenidos durante el análisis y la resolución de causas.

**Lección aprendida:** identificar y registrar una desviación no garantiza que esta sea atendida oportunamente. La efectividad del proceso de evaluación y control depende también de que existan responsabilidades claramente definidas, información suficiente para tomar decisiones y mecanismos de seguimiento que eviten la acumulación de acciones correctivas pendientes.

Aunque la meta del KPI-3 se alcanza dentro del escenario simulado, la demora presentada en uno de los casos evidencia la conveniencia de verificar la suficiencia de las evidencias desde el registro inicial de cada desviación. Este aspecto podrá considerarse en un ciclo posterior si las mediciones reales muestran nuevos incumplimientos.

---

## Referencias

- Espinosa Bedoya, A. (s. f.). *Mejora del proceso de software*. Material de clase, Sesión 18, diapositivas 4, 8, 11, 13–17 y 22–24. Calidad de Software (3007849), Universidad Nacional de Colombia, Facultad de Minas.

- Espinosa Bedoya, A. (s. f.). *Método GQM — Goal Question Metric*. Material de clase, Sesión 13, diapositivas 11, 14 y 38–41. Calidad de Software (3007849), Universidad Nacional de Colombia, Facultad de Minas.

- Espinosa Bedoya, A. (s. f.). *CMMI*. Material de clase, Sesión 19, diapositivas 3–4. Calidad de Software (3007849), Universidad Nacional de Colombia, Facultad de Minas.

- ISO/IEC/IEEE. (2017). *Systems and software engineering — Software life cycle processes*. ISO/IEC/IEEE 12207:2017, primera edición, cláusula 6.3.2, Evaluación y Control del Proyecto.

- CMMI Product Team. (2010). *CMMI for Development, Version 1.3* (Informe técnico CMU/SEI-2010-TR-033). Software Engineering Institute, Carnegie Mellon University. Áreas de proceso Monitoreo y Control del Proyecto (PMC) y Análisis y Resolución de Causas (CAR); prácticas genéricas GP 2.2 y GP 2.4.

- Rúbrica de Evaluación Entrega 2 — Calidad de Software. Paso 4: Ciclo de mejora continua (PDCA).

- [[07a-Aplicacion-Normativa]].
- [[07d-Proceso-Evaluacion-control-proyecto]].
- [[06a-Intro-Estimacion]].
- [[08a-PMP]].
- [[E2-03c-KPI-Evaluacion-Control]].
- [ACT-12 — Integración con SGC e IDEAM (#79)](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-13/issues/79).
- [ACT-13 — Identificación de áreas de afectación (#80)](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-13/issues/80).
- [ACT-15 — Consulta y gestión de alertas (#82)](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-13/issues/82).
