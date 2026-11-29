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
| **a) Planificar la gestión de riesgos** — tarea 1: Definir la estrategia de gestión de riesgos | *"a) Plan risk management. 1) Define the risk management strategy."* — NOTE: *"This includes the risk management process of supply chain suppliers and describes how risks from suppliers will be raised to the next level(s) for incorporation in the project risk process."* | **Se aplica** | Es necesario definir cómo se identificarán, analizarán, priorizarán, tratarán y monitorearán los riesgos del proyecto, estableciendo un mecanismo común de gestión que evite decisiones improvisadas o criterios inconsistentes entre los integrantes del equipo. |
| a) tarea 2: Definir y registrar el contexto del proceso de gestión de riesgos | *"2) Define and record the context of the Risk Management process."* — NOTE 1: *"This includes a description of stakeholders' perspectives, risk categories, and a description (perhaps by reference) of the technical and managerial objectives, assumptions and constraints."* | **Se aplica** (A modo de consolidado) | Los objetivos, restricciones, requisitos, interesados y procesos definidos en los pasos anteriores permiten delimitar el contexto sobre el cual se realizará la identificación de riesgos. No es necesario generar nuevamente esta información, sino consolidarla y establecer las categorías de riesgos pertinentes para el proyecto. |
| **b) Gestionar el perfil de riesgos** — tarea 1: Definir y registrar los umbrales de riesgo y las condiciones bajo las cuales se puede aceptar un nivel de riesgo | *"b) Manage the risk profile. 1) Define and record the risk thresholds and conditions under which a level of risk may be accepted."* | **Se aplica** | Es necesario determinar bajo qué condiciones un riesgo puede considerarse aceptable y cuándo requiere tratamiento, evitando que esta decisión dependa exclusivamente de apreciaciones subjetivas de los integrantes del equipo. |
| b) tarea 2: Establecer y mantener un perfil de riesgos | *"2) Establish and maintain a risk profile."* — NOTE: *"The risk profile records: the risk management context; a record of each risk's state including its likelihood of occurrence, consequences, and risk thresholds; the priority of each risk based on risk criteria supplied by the stakeholders; and the risk action requests along with the status of their treatment."* | **Se aplica** | Consolidar los riesgos identificados en un registro que incluya su probabilidad, impacto, prioridad, tratamiento y estado permite disponer de una visión integral de las incertidumbres del proyecto y facilita su trazabilidad durante el ciclo de vida. |
| b) tarea 3: Proporcionar periódicamente el perfil de riesgos pertinente a los interesados, según sus necesidades | *"3) Periodically provide the relevant risk profile to stakeholders based upon their needs."* | **Se aplica parcialmente** | Se establece el mecanismo mediante el cual se comunicará el estado de los riesgos a los interesados pertinentes, según sus necesidades de información. La comunicación periódica se efectuará durante la ejecución del proyecto, por lo que en esta etapa únicamente se define su planificación. |
| **c) Analizar los riesgos** — tarea 1: Identificar riesgos según las categorías establecidas | *"c) Analyze risks. 1) Identify risks in the categories described in the risk management context."* | **Se aplica** | Identificar sistemáticamente los riesgos a partir de los requisitos, los procesos, los objetivos, las restricciones, la EDT y el modelo de ciclo de vida permite anticipar situaciones que puedan comprometer el éxito del proyecto, en lugar de limitarse a reaccionar cuando estas se materialicen. |
| c) tarea 2: Estimar la probabilidad y las consecuencias de cada riesgo | *"2) Estimate the likelihood of occurrence and consequences of each identified risk."* — NOTE: *"Consequences of a risk typically involve technical, schedule, cost, or quality impacts."* | **Se aplica** | Estimar la posibilidad de ocurrencia y las consecuencias de cada riesgo permite dimensionar su relevancia frente al cumplimiento de los requisitos, la calidad del producto y los objetivos de costo, tiempo y desempeño del proyecto. |
| c) tarea 3: Evaluar los riesgos respecto a los umbrales definidos | *"3) Evaluate each risk against its risk thresholds."* | **Se aplica** | Contrastar los resultados del análisis con los criterios de aceptación previamente establecidos permite determinar cuáles riesgos pueden aceptarse y cuáles requieren atención, orientando los recursos disponibles hacia aquellos que representan una mayor amenaza para el proyecto. |
| c) tarea 4: Para cada riesgo que no cumpla su umbral, definir y registrar estrategias de tratamiento recomendadas y medidas | *"4) For each risk that does not meet its risk threshold, define and record recommended treatment strategies and measures."* — NOTE: *"Risk treatment strategies include, but are not limited to, eliminating the risk, reducing its likelihood of occurrence or severity of consequence, or accepting the risk."* | **Se aplica** | Es necesario establecer anticipadamente las acciones que permitan evitar, reducir o gestionar los riesgos considerados no aceptables, así como las medidas que posteriormente permitirán evaluar la efectividad de dichas acciones. |
| **d) Tratar los riesgos** — tarea 1: Identificar alternativas de tratamiento recomendadas | *"d) Treat risks. 1) Identify recommended alternatives for risk treatment."* | **Se aplica** (De manera consolidada con c.4) | La identificación de alternativas de tratamiento se integra con la definición de estrategias realizada durante el análisis de riesgos, evitando duplicar actividades y permitiendo seleccionar acciones acordes con las restricciones y los recursos disponibles del proyecto. |
| d) tarea 2: Implementar las alternativas de tratamiento para las cuales los interesados determinen que se deben tomar acciones para hacer aceptable un riesgo | *"2) Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable."* | **No se aplica en este documento** | La implementación efectiva de los tratamientos supone la ejecución de acciones técnicas o de gestión que exceden el alcance de esta entrega, centrada en la planificación inicial. No obstante, los tratamientos seleccionados deberán considerarse en la estimación, el cronograma y el presupuesto del Paso 6. |
| d) tarea 3: Cuando los interesados acepten un riesgo que no cumpla su umbral, considerarlo de alta prioridad y monitorearlo continuamente | *"3) When the stakeholders accept a risk that does not meet its threshold, consider it a high priority and monitor it continually to determine if future risk treatment actions are necessary or if its priority has changed."* | **Se aplica parcialmente y de manera condicional** | En caso de que se decida aceptar justificadamente un riesgo que supere los umbrales establecidos, este deberá registrarse como prioritario y quedar sujeto a condiciones especiales de seguimiento. El monitoreo continuo se realizará durante la ejecución del proyecto. |
| d) tarea 4: Coordinar las acciones de gestión asociadas al tratamiento seleccionado | *"4) Once a risk treatment is selected, coordinate management action."* — NOTE: *"The Project Assessment and Control process can be applied."* | **Se aplica parcialmente** | Se establecen los responsables de los tratamientos y se identifican las acciones que deberán incorporarse en la planificación del proyecto. La coordinación y el control efectivo de estas acciones corresponden a la etapa de ejecución. |
| **e) Monitorear los riesgos** — tarea 1: Monitorear continuamente los riesgos y su contexto en busca de cambios, y evaluarlos cuando su estado cambie | *"e) Monitor risks. 1) Continually monitor risks and the risk management context for changes and evaluate the risks when their state has changed."* | **No se aplica en este documento** | El seguimiento continuo requiere observar la evolución del proyecto y los cambios en las condiciones bajo las cuales se identificaron los riesgos. En esta etapa se establecen los mecanismos de revisión como parte de la estrategia de gestión de riesgos, pero no se ejecuta su monitoreo continuo. |
| e) tarea 2: Utilizar medidas para comprobar la efectividad de los tratamientos | *"2) Implement and monitor measures to evaluate the effectiveness of risk treatments."* | **No se aplica en este documento** | Evaluar la efectividad de los tratamientos requiere que estos hayan sido implementados y que existan resultados observables sobre su desempeño. Las medidas de evaluación quedan previamente definidas mediante la tarea c.4. |
| e) tarea 3: Detectar continuamente nuevos riesgos y sus fuentes durante el ciclo de vida | *"3) Continually monitor for the emergence of new risks and sources throughout the life cycle."* | **No se aplica en este documento** | La aparición de nuevos riesgos depende de la evolución del proyecto y de los cambios en su contexto. Esta tarea corresponde a la gestión continua de riesgos durante el ciclo de vida, aunque su mecanismo de ejecución queda contemplado en la estrategia definida inicialmente. |
 
*Fuente: ISO/IEC/IEEE 12207:2017, cláusula 6.3.4, pp. 44–46.*

### 2.2 CMMI — Objetivo y prácticas genéricas

| Práctica genérica | Qué exige | Cómo se cumple en el proyecto |
|---|---|---|
| **GP 2.2 Planificar el proceso** | Definir y mantener un plan para la ejecución del proceso | Se establece una estrategia de gestión de riesgos que define las actividades de identificación, análisis, evaluación, tratamiento y seguimiento, junto con los criterios y mecanismos necesarios para su ejecución. |
| **GP 2.3 Proveer recursos** | Disponer de los recursos necesarios para ejecutar el proceso | GitHub como sistema habilitante para documentar y mantener el registro de riesgos, tiempo de trabajo del equipo y los artefactos resultantes de los Pasos 2, 3 y 4 como insumos para la identificación y el análisis de riesgos. |
| **GP 2.4 Asignar responsabilidades** | Designar responsables para la ejecución del proceso y el cumplimiento de sus resultados | Los responsables de la gestión de riesgos son caracterizados en la narrativa de implementación. Asimismo, se asignan responsables para los tratamientos y el seguimiento de los riesgos identificados. |
| **GP 2.6 Administrar la configuración** | Controlar los productos de trabajo seleccionados mediante mecanismos de gestión de la configuración | La estrategia de gestión de riesgos y el registro de riesgos se mantienen bajo control de versiones mediante el historial de la wiki de GitHub y el historial y control de GitHub Issues, permitiendo conservar la trazabilidad de los cambios en su identificación, valoración y tratamiento. |
| **GP 2.7 Identificar e involucrar a los interesados** | Determinar los interesados pertinentes y establecer su participación en el proceso | Se toman como referencia los interesados identificados en el Paso 2, considerando su relación con los riesgos y su posible afectación. El equipo participa en la identificación, evaluación y definición de tratamientos, mientras que el docente/monitor(/IA) apoya la aclaración de dudas. |
| **GP 2.10 Revisar el estado con la alta gerencia** | Revisar el estado, las actividades y los resultados del proceso con un nivel superior de decisión | El equipo presenta la estrategia de gestión de riesgos, los riesgos prioritarios, los criterios de aceptación y los tratamientos propuestos al docente/monitor (que, en el escenario de la licitación, cumple el rol de la alta gerencia/comité evaluador) antes de dar por consolidados los resultados del proceso e incorporarlos como insumo del Paso 6. |

*Prácticas genéricas no seleccionadas:* GP 2.1 (dado el alcance de la entrega, no se establecen políticas organizacionales de gestión de riesgos), GP 2.5 (no se han identificado necesidades específicas de capacitación para la ejecución del proceso que justifiquen la planificación de actividades de entrenamiento), GP 2.8 (el monitoreo y control del propio proceso de gestión de riesgos corresponde a etapas posteriores a la planificación inicial) y GP 2.9 (no se contempla un mecanismo formal de evaluación objetiva de la adherencia del proceso a los procedimientos y criterios establecidos; su incorporación dependerá de las necesidades de aseguramiento de la calidad del proyecto).

### 2.3 CMMI — Área de proceso Gestión de Riesgos (RSKM)

Esta área de proceso busca identificar problemas potenciales antes de que ocurran, de manera que puedan planificarse acciones de tratamiento que reduzcan sus efectos adversos sobre los objetivos del proyecto. Toma como referencia los requisitos administrados en el Paso 2, los procesos caracterizados en el Paso 3 y los resultados de la planificación del Paso 4. Se seleccionan sus tres objetivos específicos, acotando la aplicación del tercero al alcance de la planificación inicial del proyecto:

| Objetivo / práctica | Aplicación |
|---|---|
| **SG 1 Preparar la gestión de riesgos** | Aplica |
| SP 1.1 Determinar las fuentes y categorías de riesgos | Aplica: se establecen las fuentes y categorías de riesgos a partir de los requisitos, los procesos del ciclo de vida, los objetivos, las restricciones y las características particulares del proyecto. |
| SP 1.2 Definir los parámetros de riesgos | Aplica: se establecen las escalas de probabilidad e impacto, los criterios de priorización y los umbrales de aceptación que servirán como referencia para la evaluación de los riesgos. |
| SP 1.3 Establecer una estrategia de gestión de riesgos | Aplica: se consolida con la actividad equivalente de ISO/IEC/IEEE 12207:2017, estableciendo los mecanismos, criterios y responsabilidades para la gestión de riesgos durante el ciclo de vida del proyecto. |
| **SG 2 Identificar y analizar los riesgos** | Aplica |
| SP 2.1 Identificar los riesgos | Aplica: se identifican y documentan sistemáticamente las situaciones de incertidumbre que puedan comprometer el cumplimiento de los requisitos y los objetivos del proyecto, materializándose en el registro de riesgos. |
| SP 2.2 Evaluar, categorizar y priorizar los riesgos | Aplica: los riesgos identificados se clasifican y valoran según los parámetros previamente establecidos, determinando su prioridad y la necesidad de tratamiento. Esta práctica se consolida con las tareas correspondientes de las actividades b) y c) de la ISO. |
| **SG 3 Mitigar los riesgos** | Aplica parcialmente |
| SP 3.1 Desarrollar planes de mitigación de riesgos | Aplica: se definen las acciones de mitigación y, cuando corresponda, los planes de contingencia, sus responsables y las condiciones que determinarán su implementación. Las acciones que requieran recursos, tiempo o esfuerzo deberán considerarse en la estimación, el cronograma y el presupuesto del Paso 6. |
| SP 3.2 Implementar los planes de mitigación de riesgos | **No se aplica en este documento**: la implementación efectiva de los planes de mitigación y el seguimiento continuo de los riesgos corresponden a la ejecución del proyecto, la cual excede el alcance de esta entrega. No obstante, los mecanismos para su implementación y seguimiento quedan establecidos en la estrategia de gestión de riesgos. |

**Delimitación del análisis de riesgos.** Para el alcance de esta entrega, la gestión de riesgos se concentra en las situaciones de incertidumbre que puedan generar efectos negativos sobre los objetivos del proyecto, con base en los objetivos principales del area de RSKM, por lo que el analisis y evaluacion de riesgos oportunistas que se propone en la ISO 12207:2017 no se aplican y quedan fuera del alcance.

---

## 3. Narrativa de implementación: cómo se lleva a cabo el proceso

> **Caso ilustrativo.** Continúa el caso de *Consultora Nova* (Ana, Bruno, Carla, Diego y Elena) y la **Clínica Veterinaria Huellitas**, ya con la línea base de requisitos del Paso 2 aprobada. Entre paréntesis se indica la cláusula que respalda cada decisión.

### 3.1 Institucionalización: un proceso planificado, con recursos y responsables

Con los requisitos ya aprobados, Nova abrió una nueva etapa del mismo proceso administrado (**GG 2 Institucionalizar un proceso administrado**). Ana volvió a redactar en la wiki un plan breve —esta vez para la planificación del proyecto— con sus pasos, su orden y el criterio de salida: objetivos y restricciones, una declaración de alcance, una EDT y un modelo de ciclo de vida aprobados (**GP 2.2 Planificar el proceso**). Como recursos, el equipo declaró el repositorio de GitHub, el mapa de procesos que Carla y Diego habían terminado en el Paso 3, y dos sesiones adicionales de trabajo (**GP 2.3 Proveer recursos**). Las responsabilidades se repartieron de nuevo: Elena tomó los objetivos, restricciones y el alcance, Bruno la EDT, y Ana y Carla el modelo de ciclo de vida, mientras Diego coordinaba la revisión final (**GP 2.4 Asignar responsabilidades**). Los interesados hipotéticos seguían siendo los mismos del Paso 2 (**GP 2.7**), así que no fue necesario volver a identificarlos.

### 3.2 Declarar qué procesos se aplicarán

Antes de producir cualquier artefacto, el equipo ejecutó explícitamente la tarea 5 de la actividad a) (**definir y mantener los procesos que se aplicarán en el proyecto**): dejó por escrito que, de la ISO 12207, este paso seguiría únicamente la actividad de definir el proyecto, y que las actividades de planificación de la gestión técnica y de activación del proyecto quedaban fuera, la primera porque se retomaría en el Paso 6 y la segunda porque no entraba en el alcance de la entrega. Del CMMI, declaró que seguiría el objetivo genérico GG 2 con las prácticas ya mencionadas, más las específicas de Planificación del Proyecto (PP) que se detallan más adelante. Esta declaración explícita, hecha por escrito, es justamente lo que distingue un *tailoring* razonado de una aplicación mecánica de la norma.

### 3.3 Objetivos y restricciones del proyecto

Con los procesos ya declarados, Elena ejecutó la tarea 1 de la actividad a) (**identificar los objetivos y las restricciones del proyecto**): como objetivo, que la clínica redujera las citas perdidas por llamadas no atendidas; como restricciones, que el proyecto debía completarse dentro del tiempo establecido y bajo las restricciones tecnológicas dados por el modelo verbal. Dejar esto establecido primero le dio al equipo un criterio explícito contra el cual contrastar cada decisión posterior de alcance, EDT y ciclo de vida, en lugar de apoyarse en supuestos implícitos que solo salieran a la luz más adelante.

### 3.4 Definir el proyecto: delimitar el alcance

Con los objetivos y restricciones declarados, Elena continuó con la tarea 2 de la actividad a) (**definir el alcance del proyecto tal como quedó establecido en el acuerdo**), apoyada en **CMMI SP 1.1 Estimar el alcance del proyecto**. Tomó la línea base de requisitos del Paso 2 y la tradujo en una declaración breve de qué entra y qué no entra en el proyecto. Por ejemplo, declaró que el alcance cubría la reserva de citas, el historial clínico y el envío de recordatorios, pero que quedaba fuera de alcance la facturación electrónica ante autoridades tributarias, mencionada tangencialmente en el enunciado (Normalmente, ese tipo de menciones en el enunciado, se podrían considerar como una posible extensión del modelo verbal, en este caso se omitió) pero sin requisitos que la respaldaran.

### 3.5 Definir el proyecto: construir la EDT/WBS

Con el alcance delimitado, Bruno ejecutó la tarea 4 de la actividad a) (**establecer una Estructura de Desglose del Trabajo basada en los productos entregables**), apoyado en **CMMI SP 1.2 Estimar atributos de las tareas y de los productos del proyecto**. Usando el alcance como entrada y los entregables exigidos por la rúbrica (PMP y contrato) como nivel más alto, descompuso el trabajo en paquetes manejables: por ejemplo, dentro del entregable "PMP", un paquete de trabajo para "Especificación de requisitos" y otro para "Cronograma y presupuesto". Bruno construyó el diagrama en la herramienta de su preferencia y lo incrustó como imagen en la página de alcance. No fue necesario aplicar métricas de tamaño de software: bastó con estimar, a nivel de cada paquete de trabajo, qué tan grande era relativo a los demás, para más adelante poder asignarle una actividad de cronograma en el Paso 6.

### 3.6 Definir el proyecto: seleccionar el modelo de ciclo de vida

Con el mapa de procesos del Paso 3 ya terminado, Ana y Carla ejecutaron la tarea 3 de la actividad a) (**definir y mantener un modelo de ciclo de vida compuesto por etapas**), apoyadas en **CMMI SP 1.3 Definir el ciclo de vida del proyecto**. Revisaron el orden y la relación entre los procesos clave que Diego había caracterizado (Requisitos, Diseño, Implementación y Testing) y, dado que el dominio de la clínica no exigía entregas incrementales al cliente, decidieron adoptar un modelo de cascada simple. Documentaron esa decisión en la wiki, explicando el orden de los procesos y por qué ese modelo se ajustaba mejor que uno iterativo al contexto de un proyecto académico de alcance acotado, con su respectivo diagrama.

### 3.7 Un marco preliminar de cronograma, recursos y costo

Con las cinco tareas de la actividad a) completas, el equipo dejó además un marco de referencia preliminar, sin entrar en el detalle que le correspondería a la actividad b) —pospuesta al Paso 6, como se declaró en 3.2—. Con **CMMI SP 1.4 Estimar esfuerzo y costo del proyecto** y **SP 2.1 Establecer el cronograma y el presupuesto del proyecto**, aplicados de forma preliminar, solo para verificar que la EDT y el modelo de ciclo de vida fueran razonables. Con **SP 2.4 Planificar recursos necesarios para el proyecto**, el equipo listó brevemente lo que necesitaría: los cinco integrantes, sus laptops y las herramientas ya declaradas como sistema habilitante — sin planificar adquisición de conocimientos ni participación de interesados, tareas que quedaron fuera de esta entrega (**SP 2.5 y SP 2.6**, no seleccionadas).

### 3.8 Revisión con la alta gerencia y cierre

Antes de dar por cerrado el paso, Nova aplicó **GP 2.10 Revisar el estado con la alta gerencia**: en una sesión breve, el equipo presentó el alcance, la EDT y el modelo de ciclo de vida al docente/monitor del curso (Recuerden que es simplemente un ejemplo, no es obligatorio), quien —en el escenario de la licitación— representa al comité evaluador ante el que la consultora debe responder. De esa revisión surgieron ajustes menores al alcance, que el equipo incorporó antes de continuar. Con los ajustes hechos, el alcance, la EDT y el modelo de ciclo de vida quedaron como la línea base del proyecto (*Scope Baseline*), lo que cumple **GP 2.6 Administrar la configuración**: cualquier cambio posterior a estos tres artefactos debe quedar registrado en el historial de la wiki y justificado explícitamente, no simplemente sobrescrito.

### 3.9 Resultado

Al terminar, Nova había ejecutado íntegramente las cinco tareas de la actividad a) (procesos declarados, objetivos y restricciones, alcance, EDT y modelo de ciclo de vida), dejando explícitamente pospuestas la actividad b) al Paso 6 y la actividad c) fuera del alcance de la entrega. Los tres artefactos centrales quedaron revisados con el docente/monitor y consolidados como línea base. El marco preliminar de cronograma, recursos y costo dejó además el terreno preparado para que el Paso 6 desarrolle en detalle la estimación, el cronograma y el presupuesto, y para que el Paso 8 consolide, ya sin necesidad de reescribirlos, estos mismos artefactos dentro del PMP (**CMMI SP 2.7**, aplicado en ese paso posterior).

---

> El Registro de Riesgos completo (causa, efecto, responsable, análisis
> cualitativo, estrategia, plan de acción) se lleva como **Issues** con
> label `riesgo` — ver vista "Registro de Riesgos" en el Project.
