# Paso 5.1 — Introducción a la Gestión de Riesgos

Redactar una breve introducción de cómo el equipo abordará la gestión
de riesgos, mediante un ejercicio de *tailoring* de los procesos
correspondientes de la norma de ciclo de vida (ISO/IEC/IEEE 12207:2017)
y de los objetivos y prácticas específicas y genéricas del CMMI
asociados a dicho proceso.

> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quienes lideren los ejercicios de *tailoring* de los
> Pasos 6 y 7, de modo que — entre este paso, el Paso 6 y los tres (3)
> procesos mínimos del Paso 7 — cada uno de los cinco integrantes del
> equipo realice un ejercicio completo e independiente de *tailoring*
> de ISO/IEC/IEEE 12207 y CMMI.

## Desarrollo del tailoring

## 1. Introducción

### 1.1 Propósito del documento

Este documento describe cómo se lleva a cabo, bajo criterios normativos, la aplicación inicial del proceso de **gestión de riesgos del proyecto** (Paso 5 de la Entrega 1). Toma como insumo la línea base de requisitos aprobada en el Paso 2, el mapa de procesos caracterizado en el Paso 3 y los resultados de la planificación del proyecto del Paso 4. Su resultado es la **estrategia de gestión de riesgos** y el **registro de riesgos del proyecto**, en el cual se documentan su identificación, análisis, priorización y tratamiento — proporcionando una base para la estimación, el cronograma y el presupuesto del Paso 6, así como para la aplicación continua del proceso de gestión de riesgos durante el ciclo de vida del proyecto.

### 1.2 Documentos complementarios de esta sección

| Página / artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| [[02a-Tailoring-Normativo-Requisitos]] | Tailoring del proceso de requisitos | Insumo: línea base de requisitos aprobada de la cual se identificaran riesgos que no permitan cumplir con el desarrollo de los mismos |
| [[03a-Mapa-Procesos-Caracterizacion]] | Mapa de procesos (estratégicos, de apoyo y clave) | Insumo: procesos del ciclo de vida de para identificar riesgos que no permitan el desarrollo satisfactorio del alguno  |
| [[04b-Declaracion-Alcance]] | Alcance, entregables y EDT/WBS | Insumo: permite ajustar los riesgos frente a los compromisos y restricciones del software |
| [[04c-Modelo-Ciclo-Vida]] | Modelo de ciclo de vida | Insumo: Identificar riesgos referentes al cronogramas, entregables, etapas, transiciones etc. |
| [[05a-Intro-Gestion-Riesgos]] | Gestion del riesgo: tailoring normativo | Resultado de este proceso |
| GitHub Issues + vista "Registro de Riesgos" del Project | Registro, análisis, estrategias | Resultado de la aplicación normativa de este proceso y su registro en Issues |
---

## 2. Uso y adaptación de las normas

### 2.1 ISO/IEC/IEEE 12207:2017 — Proceso 6.3.4 Proceso de gestión de riesgos

> **6.3.4.1 Purpose:** *"The purpose of the Risk Management process is to identify, analyze, treat and monitor the risks continually."*
 
**Contexto que justifica la adaptación.** Se integra el proceso 6.3.4 (*Risk Management Process*) para anticipar y gestionar las situaciones de incertidumbre que puedan comprometer el cumplimiento de los requisitos establecidos en el Paso 2, la ejecución de los procesos caracterizados en el Paso 3 y los objetivos, restricciones y entregables definidos en el Paso 4. De sus cinco actividades, se ejecutan las correspondientes a la planificación, la gestión inicial del perfil y el análisis de riesgos; la actividad de tratamiento se aplica con una profundidad acotada a su planificación, mientras que las tareas de monitoreo continuo se difieren a la ejecución del proyecto. Esta adaptación responde al alcance de la entrega, centrada en la planificación inicial, sin excluir la aplicación continua del proceso durante el ciclo de vida. Sus resultados servirán como insumo para la estimación, el cronograma y el presupuesto del Paso 6. Este proceso se encuentra caracterizado como **A04 — Gestión de riesgos** en [[03a-Mapa-Procesos-Caracterizacion]].
 
| Actividad y tarea de 6.3.4.3 | Texto de la norma | Decisión | Justificación |
|---|---|---|---|
| **a) Planificar la gestión de riesgos** — tarea 1: Definir la estrategia de gestión de riesgos | *"a) Plan risk management. 1) Define the risk management strategy."* | **Se aplica** | Es necesario definir cómo se identificarán, analizarán, priorizarán, tratarán y monitorearán los riesgos del proyecto, estableciendo un mecanismo común de gestión que evite decisiones improvisadas o criterios inconsistentes entre los integrantes del equipo. |
| a) tarea 2: Definir y registrar el contexto del proceso de gestión de riesgos | *"2) Define and record the context of the Risk Management process."* — NOTE 1: *"This includes a description of stakeholders' perspectives, risk categories, and a description (perhaps by reference) of the technical and managerial objectives, assumptions and constraints. […]"* | **Se aplica** (A modo de consolidado) | Los objetivos, restricciones, requisitos, interesados y procesos definidos en los pasos anteriores permiten delimitar el contexto sobre el cual se realizará la identificación de riesgos. No es necesario generar nuevamente esta información, sino consolidarla y establecer las categorías de riesgos pertinentes para el proyecto. |
| **b) Gestionar el perfil de riesgos** — tarea 1: Definir y registrar los umbrales de riesgo y las condiciones bajo las cuales se puede aceptar un nivel de riesgo | *"b) Manage the risk profile. 1) Define and record the risk thresholds and conditions under which a level of risk may be accepted."* | **Se aplica** | Es necesario determinar bajo qué condiciones un riesgo puede considerarse aceptable y cuándo requiere tratamiento, evitando que esta decisión dependa exclusivamente de apreciaciones subjetivas de los integrantes del equipo. |
| b) tarea 2: Establecer y mantener un perfil de riesgos | *"2) Establish and maintain a risk profile."* — NOTE: *"The risk profile records: the risk management context; a record of each risk's state including its likelihood of occurrence, consequences, and risk thresholds; the priority of each risk based on risk criteria supplied by the stakeholders; and the risk action requests along with the status of their treatment. […]"* | **Se aplica** | Consolidar los riesgos identificados en un registro que incluya su probabilidad, impacto, prioridad, tratamiento y estado permite disponer de una visión integral de las incertidumbres del proyecto y facilita su trazabilidad durante el ciclo de vida. |
| b) tarea 3: Proporcionar periódicamente el perfil de riesgos pertinente a los interesados, según sus necesidades | *"3) Periodically provide the relevant risk profile to stakeholders based upon their needs."* | **Se aplica parcialmente** | Se establece el mecanismo mediante el cual se comunicará el estado de los riesgos a los interesados pertinentes, según sus necesidades de información. La comunicación periódica se efectuará durante la ejecución del proyecto, por lo que en esta etapa únicamente se define su planificación. |
| **c) Analizar los riesgos** — tarea 1: Identificar riesgos según las categorías establecidas | *"c) Analyze risks. 1) Identify risks in the categories described in the risk management context."* | **Se aplica** | Identificar sistemáticamente los riesgos a partir de los requisitos, los procesos, los objetivos, las restricciones, la EDT y el modelo de ciclo de vida permite anticipar situaciones que puedan comprometer el éxito del proyecto, en lugar de limitarse a reaccionar cuando estas se materialicen. |
| c) tarea 2: Estimar la probabilidad y las consecuencias de cada riesgo | *"2) Estimate the likelihood of occurrence and consequences of each identified risk."* — NOTE: *"Consequences of a risk typically involve technical, schedule, cost, or quality impacts."* | **Se aplica** | Estimar la posibilidad de ocurrencia y las consecuencias de cada riesgo permite dimensionar su relevancia frente al cumplimiento de los requisitos, la calidad del producto y los objetivos de costo, tiempo y desempeño del proyecto. |
| c) tarea 3: Evaluar los riesgos respecto a los umbrales definidos | *"3) Evaluate each risk against its risk thresholds."* | **Se aplica** | Contrastar los resultados del análisis con los criterios de aceptación previamente establecidos permite determinar cuáles riesgos pueden aceptarse y cuáles requieren atención, orientando los recursos disponibles hacia aquellos que representan una mayor amenaza para el proyecto. |
| c) tarea 4: Para cada riesgo que no cumpla su umbral, definir y registrar estrategias de tratamiento recomendadas y medidas | *"4) For each risk that does not meet its risk threshold, define and record recommended treatment strategies and measures."* — NOTE: *"Risk treatment strategies include, but are not limited to, eliminating the risk, reducing its likelihood of occurrence or severity of consequence, or accepting the risk.[…]"* | **Se aplica** | Es necesario establecer anticipadamente las acciones que permitan evitar, reducir o gestionar los riesgos considerados no aceptables, así como las medidas que posteriormente permitirán evaluar la efectividad de dichas acciones. |
| **d) Tratar los riesgos** — tarea 1: Identificar alternativas de tratamiento recomendadas | *"d) Treat risks. 1) Identify recommended alternatives for risk treatment."* | **Se aplica** (De manera consolidada con c.4) | La identificación de alternativas de tratamiento se integra con la definición de estrategias realizada durante el análisis de riesgos, evitando duplicar actividades y permitiendo seleccionar acciones acordes con las restricciones y los recursos disponibles del proyecto. |
| d) tarea 2: Implementar las alternativas de tratamiento para las cuales los interesados determinen que se deben tomar acciones para hacer aceptable un riesgo | *"2) Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable."* | **No se aplica en este documento** | La implementación efectiva de los tratamientos supone la ejecución de acciones técnicas o de gestión que exceden el alcance de esta entrega, centrada en la planificación inicial. No obstante, los tratamientos seleccionados deberán considerarse en la estimación, el cronograma y el presupuesto del Paso 6. |
| d) tarea 3: Cuando los interesados acepten un riesgo que no cumpla su umbral, considerarlo de alta prioridad y monitorearlo continuamente | *"3) When the stakeholders accept a risk that does not meet its threshold, consider it a high priority and monitor it continually to determine if future risk treatment actions are necessary or if its priority has changed."* | **Se aplica parcialmente y de manera condicional** | En caso de que se decida aceptar justificadamente un riesgo que supere los umbrales establecidos, este deberá registrarse como prioritario y quedar sujeto a condiciones especiales de seguimiento. El monitoreo continuo se realizará durante la ejecución del proyecto. |
| d) tarea 4: Coordinar las acciones de gestión asociadas al tratamiento seleccionado | *"4) Once a risk treatment is selected, coordinate management action."* — NOTE: *"The Project Assessment and Control process can be applied."* | **Se aplica parcialmente** | Se establecen los responsables de los tratamientos y se identifican las acciones que deberán incorporarse en la planificación del proyecto. La coordinación y el control efectivo de estas acciones corresponden a la etapa de ejecución. |
| **e) Monitorear los riesgos** — tarea 1: Monitorear continuamente los riesgos y su contexto en busca de cambios, y evaluarlos cuando su estado cambie | *"e) Monitor risks. 1) Continually monitor risks and the risk management context for changes and evaluate the risks when their state has changed."* | **No se aplica en este documento** | El seguimiento continuo requiere observar la evolución del proyecto y los cambios en las condiciones bajo las cuales se identificaron los riesgos. En esta etapa se establecen los mecanismos de revisión como parte de la estrategia de gestión de riesgos, pero no se ejecuta su monitoreo continuo. |
| e) tarea 2: Utilizar medidas para comprobar la efectividad de los tratamientos | *"2) Implement and monitor measures to evaluate the effectiveness of risk treatments."* | **No se aplica en este documento** | Evaluar la efectividad de los tratamientos requiere que estos hayan sido implementados y que existan resultados observables sobre su desempeño. Las medidas de evaluación quedan previamente definidas mediante la tarea c.4. |
| e) tarea 3: Detectar continuamente nuevos riesgos y sus fuentes durante el ciclo de vida | *"3) Continually monitor for the emergence of new risks and sources throughout the life cycle."* | **No se aplica en este documento** | La aparición de nuevos riesgos depende de la evolución del proyecto y de los cambios en su contexto. Esta tarea corresponde a la gestión continua de riesgos durante el ciclo de vida, aunque su mecanismo de ejecución queda contemplado en la estrategia definida inicialmente. |

Para el literal d) tarea 3 sobre aceptacion de riesgos sobre umbrales por parte de los stakeholders refiere a la capacidad de un interesado con autoridad para tomar la decisión de correr un riesgo que no puede ser medido en el umbral establecido porque sea de otra naturaleza o sea muy alto, un comprador o inversionista puede estar de acuerdo en correr un riesgo más alto en caso de que lo considere pertienente y esos riesgos se deben aceptar pero recibir un seguimiento critico. Además para esta entrega esta aplicación condicional se limita a preparar el proceso para cuando se aplique, porque no hay relación o tratamiento con los interesados, pero vale la pena incluirlo en un flujo real. 
 
*Fuente: ISO/IEC/IEEE 12207:2017, cláusula 6.3.4, pp. 44–46.*

### 2.2 CMMI — Objetivo y prácticas genéricas

> **GG 2 Institucionalizar un proceso administrado.** Los objetivos y prácticas genéricas *"tienen que ver con el grado de institucionalización de los procesos (compromiso con la ejecución, capacidad para ejecutar, dirección de la ejecución, verificación de la ejecución)"* (Una Introducción a CMMI, p. 12). En el modelo: *GG 2 Institutionalize a Managed Process: "The process is institutionalized as a managed process."* (CMMI-DEV v1.3, p. 69).

| Práctica genérica | Texto de CMMI-DEV v1.3 | Qué exige | Cómo se cumple en el proyecto |
|---|---|---|---|
| **GP 2.2 Planificar el proceso** | *GP 2.2 Plan the Process: "Establish and maintain the plan for performing the process."* (p. 72) | Definir y mantener un plan para la ejecución del proceso | Se establece una estrategia de gestión de riesgos que define las actividades de identificación, análisis, evaluación, tratamiento y seguimiento, junto con los criterios y mecanismos necesarios para su ejecución. |
| **GP 2.3 Proveer Recursos** | *GP 2.3 Provide Resources: "Provide adequate resources for performing the process, developing the work products, and providing the services of the process."* (p. 76) | Disponer de los recursos necesarios para ejecutar el proceso | GitHub como sistema habilitante para documentar y mantener el registro de riesgos, tiempo de trabajo del equipo y los artefactos resultantes de los Pasos 2, 3 y 4 como insumos para la identificación y el análisis de riesgos. |
| **GP 2.4 Asignar responsabilidades** | *GP 2.4 Assign Responsibility: "Assign responsibility and authority for performing the process, developing the work products, and providing the services of the process."* (p. 82) | Designar responsables para la ejecución del proceso y el cumplimiento de sus resultados | Los responsables de la gestión de riesgos son caracterizados en la narrativa de implementación. Asimismo, se asignan responsables para los tratamientos y el seguimiento de los riesgos identificados. |
| **GP 2.6 Administrar la configuración** | *GP 2.6 Control Work Products: "Place selected work products of the process under appropriate levels of control."* (p. 88) | Controlar los productos de trabajo seleccionados mediante mecanismos de gestión de la configuración | La estrategia de gestión de riesgos y el registro de riesgos se mantienen bajo control de versiones mediante el historial de la wiki de GitHub y el historial y control de GitHub Issues, permitiendo conservar la trazabilidad de los cambios en su identificación, valoración y tratamiento. |
| **GP 2.7 Identificar e involucrar a los interesados** | *GP 2.7 Identify and Involve Relevant Stakeholders: "Identify and involve the relevant stakeholders of the process as planned."* (p. 93) | Determinar los interesados pertinentes y establecer su participación en el proceso | Se toman como referencia los interesados identificados en el Paso 2, considerando su relación con los riesgos y su posible afectación. El equipo participa en la identificación, evaluación y definición de tratamientos, mientras que el docente/monitor apoya la aclaración de dudas. |
| **GP 2.10 Revisar el estado con la alta gerencia** | *GP 2.10 Review Status with Higher Level Management: "Review the activities, status, and results of the process with higher level management and resolve issues."* (p. 114) | Revisar el estado, las actividades y los resultados del proceso con un nivel superior de decisión | El equipo presenta la estrategia de gestión de riesgos, los riesgos prioritarios, los criterios de aceptación y los tratamientos propuestos al docente/monitor (que, en el escenario de la licitación, cumple el rol de la alta gerencia/comité evaluador) antes de dar por consolidados los resultados del proceso e incorporarlos como insumo del Paso 6. |

*Prácticas genéricas no seleccionadas:* GP 2.1 (dado el alcance de la entrega, no se establecen políticas organizacionales de gestión de riesgos), GP 2.5 (no se han identificado necesidades específicas de capacitación para la ejecución del proceso que justifiquen la planificación de actividades de entrenamiento), GP 2.8 (el monitoreo y control del propio proceso de gestión de riesgos corresponde a etapas posteriores a la planificación inicial) y GP 2.9 (no se contempla un mecanismo formal de evaluación objetiva de la adherencia del proceso a los procedimientos y criterios establecidos; su incorporación dependerá de las necesidades de aseguramiento de la calidad del proyecto).

*Objetivo genérico no seleccionado:* GG 3 Institucionalizar un proceso definido (GP 3.1 y GP 3.2). Aunque Gestión de Riesgos (RSKM) es un área de proceso de nivel 3, el nivel de capacidad 3 implica que el proceso *"se ejecuta adaptando un proceso estándar de la organización"* (Sesión 19, CMMI). La empresa aún no cuenta con un proceso estándar de gestión de riesgos del cual adaptar el del proyecto, por lo que el proceso se institucionaliza como un proceso administrado (GG 2).

*Fuentes: CMMI Product Team (2010). CMMI for Development, Version 1.3 (CMU/SEI-2010-TR-033). Software Engineering Institute, Carnegie Mellon University. https://doi.org/10.1184/R1/6572342.v1 — Una Introducción a CMMI (Axentia), p. 12 — Espinosa, A. Sesión 19: CMMI, Calidad de Software, Universidad Nacional de Colombia, sede Medellín.*

### 2.3 CMMI — Área de proceso Gestión de Riesgos (RSKM)

> *"Esta área es una evolución de las prácticas básicas de manejo de riesgo incluidas en Planificación del Proyecto (PP) y Monitoreo y Control del Proyecto (PMC) pertenecientes al nivel 2. Aquí se plantea un enfoque sistemático para planear, anticipar y mitigar riesgos para proactivamente minimizar su impacto en el proyecto."* (Una Introducción a CMMI, p. 33)

Esta área de proceso busca identificar problemas potenciales antes de que ocurran, de manera que puedan planificarse acciones de tratamiento que reduzcan sus efectos adversos sobre los objetivos del proyecto. Toma como referencia los requisitos administrados en el Paso 2, los procesos caracterizados en el Paso 3 y los resultados de la planificación del Paso 4. Se seleccionan sus tres objetivos específicos, acotando la aplicación del tercero al alcance de la planificación inicial del proyecto:

| Objetivo / práctica (texto de CMMI) | Aplicación |
|---|---|
| **SG 1 Preparar la Gestión del Riesgo** — *"Se establece y mantiene una estrategia para identificar, analizar y mitigar riesgos."* | Aplica |
| SP 1.1 Determinar Fuentes y Categorías de Riesgo | Aplica: se establecen las fuentes y categorías de riesgos a partir de los requisitos, los procesos del ciclo de vida, los objetivos, las restricciones y las características particulares del proyecto. |
| SP 1.2 Definir Parámetros de Riesgo | Aplica: se establecen las escalas de probabilidad e impacto, los criterios de priorización y los umbrales de aceptación que servirán como referencia para la evaluación de los riesgos. |
| SP 1.3 Establecer una Estrategia para la Gestión del Riesgo | Aplica: se consolida con la actividad equivalente de ISO/IEC/IEEE 12207:2017, estableciendo los mecanismos, criterios y responsabilidades para la gestión de riesgos durante el ciclo de vida del proyecto. |
| **SG 2 Identificar y Analizar Riesgos** — *"Los riesgos son identificados y analizados para determinar su importancia relativa."* | Aplica |
| SP 2.1 Identificar Riesgos | Aplica: se identifican y documentan sistemáticamente las situaciones de incertidumbre que puedan comprometer el cumplimiento de los requisitos y los objetivos del proyecto, materializándose en el registro de riesgos. |
| SP 2.2 Evaluar, Categorizar y Priorizar Riesgos | Aplica: los riesgos identificados se clasifican y valoran según los parámetros previamente establecidos, determinando su prioridad y la necesidad de tratamiento. Esta práctica se consolida con las tareas correspondientes de las actividades b) y c) de la ISO. |
| **SG 3 Mitigar Riesgos** — *"Los riesgos son manejados y mitigados para reducir su impacto negativo en los objetivos."* | Aplica parcialmente |
| SP 3.1 Desarrollar Planes de Mitigación de Riesgo | Aplica: se definen las acciones de mitigación y, cuando corresponda, los planes de contingencia, sus responsables y las condiciones que determinarán su implementación. Las acciones que requieran recursos, tiempo o esfuerzo deberán considerarse en la estimación, el cronograma y el presupuesto del Paso 6. |
| SP 3.2 Implementar Planes de Mitigación de Riesgo | **No se aplica en este documento**: la implementación efectiva de los planes de mitigación y el seguimiento continuo de los riesgos corresponden a la ejecución del proyecto, la cual excede el alcance de esta entrega. No obstante, los mecanismos para su implementación y seguimiento quedan establecidos en la estrategia de gestión de riesgos. |

**Delimitación del análisis de riesgos.** Para el alcance de esta entrega, la gestión de riesgos se concentra en las situaciones de incertidumbre que puedan generar efectos negativos sobre los objetivos del proyecto, con base en los objetivos principales del área de RSKM, por lo que el análisis y la evaluación de oportunidades (riesgos positivos) que contempla la ISO/IEC/IEEE 12207:2017 no se aplican y quedan fuera del alcance.

Fuente: Una Introducción a CMMI (Axentia), pp. 12 y 33.


## 3. Narrativa de implementación: cómo se lleva a cabo el proceso

### 3.1 Institucionalización: un proceso planificado, con recursos y responsables
 
Con la línea base de requisitos del Paso 2, el mapa de procesos del Paso 3 y la planificación del Paso 4 establecidos, el equipo de EmergAlert abordó la gestión de riesgos como un proceso administrado (**GG 2 Institucionalizar un proceso administrado**), caracterizado en el mapa de procesos como **A04 — Gestión de riesgos**. **Jerónimo Rúa Herrera** redactó en esta página el plan del proceso, con sus etapas —planificar, identificar, analizar, planificar la respuesta y monitorear—, su orden y el criterio de salida: un Registro de Riesgos valorado, con tratamientos y responsables definidos, revisado por el equipo (**GP 2.2 Planificar el proceso**). Como recursos, el equipo declaró el repositorio de GitHub, el formulario de issue *Riesgo*, la vista "Registro de Riesgos" del Project, los artefactos de los Pasos 1 a 4 como insumo y las sesiones de trabajo del equipo (**GP 2.3 Proveer Recursos**).
 
Las responsabilidades se repartieron así (**GP 2.4 Asignar responsabilidades**): **Jerónimo Rúa Herrera** coordinó el proceso, definió la estrategia y los parámetros y consolidó el registro; cada integrante del equipo identificó y valoró los riesgos de las categorías más cercanas a su trabajo, y quedó como responsable de vigilar su disparador y ejecutar su respuesta, asignado como *Assignee* del issue correspondiente. Los interesados de referencia siguieron siendo los identificados en [[02b-Actores]], de modo que no fue necesario volver a identificarlos (**GP 2.7 Identificar e involucrar a los interesados**).
 
### 3.2 Declarar qué partes de las normas se aplican
 
Antes de producir cualquier artefacto, el equipo dejó por escrito el alcance del proceso en esta entrega, conforme a la sección 2. De ISO/IEC/IEEE 12207:2017, el paso ejecuta las actividades de **planificar la gestión de riesgos (a)**, **gestionar el perfil de riesgos (b)** y **analizar los riesgos (c)**; aplica de forma acotada la actividad de **tratar los riesgos (d)**, limitada a planificar las respuestas; y difiere a la ejecución del proyecto la actividad de **monitorear los riesgos (e)** y la implementación de los tratamientos (d.2). Del CMMI, sigue el objetivo genérico GG 2 con las prácticas GP 2.2, 2.3, 2.4, 2.6, 2.7 y 2.10, y los tres objetivos específicos del área de Gestión de Riesgos (RSKM), con SG 3 limitado a la práctica SP 3.1. Quedaron fuera, de forma explícita, el análisis de oportunidades y el objetivo genérico GG 3, por las razones expuestas en la sección 2.
 
### 3.3 Estrategia y contexto de la gestión de riesgos
 
Con el alcance declarado, el equipo ejecutó la tarea 1 de la actividad a) (**definir la estrategia de gestión de riesgos**), apoyado en **CMMI SP 1.3 Establecer una Estrategia para la Gestión del Riesgo**. Acordó que cada riesgo se registraría como un issue `[RSG-XX]` con la etiqueta `riesgo`, mediante el formulario del repositorio, redactado en formato condición–consecuencia: *"Dado que [condición], existe la posibilidad de que [consecuencia]"*. Cada riesgo indicaría su categoría, su tipo —riesgo del proyecto, del producto o del negocio— y su origen en los artefactos del proyecto; se valoraría con los parámetros de 3.4 y recibiría una estrategia de respuesta y un plan de acción con disparador, frecuencia de revisión y medida de efectividad.
 
Luego ejecutó la tarea 2 de la actividad a) (**definir y registrar el contexto del proceso de gestión de riesgos**), apoyado en **CMMI SP 1.1 Determinar Fuentes y Categorías de Riesgo**. El contexto no se generó de nuevo, sino que se consolidó por referencia: los objetivos y restricciones de [[04b-Declaracion-Alcance]], las necesidades y requisitos de [[02c-Necesidades-Negocio]], [[02d-Necesidades-Interesados]], [[02e-Requisitos-Interfaz]] y de los issues de requisitos, los procesos de [[03a-Mapa-Procesos-Caracterizacion]] y las etapas y desventajas declaradas en [[04c-Modelo-Ciclo-Vida]]. A partir de él se establecieron cinco categorías de riesgo, cada una con su fuente:
 
| Categoría | Fuente en el proyecto | Riesgos |
|---|---|---|
| Técnico | Requisito de disponibilidad (99,9 %), Requisito de Mantenibilidad (<24 horas) rendimiento (menos de 2 s) y escalabilidad (01); restricción tecnológica Android e iOS (04b); arquitectura inicial (04c); criterio de emergencia cercana (01) | #46, #47, #58, #59, #61 |
| Dependencias externas | Restricción "Dependencia de fuentes externas" (04b); interfaces con el SGC, el IDEAM y el servicio de notificaciones (02e) | #48, #51 |
| Seguridad y protección de datos | Requisitos de calidad de seguridad y protección de datos (01); Ley 1581 de 2012 (04b) | #53, #54 |
| Gestión del proyecto | Restricciones temporal y económica (04b); incrementos y coordinación del equipo (04c) | #49, #55, #57, #60 |
| Uso y adopción | Permisos del dispositivo (04b); reportes ciudadanos (01); usabilidad y accesibilidad (01) | #50, #52, #56 |
 
### 3.4 Parámetros, matriz de probabilidad e impacto y umbral de aceptación
 
Para que un impacto "alto" significara lo mismo para todos los integrantes, el equipo ejecutó la tarea 1 de la actividad b) (**definir y registrar los umbrales de riesgo y las condiciones bajo las cuales se puede aceptar un nivel de riesgo**), apoyado en **CMMI SP 1.2 Definir Parámetros de Riesgo**. Adoptó las escalas del formulario de riesgo y les asignó valores: probabilidad **Baja (1), Media (2) o Alta (3)** e impacto **Bajo (1), Medio (2) o Alto (3)**. El nivel de cada riesgo se calcula como probabilidad × impacto y se ubica en la matriz de probabilidad e impacto:
 
| Probabilidad \ Impacto | Bajo (1) | Medio (2) | Alto (3) |
|---|---|---|---|
| **Alta (3)** | 3 · Medio | 6 · Alto | 9 · Alto |
| **Media (2)** | 2 · Bajo | 4 · Medio | 6 · Alto |
| **Baja (1)** | 1 · Bajo | 2 · Bajo | 3 · Medio |
 
| Nivel | Valor | Condición de aceptación | Revisión |
|---|---|---|---|
| Bajo | 1 a 2 | Se acepta y se monitorea | Al cierre de cada incremento |
| Medio | 3 a 4 | Supera el umbral: requiere estrategia, plan de acción y medida | Al cierre de cada incremento |
| Alto | 6 a 9 | Supera el umbral: requiere estrategia, plan de acción y medida | Cada quince días, en el seguimiento del proyecto (A02), y al cierre de cada incremento |
 
### 3.5 Identificación, análisis y perfil de riesgos
 
Con las categorías y los parámetros definidos, el equipo ejecutó la tarea 1 de la actividad c) (identificar los riesgos en las categorías descritas en el contexto), con apoyo de CMMI SP 2.1 Identificar Riesgos. Para ello, revisó los requisitos, las interfaces, las restricciones, la EDT y el modelo de ciclo de vida, y vinculó cada riesgo con su fuente. El riesgo de incumplir la disponibilidad del 99,9 % (#46) se deriva de N-14 y NI-24 y se evalúa según el tiempo en que el servicio permanece operativo y accesible. Por separado, el riesgo asociado a la mantenibilidad se deriva del RNF-06 (#44) y consiste en no resolver una incidencia atribuible a un defecto del software en menos de 24 horas, desde su registro hasta la verificación de la corrección. Un defecto puede presentarse mientras el servicio sigue operativo, por lo que su tiempo de resolución no se contabiliza como tiempo de indisponibilidad. La indisponibilidad o el cambio de formato de los datos del SGC o del IDEAM (#48) se deriva de la dependencia de fuentes externas, y la ausencia de un integrante o la falta de coordinación (#60), de la «necesidad de coordinación continua» identificada en el modelo de ciclo de vida.
 
A continuación ejecutó las tareas 2 y 3 de la actividad c) (**estimar la probabilidad de ocurrencia y las consecuencias de cada riesgo** y **evaluar cada riesgo contra su umbral**), apoyado en **CMMI SP 2.2 Evaluar, Categorizar y Priorizar Riesgos**. Para cada riesgo se estimaron la probabilidad y el impacto, se identificó si su consecuencia es técnica, de cronograma, de costo o de calidad, y se contrastó el nivel resultante con el umbral de 3.4. Los 16 riesgos superan el umbral: siete quedan en nivel Alto (#46, #47, #48, #50, #52, #58 y #61) y nueve en nivel Medio. La matriz ordena, pero no decide: riesgos de probabilidad baja e impacto alto, como el incumplimiento de la Ley 1581 (#53) o el acceso no autorizado (#54), recibieron la misma atención por la gravedad de su consecuencia.
 
Con ello quedó cumplida la tarea 2 de la actividad b) (**establecer y mantener un perfil de riesgos**): el Registro de Riesgos, consolidado en la vista "Registro de Riesgos" del Project, reúne para cada riesgo su contexto, probabilidad, consecuencias, nivel, prioridad, tratamiento y estado.
 
### 3.6 Planificación de la respuesta
 
Para cada riesgo que superó el umbral, el equipo ejecutó la tarea 4 de la actividad c) (**definir y registrar estrategias de tratamiento recomendadas y medidas**), consolidada con la tarea 1 de la actividad d) (**identificar alternativas recomendadas de tratamiento**) y apoyada en **CMMI SP 3.1 Desarrollar Planes de Mitigación de Riesgo**. Cada riesgo recibió una estrategia —evitar, transferir, mitigar o aceptar—, un plan preventivo, un plan de contingencia, el **disparador** que activa la contingencia y una medida para comprobar la efectividad del tratamiento. Por ejemplo, para el retraso en la integración con las fuentes oficiales (#49) se planificó una prueba de concepto en el mes 1, y su disparador es que esa prueba no esté completa al cierre del mes; para los cambios de alcance (#55), el disparador es una desviación del cronograma superior al 15 % al cierre de un incremento.
 
La falla del servicio de notificaciones push (#51) se acepta aunque supera el umbral, porque el equipo no puede actuar sobre la disponibilidad del servicio externo; por eso se registró como prioritaria y bajo seguimiento, conforme a la tarea 3 de la actividad d) (**considerar de alta prioridad y monitorear continuamente un riesgo aceptado que no cumple su umbral**). Finalmente, conforme a la tarea 4 de la actividad d) (**coordinar la acción de gestión una vez seleccionado el tratamiento**), cada riesgo quedó con su responsable y las acciones que requieren tiempo, recursos o costo se trasladaron como insumo a la estimación, el cronograma y el presupuesto del Paso 6, cuyo seguimiento se apoya en el proceso A02 — Evaluación y control del proyecto. La implementación de los tratamientos (d.2; **SP 3.2**) queda para la ejecución del proyecto.
 
### 3.7 Comunicación, revisión con la alta gerencia y línea base
 
El equipo definió que el perfil de riesgos se revisará con la frecuencia de 3.4 y se comunicará al equipo en cada revisión de seguimiento y al adquiriente en cada hito del proyecto, con lo que se planifica la tarea 3 de la actividad b) (**proporcionar periódicamente el perfil de riesgos pertinente a los interesados**). El monitoreo continuo de los disparadores, la evaluación de la efectividad de los tratamientos con sus medidas y la detección de nuevos riesgos (actividad e) se realizarán durante la ejecución, actualizando el registro cada vez que cambie el estado de un riesgo.
 
Antes de dar por cerrado el paso, el equipo aplicará **GP 2.10 Revisar el estado con la alta gerencia**: presentará la estrategia, los riesgos prioritarios, el umbral y los tratamientos al docente/monitor, que en el escenario de la licitación representa al comité evaluador ante el que la consultora debe responder, e incorporará los ajustes que surjan. Con ellos, el Registro de Riesgos queda como la línea base de riesgos del proyecto, lo que cumple **GP 2.6 Administrar la configuración**: cualquier cambio posterior en un riesgo debe quedar registrado en el historial del issue y justificado, no simplemente sobrescrito.
 
### 3.8 Resultado
 
Al terminar, el equipo había ejecutado íntegramente las actividades a) y c) y las tareas 1 y 2 de la actividad b) —estrategia, contexto con cinco categorías, matriz de probabilidad e impacto con su umbral y un Registro de Riesgos de 16 riesgos (#46 a #61)—, había planificado la comunicación del perfil (b.3) y las respuestas a los riesgos (d.1, d.3 y d.4), y había dejado explícitamente pospuestas a la ejecución del proyecto la implementación de los tratamientos (d.2) y el monitoreo (actividad e). Cada riesgo cuenta con causa, efecto, responsable, análisis cualitativo, estrategia de respuesta, plan de acción, disparador y medida. Esta línea base deja preparado el terreno para que el Paso 6 estime el esfuerzo y el costo de las respuestas y defina la reserva de contingencia, y para que el Paso 8 la consolide, sin necesidad de reescribirla, en la sección de gestión de riesgos del PMP que exige ISO/IEC/IEEE 16326.
 
Fuentes: ISO/IEC/IEEE 12207:2017, cláusula 6.3.4; CMMI for Development, Version 1.3 (CMU/SEI-2010-TR-033); Una Introducción a CMMI (Axentia); Espinosa, A. Gestión de Riesgos y Sesión 06: Proceso Plan Proyecto, Calidad de Software, Universidad Nacional de Colombia, sede Medellín.

---

> El Registro de Riesgos completo (causa, efecto, responsable, análisis
> cualitativo, estrategia, plan de acción) se lleva como **Issues** con
> label `riesgo` — ver vista "Registro de Riesgos" en el Project.
