# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

Para EmergAlert, la estimación del esfuerzo, el cronograma y el presupuesto constituyen la continuación de la planificación desarrollada en el Paso 4, donde se definieron los objetivos, las restricciones, el alcance, la EDT y el modelo de ciclo de vida del proyecto, dejando pospuesta la actividad de planificar su gestión.

El esfuerzo asociado a los requisitos funcionales se estima mediante el Análisis de Puntos de Función (FPA) y Planning Poker, mientras que los demás paquetes de trabajo de la EDT se estiman mediante una técnica ascendente (bottom-up). Los resultados se integran en un cronograma construido mediante PERT y CPM, representado mediante un diagrama de Gantt y gestionado en GitHub Projects.

El presupuesto considera los costos laborales, la infraestructura tecnológica, las licencias comerciales y las reservas de contingencia y de gestión. Su distribución temporal se representa mediante una Curva S, documentada en [06b-Presupuesto-Curva-S](06b-Presupuesto-Curva-S).

El tailoring de ISO/IEC/IEEE 12207:2017, proceso 6.3.1, y de CMMI-DEV v1.3, área de proceso PP, establece las actividades y prácticas seleccionadas, su profundidad de aplicación y las razones que justifican su adaptación al contexto de EmergAlert.

Este ejercicio fue liderado por Valentina Leon Beltran, dando continuidad a la distribución de responsabilidades establecida para los ejercicios de adaptación normativa de la entrega.

---

# Desarrollo del tailoring

## 1. Introducción

### 1.1 Propósito del documento

Este documento describe cómo se desarrolla, bajo criterios normativos, la planificación de la gestión del proyecto EmergAlert, correspondiente al Paso 6 de la Entrega 1.

Toma como insumos la declaración de alcance, la EDT y el modelo de ciclo de vida del Paso 4, el mapa de procesos del Paso 3 y el Registro de Riesgos del Paso 5.

Como resultado, se obtiene una estimación del esfuerzo, un cronograma con actividades, dependencias, recursos e hitos, y un presupuesto con sus respectivas reservas y distribución temporal. Estos productos constituyen la base para la consolidación del Plan para la Dirección del Proyecto (PMP) en el Paso 8 y para su posterior seguimiento mediante el proceso A02 — Evaluación y control del proyecto.

### 1.2 Documentos complementarios de esta sección

| Página / artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| [03a-Mapa-Procesos-Caracterizacion](03a-Mapa-Procesos-Caracterizacion) | Mapa de procesos y caracterización de A01, A02 y A04. | A01 proporciona el marco del proceso de planificación; A02 permite el seguimiento posterior y A04 aporta la gestión de riesgos. |
| [04a-Tailoring-Normativo-Planificacion-Proyecto](04a-Tailoring-Normativo-Planificacion-Proyecto) | Tailoring normativo del Paso 4. | Antecedente que deja pospuesta la actividad b) de ISO 6.3.1.3 y desarrolla preliminarmente prácticas del área PP de CMMI. |
| [04b-Declaracion-Alcance](04b-Declaracion-Alcance) | Objetivos, restricciones, alcance y EDT. | Insumo para identificar y estimar los paquetes de trabajo del proyecto. |
| [04c-Modelo-Ciclo-Vida](04c-Modelo-Ciclo-Vida) | Modelo iterativo e incremental. | Determina la organización de las etapas, incrementos e hitos del cronograma. |
| [05a-Intro-Gestion-Riesgos](05a-Intro-Gestion-Riesgos) e Issues #46 a #61 | Estrategia y Registro de Riesgos. | Insumo para considerar los tratamientos de riesgos y calcular la reserva de contingencia. |
| 06a-Intro-Estimacion | Tailoring y narrativa de implementación de la planificación de la gestión. | Documenta la selección normativa y su aplicación. |
| Excel consolidado del Paso 6 | FPA, Planning Poker, estimación del esfuerzo, cronograma, PERT, CPM, presupuesto, reservas y Curva S. | Consolida los cálculos, resultados y supuestos de planificación. |
| [GitHub Projects — Roadmap](https://github.com/orgs/Calidad-Software-UNAL-2026-2/projects/18/views/2) | Actividades, hitos, dependencias y representación temporal del proyecto. | Herramienta para organizar y dar seguimiento al cronograma. |
| [06b-Presupuesto-Curva-S](06b-Presupuesto-Curva-S) | Presupuesto consolidado, reservas, Curva S y síntesis de la planificación. | Presenta los resultados económicos y temporales del proceso. |

---

## 2. Uso y adaptación de las normas

### 2.1 ISO/IEC/IEEE 12207:2017 — Proceso 6.3.1 Planificación del Proyecto (Project Planning)

**Contexto que justifica la adaptación.** En el Paso 4 se desarrolló la actividad a) de la sección 6.3.1.3, correspondiente a la definición del proyecto, y se dejó pospuesta la actividad b), relacionada con la planificación de la gestión del proyecto y de la gestión técnica.

En este paso se desarrolla dicha actividad, traduciendo el alcance, la EDT, el modelo de ciclo de vida y el Registro de Riesgos en estimaciones de esfuerzo, un cronograma, una asignación de recursos y un presupuesto.

La planificación se realiza bajo un escenario empresarial simulado, con cinco trabajadores de dedicación exclusiva y una jornada de ocho horas diarias durante cinco días a la semana. Se consideran los recursos tecnológicos y servicios externos necesarios, aunque no se desarrolla un proceso formal de adquisición ni se activa la ejecución real del proyecto.

Este proceso se encuentra caracterizado como A01 — Planificación del proyecto en el mapa de procesos.

| Actividad y tarea de 6.3.1.3 | Texto de la norma (fragmento) | Decisión | Justificación |
|---|---|---|---|
| **a) Definir el proyecto — tareas 1 a 5** | "Define the project." (p. 39) | No se repite en este paso | Se desarrolló en el Paso 4. La declaración de alcance, la EDT, las restricciones y el modelo de ciclo de vida constituyen los insumos de la planificación. |
| **b) Planificar la gestión del proyecto y la gestión técnica — tarea 1: definir y mantener el cronograma** | "Define and maintain a project schedule..." (p. 39) | **Se aplica** | Los paquetes de trabajo de la EDT se organizan en 23 actividades con estimaciones de esfuerzo, recursos, duraciones y dependencias. Mediante PERT y CPM se obtiene una duración esperada de 100 días laborables, se determinan las holguras y se identifica la ruta crítica. El cronograma se representa mediante un Gantt y se gestiona en GitHub Projects. |
| **b) Tarea 2: definir los criterios de logro de las compuertas de etapa, las fechas de entrega y las dependencias externas** | "Define achievement criteria for the life cycle stage decision gates..." (p. 40) | **Se aplica parcialmente** | Se establecen seis hitos asociados a los entregables del modelo de ciclo de vida y sus semanas esperadas de finalización. Se consideran las dependencias externas relacionadas con el SGC, el IDEAM, la infraestructura en la nube y las notificaciones push. Los criterios generales de finalización se derivan del modelo de ciclo de vida, sin desarrollar en este paso procedimientos detallados de aprobación para cada compuerta ni establecer fechas calendario definitivas. |
| **b) Tarea 3: definir los costos y planificar un presupuesto** | "Define the costs and plan a budget." (p. 40) | **Se aplica** | Se estiman los costos laborales considerando salarios, aportes patronales, prestaciones sociales y vacaciones, además de los costos de infraestructura tecnológica, licencias y servicios externos. Se establece una reserva de contingencia mediante VME y una reserva de gestión del 10 % de la línea base. Los costos se distribuyen temporalmente mediante una Curva S. |
| **b) Tarea 4: definir roles, responsabilidades, rendición de cuentas y autoridades** | "Define roles, responsibilities, accountabilities, and authorities." (p. 40) | **Se aplica parcialmente** | Se asignan recursos humanos a las actividades del cronograma, considerando un equipo fijo de cinco integrantes con especialización parcial. La asignación permite verificar la capacidad disponible y la viabilidad del cronograma. No se desarrolla una estructura completa de autoridades, rendición de cuentas o responsabilidades organizacionales. |
| **b) Tarea 5: definir la infraestructura y los servicios requeridos** | "Define the infrastructure and services required." (p. 40) | **Se aplica** | Se identifican y presupuestan los recursos tecnológicos requeridos: entornos de desarrollo y piloto, servicios de Google Cloud, almacenamiento, notificaciones, geolocalización, licencias comerciales y dispositivos de prueba. Se establecen escenarios de demanda habitual, emergencia y emergencia extrema para orientar el dimensionamiento y las pruebas de escalabilidad. |
| **b) Tarea 6: planificar la adquisición de materiales y servicios externos** | "Plan the acquisition of materials and enabling systems and services..." (p. 40) | **Se aplica parcialmente** | Se identifican los servicios y licencias comerciales que requieren contratación, sus proveedores de referencia, costos, periodos de utilización y condiciones presupuestarias. No se desarrolla un procedimiento formal de solicitud de ofertas, evaluación de proveedores, negociación ni administración de contratos. |
| **b) Tarea 7: generar y comunicar un plan de gestión del proyecto y de gestión técnica, incluidas las revisiones** | "Generate and communicate a plan for project and technical management..." (p. 40) | No se aplica en este paso | La consolidación formal del Plan para la Dirección del Proyecto corresponde al Paso 8. Este paso aporta sus componentes de estimación, cronograma, recursos, costos y reservas. |
| **c) Activar el proyecto — tareas 1 a 3** | "Activate the project." (p. 40) | No se aplica | La entrega corresponde a un ejercicio de planificación. No contempla la autorización organizacional de inicio, la contratación efectiva de recursos ni la ejecución real del plan. |

*Fuente: ISO/IEC/IEEE 12207:2017, cláusula 6.3.1, pp. 38-40.*

### 2.2 CMMI — Objetivo y prácticas genéricas

Se mantiene el objetivo genérico **GG 2 — Institucionalizar un proceso administrado (Institutionalize a Managed Process)**, siguiendo la estrategia de adaptación empleada en los Pasos 4 y 5.

Se seleccionan las prácticas que permiten organizar, ejecutar, documentar y revisar el proceso de planificación dentro del alcance del ejercicio académico.

| Práctica genérica | Texto de CMMI-DEV v1.3 (fragmento) | Qué exige | Cómo se cumple en el proyecto |
|---|---|---|---|
| **GP 2.2 Planificar el proceso** | "Establish and maintain the plan for performing the process." (p. 72) | Definir y mantener un plan para ejecutar el proceso. | Se establece una secuencia de trabajo que comprende la preparación de insumos, estimación del esfuerzo, construcción del cronograma, planificación de recursos, elaboración del presupuesto e integración de riesgos. Los productos resultantes constituyen los criterios de salida del proceso. |
| **GP 2.3 Proveer recursos** | "Provide adequate resources for performing the process..." (p. 76) | Disponer de los recursos necesarios. | Se utilizan GitHub Wiki, Issues, GitHub Projects, hojas de cálculo y los artefactos de los pasos anteriores, además de las sesiones de trabajo de los integrantes. |
| **GP 2.4 Asignar responsabilidades** | "Assign responsibility and authority for performing the process..." (p. 82) | Designar responsables del proceso. | Valentina Leon Beltran lidera y coordina el ejercicio de adaptación normativa y planificación. Los integrantes participan en la estimación, revisión y consolidación de los resultados. |
| **GP 2.6 Administrar la configuración** | "Place selected work products of the process under appropriate levels of control." (p. 88) | Mantener los productos de trabajo bajo niveles apropiados de control. | Se documentan los cálculos y supuestos en el Excel consolidado y los productos de planificación en la wiki y los Issues de GitHub. Estos artefactos constituyen una referencia para identificar y justificar modificaciones posteriores a la planificación. |
| **GP 2.7 Identificar e involucrar a los interesados** | "Identify and involve the relevant stakeholders of the process as planned." (p. 93) | Determinar los interesados relevantes y su participación. | Se toman como referencia los interesados identificados en el Paso 2, considerando específicamente aquellos cuya participación resulta pertinente para la planificación. Los integrantes participan en la estimación y revisión de los supuestos, mientras que el docente y el monitor constituyen referentes de orientación y evaluación académica. |
| **GP 2.10 Revisar el estado con la alta gerencia** | "Review the activities, status, and results of the process with higher level management..." (p. 114) | Revisar el estado y los resultados con un nivel superior de decisión. | Se establece la presentación de las estimaciones, el cronograma y el presupuesto al docente o monitor, que representa al comité evaluador dentro del escenario académico. Su cumplimiento se completa mediante la revisión y la incorporación de los ajustes que resulten necesarios. |

*Fuentes: CMMI Product Team (2010), CMMI for Development, Version 1.3 (CMU/SEI-2010-TR-033); Una Introducción a CMMI (Axentia), p. 12.*

### 2.3 CMMI — Área de proceso Planificación del Proyecto (PP)

El propósito del área de proceso PP es establecer y mantener los planes que definen las actividades del proyecto (CMMI-DEV v1.3, p. 281).

Se da continuidad a las prácticas seleccionadas en el Paso 4, profundizando en la estimación de los atributos de los productos de trabajo y tareas, la estimación del esfuerzo y costo, y la planificación del cronograma, presupuesto y recursos.

| Objetivo / práctica | Aplicación |
|---|---|
| **SG 1 Establecer estimaciones (Establish Estimates, p. 282)** | **Aplica.** Se desarrollan las estimaciones necesarias para establecer el esfuerzo y los costos del proyecto. |
| SP 1.1 Estimar el alcance del proyecto (p. 283) | **No se repite.** Se desarrolló en el Paso 4 mediante la declaración de alcance y la EDT. Estos productos constituyen la base de las estimaciones. |
| SP 1.2 Establecer estimaciones de atributos de productos de trabajo y tareas (Establish Estimates of Work Product and Task Attributes, p. 284) | **Aplica con profundidad plena dentro del alcance definido.** El tamaño funcional del software se estima mediante FPA y el esfuerzo relativo de los 26 requisitos funcionales mediante Planning Poker. Para los paquetes de trabajo que no representan funcionalidades del software, se estiman directamente las horas-persona mediante una técnica ascendente (bottom-up), considerando las tareas necesarias para producir cada entregable. |
| SP 1.3 Definir las fases del ciclo de vida del proyecto (p. 286) | **No se repite.** Se desarrolló en el Paso 4. El modelo iterativo e incremental determina la organización de las actividades y los hitos. |
| SP 1.4 Estimar esfuerzo y costo (Estimate Effort and Cost, p. 287) | **Aplica con profundidad plena dentro del alcance definido.** Se utilizan factores de conversión fundamentados en supuestos de productividad y calibración para transformar los puntos de función y los puntos de historia en horas-persona. Se contrastan ambos resultados y se selecciona Planning Poker como base de la estimación funcional. El esfuerzo de los demás paquetes se incorpora mediante estimación ascendente. El costo laboral se establece según la capacidad contratada y la duración prevista, complementándose con los costos tecnológicos y servicios requeridos. |
| **SG 2 Desarrollar el plan del proyecto (Develop a Project Plan, p. 288)** | **Aplica parcialmente.** Se desarrollan los componentes relacionados con cronograma, presupuesto, riesgos y recursos, dejando la consolidación formal del plan para el Paso 8. |
| SP 2.1 Establecer el presupuesto y el cronograma (Establish the Budget and Schedule, p. 289) | **Aplica con profundidad plena dentro del alcance definido.** Se establecen actividades, dependencias, recursos, hitos, restricciones y supuestos. Se aplican PERT y CPM para determinar duraciones esperadas, holguras y ruta crítica. El presupuesto incorpora los costos directos y las reservas, y su distribución temporal se representa mediante una Curva S. |
| SP 2.2 Identificar los riesgos del proyecto (Identify Project Risks, p. 290) | **Aplica parcialmente.** La identificación y el análisis cualitativo de los riesgos se desarrollaron en el Paso 5. En este paso se utilizan los 16 riesgos existentes para evaluar sus implicaciones sobre los recursos, el cronograma y el presupuesto, cuantificando su impacto económico mediante VME. |
| SP 2.3 Planificar la administración de datos del proyecto (p. 291) | **No se aplica en este paso.** No se desarrolla un plan específico de administración de datos del proyecto. |
| SP 2.4 Planificar los recursos del proyecto (Plan the Project's Resources, p. 293) | **Aplica.** Se determina la capacidad del equipo, se asignan recursos a las actividades del cronograma y se verifica su disponibilidad. También se identifican y dimensionan las herramientas, licencias, infraestructura y servicios externos requeridos. |
| SP 2.5 Planificar el conocimiento y las habilidades necesarios (p. 294) | **No se aplica.** Se parte del supuesto de un equipo con conocimientos de nivel intermedio y especialización parcial. No se desarrolla un plan formal de capacitación. |
| SP 2.6 Planificar la participación de los interesados (p. 295) | **No se aplica en este paso.** No se desarrolla un plan formal de participación de interesados, aunque se considera su intervención pertinente en la planificación mediante GP 2.7. |
| SP 2.7 Establecer el plan del proyecto (Establish the Project Plan, p. 296) | **No se aplica en este paso.** La integración formal de los componentes del proyecto en el PMP corresponde al Paso 8. |
| **SG 3 Obtener el compromiso con el plan (p. 297)** | **No se aplica.** No se desarrolla un proceso formal de obtención de compromisos organizacionales, conciliación de recursos y aprobación del plan. Se contempla una revisión académica mediante GP 2.10, sin considerarla equivalente al cumplimiento de SG 3. |

*Fuentes: CMMI for Development, Version 1.3, área PP, pp. 281-297; Una Introducción a CMMI (Axentia), pp. 16-17.*

---
## 3. Narrativa de implementación: cómo se lleva a cabo el proceso

### 3.1 Institucionalización: un proceso planificado, con recursos y responsables

Con la declaración de alcance, la EDT, el modelo de ciclo de vida y el Registro de Riesgos consolidados, se abordó la planificación de EmergAlert como un proceso administrado (GG 2), caracterizado como A01 — Planificación del proyecto.

Valentina Leon Beltran lideró el proceso, estableciendo una secuencia de trabajo que comprende la estimación del esfuerzo, la construcción del cronograma, la planificación de recursos y la elaboración del presupuesto. Como criterio de salida se definió disponer de estimaciones contrastadas, un cronograma con ruta crítica y un presupuesto con reservas (GP 2.2).

Para desarrollar estas actividades se utilizaron GitHub Wiki, Issues, GitHub Projects, hojas de cálculo y los artefactos de los pasos anteriores (GP 2.3). La coordinación estuvo a cargo de la líder del proceso, con la participación de los demás integrantes en la estimación y revisión de los resultados (GP 2.4). Se mantuvieron como referencia los interesados identificados en el Paso 2, considerando su pertinencia para la planificación (GP 2.7).

### 3.2 Declarar qué partes de las normas se aplican

Se retomó la actividad b) de ISO/IEC/IEEE 12207:2017, sección 6.3.1.3, pospuesta en el Paso 4. Se desarrollaron las tareas 1, 3 y 5, relacionadas con el cronograma, el presupuesto y la infraestructura, y se aplicaron parcialmente las tareas 2, 4 y 6, correspondientes a las compuertas de decisión, las responsabilidades y las adquisiciones.

De CMMI-DEV v1.3 se mantuvieron las prácticas genéricas seleccionadas para GG 2 y se desarrollaron las prácticas SP 1.2, SP 1.4, SP 2.1 y SP 2.4 del área PP, junto con la aplicación parcial de SP 2.2.

La consolidación formal del PMP se dejó para el Paso 8, mientras que la activación y ejecución efectiva del proyecto quedaron fuera del alcance del ejercicio.

### 3.3 Estimar el tamaño funcional del software mediante FPA

Para desarrollar SP 1.2 se revisaron los 26 requisitos funcionales y su relación con los paquetes de trabajo de la EDT, delimitando la aplicación de FPA exclusivamente a las funcionalidades del software.

Se estableció una frontera de medición que comprende la aplicación móvil, el backend, el panel administrativo y el almacenamiento interno. A partir de ella se identificaron las funciones transaccionales (EI, EO y EQ) y las funciones de datos (ILF y EIF), analizando conjuntamente los requisitos que pertenecen a un mismo proceso elemental y evitando duplicar los grupos lógicos compartidos.

La complejidad se determinó mediante el conteo de DET, FTR y RET, según correspondiera. Posteriormente, se aplicaron los pesos de cada función y se evaluaron los 14 factores generales de ajuste, obteniendo 100,98 puntos de función ajustados.

Los criterios de clasificación, conteo y ajuste quedaron documentados en la hoja de cálculo, manteniendo su trazabilidad con los requisitos funcionales.

### 3.4 Estimar y contrastar el esfuerzo mediante Planning Poker y estimación ascendente

En aplicación de SP 1.4, el tamaño funcional obtenido mediante FPA se convirtió en horas-persona utilizando un factor de productividad establecido a partir de las características técnicas del proyecto y la experiencia prevista del equipo.

Para contrastar esta estimación se aplicó Planning Poker sobre los mismos requisitos funcionales, valorando la cantidad de trabajo, la complejidad y la incertidumbre de cada uno. Las diferencias entre las valoraciones se discutieron hasta establecer valores de consenso.

La conversión de puntos de historia a horas-persona se realizó mediante la calibración de requisitos representativos, estimando sus actividades de programación, integración, pruebas técnicas y correcciones. Se compararon los resultados de ambas técnicas y se seleccionó Planning Poker como estimación base del esfuerzo funcional, conservando FPA como método de contraste.

Los demás paquetes de trabajo de la EDT se estimaron mediante una técnica ascendente (bottom-up), identificando las tareas necesarias para producir cada entregable y estimando directamente su esfuerzo.

La integración de estos componentes permitió establecer un esfuerzo total de 2.783,72 horas-persona, sin incorporar todavía reservas de contingencia ni ajustes de capacidad efectiva.

### 3.5 Construir el cronograma

Con las estimaciones consolidadas se desarrolló la tarea 1 de la actividad b) de ISO 6.3.1.3 y SP 2.1 de CMMI. Los paquetes de trabajo de la EDT se organizaron en 23 actividades, estableciendo sus recursos, dependencias de fin a inicio y relación con los entregables del modelo iterativo e incremental.

Para cada actividad se estimaron las duraciones optimista, más probable y pesimista, utilizando PERT para calcular su duración esperada. Posteriormente, mediante CPM se determinaron los tiempos tempranos y tardíos, las holguras y la ruta crítica.

El cronograma se contrastó con la disponibilidad de los recursos humanos, verificando que la ejecución paralela de actividades no generara sobreasignaciones. Se obtuvo una duración esperada de 100 días laborables, compatible con la restricción temporal de seis meses.

En aplicación parcial de la tarea 2, las actividades se agruparon en seis hitos asociados a los entregables del ciclo de vida y sus criterios generales de finalización. También se reconocieron las dependencias externas relacionadas con las fuentes oficiales, las notificaciones y la infraestructura tecnológica.

Las actividades y los hitos se organizaron en GitHub Projects, complementando su representación temporal con los cálculos de PERT, CPM y el diagrama de Gantt del Excel consolidado.

### 3.6 Planificar recursos, roles e infraestructura

Mediante SP 2.4 y las tareas 4 y 5 de la actividad b), se definieron los recursos humanos y tecnológicos necesarios para ejecutar el proyecto.

Se planteó un escenario empresarial con cinco trabajadores de nivel intermedio, especialización parcial, contratación a término indefinido y dedicación exclusiva durante cinco meses. Su capacidad laboral se contrastó con el esfuerzo estimado y las asignaciones del cronograma. La tarea 4 se aplicó parcialmente, puesto que se asignaron recursos a las actividades sin desarrollar una estructura organizacional completa de responsabilidades y autoridades.

Para determinar la infraestructura se retomaron las necesidades técnicas del sistema y las decisiones establecidas en la gestión de riesgos. Se diferenciaron los entornos de desarrollo y piloto, y se plantearon escenarios de demanda habitual, emergencia y emergencia extrema para dimensionar los recursos y las pruebas de escalabilidad.

En aplicación parcial de la tarea 6, se identificaron los servicios externos y las licencias comerciales necesarias, considerando sus proveedores, costos y periodos de utilización. Se asumió la disponibilidad del equipamiento físico de la empresa y no se desarrollaron procedimientos formales de adquisición o administración de contratos.

### 3.7 Construir el presupuesto e integrar los riesgos

En aplicación de la tarea 3 de la actividad b) y SP 2.1, se construyó el presupuesto considerando la modalidad de contratación, el cronograma y los recursos tecnológicos requeridos.

El costo laboral se estimó a partir de la remuneración mensual de los cinco trabajadores durante el periodo planificado, incorporando los aportes patronales, las prestaciones sociales y las vacaciones. De esta manera, se presupuestó la capacidad laboral contratada y no únicamente las horas asignadas a las actividades.

Los costos tecnológicos se estimaron utilizando las tarifas de referencia de los proveedores, los periodos de utilización, los escenarios de consumo, la tasa de cambio presupuestaria y los impuestos aplicables. Se incluyeron los entornos de desarrollo y piloto, las pruebas de carga, las licencias comerciales y la publicación de las aplicaciones.

Para integrar los riesgos se aplicó parcialmente SP 2.2, retomando los 16 riesgos del Paso 5. Se revisaron sus tratamientos y planes de contingencia, diferenciando los costos ya contemplados en el presupuesto de aquellos que podrían generarse adicionalmente.

Las probabilidades cualitativas se convirtieron en porcentajes y se estimaron los impactos económicos considerando las posibles prolongaciones del proyecto y los costos extraordinarios. Mediante el Valor Monetario Esperado (VME) se calculó la reserva de contingencia. Adicionalmente, se estableció una reserva de gestión del 10 % de la línea base de costos para atender incertidumbres no identificadas.

Finalmente, los costos se distribuyeron a lo largo del cronograma, considerando los periodos de utilización de los recursos y las ventanas de exposición de los riesgos. La Curva S obtenida presenta una tendencia predominantemente lineal debido al peso de los costos laborales recurrentes. Este comportamiento se contrastó con una curva de esfuerzo acumulado, permitiendo distinguir las variaciones en la intensidad del trabajo del costo relativamente constante de la capacidad contratada.

El detalle de los cálculos y supuestos se documentó en el Excel consolidado y sus resultados se presentan en [06b-Presupuesto-Curva-S](06b-Presupuesto-Curva-S).

### 3.8 Revisión con la alta gerencia y línea base

Se revisó la coherencia entre las estimaciones, el cronograma, la disponibilidad de recursos, los riesgos y el presupuesto. Los procedimientos, supuestos y resultados se consolidaron en el Excel y los artefactos de GitHub.

En aplicación de GP 2.6, se estableció que las modificaciones posteriores deberán registrarse y justificarse mediante el versionado de estos productos de trabajo.

Para completar GP 2.10 se contempla la revisión de los resultados por parte del docente o monitor, quien representa al comité evaluador dentro del escenario académico. Los ajustes derivados de esta revisión deberán incorporarse antes de la consolidación formal del PMP.

Durante una eventual ejecución, el proceso A02 — Evaluación y control del proyecto permitirá realizar el seguimiento de las desviaciones respecto a la planificación establecida.

### 3.9 Resultado

La aplicación normativa permitió transformar el alcance, la EDT, el modelo de ciclo de vida y el Registro de Riesgos en productos de planificación relacionados entre sí.

Se obtuvo una estimación del esfuerzo contrastada mediante diferentes técnicas, un cronograma con recursos, dependencias, hitos y ruta crítica, y un presupuesto que incorpora reservas diferenciadas para los riesgos identificados y las incertidumbres no previstas.

Estos productos constituyen la base para la consolidación del Plan para la Dirección del Proyecto en el Paso 8 y para su posterior seguimiento y control.

*Fuentes: ISO/IEC/IEEE 12207:2017, cláusula 6.3.1; CMMI for Development, Version 1.3 (CMU/SEI-2010-TR-033), área PP; Una Introducción a CMMI (Axentia); páginas 04a, 04b, 04c y 05a de esta wiki; Excel consolidado del Paso 6.*


---

## Estimación de esfuerzos (FPA + Planning Poker)

[EmergAlert_Estimacion_Funcional](https://docs.google.com/spreadsheets/d/1XLrXuUgsk_rbDuCSkmCvsULbb6Ft3aYm/edit?usp=sharing&ouid=106157340579581574458&rtpof=true&sd=true)

_Desarrollar en una hoja de cálculo externa (Excel/Sheets) y adjuntarla
arrastrándola a este editor. Debajo, agregar la tabla-resumen con los
resultados finales de ambas técnicas._

### Resumen de resultados


| Técnica | Tamaño estimado | Factor de conversión | Esfuerzo estimado (h-persona) | Duración teórica (días laborables) | Observaciones|
| -- | -- | -- | -- | -- | --|
| FPA | 100,98 PF ajustados | 18 h/PF | 1817,64 | 45,44 | Método de contraste de la estimación.|
| Planning Poker | 267 SP | 7,16 h/SP | 1911,72 | 47,79 | Método seleccionado como base de la estimación del esfuerzo funcional.|

Ambas técnicas se aplicaron exclusivamente al alcance de los 26 requisitos funcionales de EmergAlert. 
La duración teórica se calculó considerando un equipo de cinco integrantes con una dedicación de ocho horas diarias. No representa la duración definitiva del cronograma.

---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].
