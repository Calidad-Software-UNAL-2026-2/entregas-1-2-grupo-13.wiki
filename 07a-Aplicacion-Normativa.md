# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Identifique qué procesos del ciclo de vida del proyecto (caracterizados en [[03a-Mapa-Procesos-Caracterizacion]]) están involucrados en la gestión de calidad, riesgos y ruta crítica. Complete las tres tablas siguientes.

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles Requisitos) | Cómo se involucra |
|---|---|---|
| E02 — Suministro | Sí. Requisitos de calidad acordados con el adquirente. | Establece los compromisos y criterios de aceptación relacionados con la calidad de la solución suministrada. |
| E03 — Gestión del modelo de ciclo de vida | Indirectamente. Requisitos de calidad transversales. | Establece y mejora los procesos, procedimientos y criterios de avance que orientan el cumplimiento de los requisitos de calidad durante el ciclo de vida. |
| E07 — Gestión de la calidad | Sí. Rendimiento, disponibilidad, seguridad, accesibilidad y usabilidad. | Establece objetivos, indicadores, criterios y métodos de evaluación de la calidad, supervisa sus resultados y promueve acciones correctivas. |
| A01 — Planificación del proyecto | Indirectamente. Requisitos de calidad transversales. | Planifica las actividades, recursos y tiempos necesarios para implementar y evaluar los requisitos de calidad. |
| A02 — Evaluación y control del proyecto | Sí. Requisitos de calidad transversales. | Identifica desviaciones respecto a los objetivos de calidad establecidos y coordina las acciones correctivas correspondientes. |
| A04 — Gestión de riesgos | Sí. Disponibilidad, seguridad y rendimiento. | Identifica, evalúa y establece tratamientos para los riesgos que pueden comprometer el cumplimiento de estos requisitos. |
| A05 — Gestión de la configuración | Indirectamente. Requisitos de calidad afectados por modificaciones. | Controla los cambios en requisitos, código y configuraciones, evitando inconsistencias entre versiones que puedan afectar la calidad del sistema. |
| A07 — Medición | Sí. Disponibilidad, rendimiento y usabilidad. | Define métricas, recopila datos y evalúa los resultados obtenidos frente a los objetivos de calidad establecidos. |
| A08 — Aseguramiento de la calidad | Sí. Requisitos de calidad transversales. | Evalúa los productos y procesos frente a los requisitos y criterios establecidos, identifica no conformidades y realiza seguimiento a su tratamiento. |
| T02 — Definición de necesidades y requisitos de las partes interesadas | Sí. Accesibilidad, usabilidad, disponibilidad y demás necesidades de calidad de los interesados. | Identifica, analiza, prioriza y valida las necesidades de calidad de ciudadanos, administradores, autoridades y demás interesados. |
| T03 — Definición de requisitos del sistema y del software | Sí. Rendimiento, disponibilidad, seguridad, accesibilidad, usabilidad y escalabilidad. | Transforma las necesidades de calidad de los interesados en requisitos no funcionales verificables, estableciendo sus criterios de aceptación y trazabilidad. |
| T04 — Definición de la arquitectura | Sí. Seguridad, disponibilidad, rendimiento y escalabilidad. | Evalúa alternativas arquitectónicas y define componentes, interfaces y mecanismos de comunicación que respondan a los atributos de calidad requeridos. |
| T05 — Definición del diseño | Sí. Usabilidad, accesibilidad y requisitos de calidad asignados a los componentes. | Detalla los componentes, interfaces, modelos de datos y flujos de información considerando los requisitos de calidad establecidos. |
| T06 — Análisis del sistema | Sí. Rendimiento, escalabilidad y calidad asociada a la geolocalización. | Evalúa alternativas mediante simulaciones y pruebas de concepto relacionadas con el envío masivo de alertas, la geolocalización y la integración con servicios externos. |
| T07 — Implementación | Sí. Requisitos de calidad asignados a los componentes. | Materializa las decisiones de diseño mediante la construcción de los componentes y ejecuta pruebas unitarias para identificar y corregir defectos. |
| T08 — Integración | Sí. Rendimiento, disponibilidad y calidad de las comunicaciones entre componentes. | Comprueba el funcionamiento coordinado de los componentes internos y servicios externos, identificando incompatibilidades que puedan afectar los requisitos de calidad. |
| T09 — Verificación | Sí. Rendimiento, disponibilidad, seguridad, accesibilidad y calidad asociada a la geolocalización. | Ejecuta pruebas no funcionales y compara sus resultados con los criterios de aceptación, generando evidencia objetiva del cumplimiento de los requisitos. |
| T10 — Transición | Sí. Disponibilidad y rendimiento en el entorno operativo. | Prepara la infraestructura, configura el sistema y comprueba su funcionamiento antes de formalizar la transición al entorno piloto. |
| T11 — Validación | Sí. Usabilidad y accesibilidad. | Evalúa el sistema mediante escenarios representativos y pruebas con usuarios para determinar si satisface sus necesidades reales de calidad. |
| T12 — Operación | Sí. Disponibilidad y rendimiento. | Supervisa el funcionamiento de la plataforma durante el piloto, registra incidentes operativos y aplica las contingencias correspondientes. |
| T13 — Mantenimiento | Sí. Requisitos de calidad afectados por correcciones y modificaciones. | Corrige defectos y ejecuta pruebas de regresión para evitar que las modificaciones deterioren la calidad del sistema. |

### 1.2 Procesos vs. riesgos

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra |
|---|---|---|
| E02 — Suministro | Sí. Incumplimiento de los compromisos acordados, cambios de alcance y retrasos en la entrega. | Evalúa la viabilidad del suministro, establece compromisos con el adquirente y analiza los efectos de las modificaciones solicitadas. |
| E03 — Gestión del modelo de ciclo de vida | Sí. Aplicación inadecuada de los procesos y falta de claridad en las responsabilidades. | Establece políticas, procedimientos, responsabilidades y criterios de avance que reducen la incertidumbre en la ejecución de los procesos. |
| E07 — Gestión de la calidad | Sí. Incumplimiento de los requisitos de calidad. | Establece mecanismos de evaluación y supervisión que permiten detectar problemas de calidad y promover acciones correctivas. |
| A01 — Planificación del proyecto | Sí. Retrasos, estimaciones incorrectas, insuficiencia de recursos y sobrecostos. | Considera los riesgos iniciales al establecer las actividades, estimaciones, dependencias, responsabilidades e hitos del proyecto. |
| A02 — Evaluación y control del proyecto | Sí. Retrasos, sobrecostos, desviaciones de alcance e incumplimiento de objetivos de calidad. | Supervisa la ejecución del proyecto, identifica desviaciones, analiza sus causas y establece acciones correctivas. |
| A04 — Gestión de riesgos | Sí. Riesgos técnicos, operativos y organizacionales del proyecto. | Identifica, analiza, evalúa, prioriza y establece medidas de tratamiento para los riesgos, realizando seguimiento a su evolución. |
| A05 — Gestión de la configuración | Sí. Inconsistencias entre versiones, cambios no controlados y pérdida de trazabilidad. | Establece líneas base, controla las modificaciones y verifica la integridad de los elementos de configuración. |
| A07 — Medición | Sí. Detección tardía de desviaciones de calidad y toma de decisiones basada en información incorrecta. | Recopila, valida y analiza datos que permiten identificar desviaciones y proporcionar evidencia objetiva para la toma de decisiones. |
| A08 — Aseguramiento de la calidad | Sí. Incumplimiento de requisitos, aplicación incorrecta de procedimientos y defectos no detectados. | Evalúa productos y procesos, identifica no conformidades, analiza sus causas y realiza seguimiento a las acciones de tratamiento. |
| T02 — Definición de necesidades y requisitos de las partes interesadas | Sí. Identificación incompleta o interpretación incorrecta de las necesidades de los interesados. | Analiza y valida las necesidades y escenarios de uso, resuelve ambigüedades y establece trazabilidad. |
| T03 — Definición de requisitos del sistema y del software | Sí. Requisitos ambiguos, inconsistentes, inviables o no verificables. | Especifica los requisitos del sistema, revisa su consistencia y viabilidad, establece criterios de aceptación y controla sus modificaciones. |
| T04 — Definición de la arquitectura | Sí. Indisponibilidad del sistema, problemas de rendimiento, vulnerabilidades de seguridad y fallos de integración. | Evalúa alternativas arquitectónicas y define los componentes e interfaces considerando las restricciones, dependencias y atributos de calidad del sistema. |
| T05 — Definición del diseño | Sí. Errores en los flujos de información, modelos de datos, interfaces y reglas de funcionamiento. | Detalla los componentes y revisa el diseño frente a los requisitos antes de su implementación. |
| T06 — Análisis del sistema | Sí. Inviabilidad tecnológica, fallos en el envío masivo de alertas, problemas de geolocalización e integración con fuentes oficiales. | Ejecuta simulaciones y pruebas de concepto para identificar limitaciones y riesgos técnicos antes de adoptar las soluciones correspondientes. |
| T07 — Implementación | Sí. Defectos de software e implementación incorrecta de funcionalidades críticas. | Construye los componentes conforme al diseño, ejecuta pruebas unitarias y corrige los defectos identificados. |
| T08 — Integración | Sí. Incompatibilidad entre componentes, fallos de servicios externos y fallos en los flujos de recepción, validación y notificación de alertas. | Integra los componentes y servicios externos, prueba los flujos principales e identifica y corrige incompatibilidades. |
| T09 — Verificación | Sí. Defectos no detectados e incumplimiento de requisitos funcionales y no funcionales. | Ejecuta pruebas frente a los criterios establecidos, registra los defectos encontrados y comprueba sus correcciones. |
| T10 — Transición | Sí. Fallos de despliegue, configuraciones incorrectas e indisponibilidad durante la puesta en servicio. | Prepara y comprueba el entorno operativo, establece procedimientos de soporte y define contingencias para la transición. |
| T11 — Validación | Sí. Insatisfacción de los interesados y falta de adecuación del sistema a las condiciones reales de uso. | Evalúa escenarios representativos con los interesados y documenta las observaciones y decisiones de aceptación. |
| T12 — Operación | Sí. Interrupciones del servicio, fallos en la distribución de alertas e incidentes operativos. | Supervisa el funcionamiento del sistema durante el piloto, atiende incidentes y aplica las contingencias previstas. |
| T13 — Mantenimiento | Sí. Reaparición de defectos, regresiones y afectación de funcionalidades existentes. | Diagnostica incidencias, prioriza las modificaciones, implementa correcciones y ejecuta pruebas de regresión. |

### 1.3 Procesos vs. ruta crítica del cronograma

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra |
|---|---|---|
| E02 — Suministro | Indirectamente. Establecimiento del acuerdo y entrega de la solución. | Define los plazos, compromisos e hitos contractuales que condicionan la planificación y finalización del proyecto. |
| E03 — Gestión del modelo de ciclo de vida | Indirectamente. Definición de etapas y criterios de avance. | Establece el marco de trabajo sobre el cual se organiza la secuencia de actividades del proyecto. |
| E07 — Gestión de la calidad | Indirectamente. Definición de criterios de calidad y evaluación de resultados. | Establece criterios cuyo incumplimiento puede requerir actividades correctivas que afecten el cronograma. |
| A01 — Planificación del proyecto | Sí. Descomposición del trabajo, estimación de duraciones y establecimiento de dependencias. | Construye y mantiene el cronograma, proporcionando la información necesaria para identificar las actividades de la ruta crítica. |
| A02 — Evaluación y control del proyecto | Sí. Seguimiento del cronograma y tratamiento de desviaciones. | Supervisa el avance de las actividades críticas y establece acciones correctivas frente a retrasos que puedan afectar la fecha de finalización. |
| A04 — Gestión de riesgos | Indirectamente. Identificación y tratamiento de riesgos asociados al cronograma. | Establece medidas de tratamiento para los riesgos que puedan afectar la duración o ejecución de las actividades críticas. |
| A05 — Gestión de la configuración | Indirectamente. Establecimiento de líneas base y control de cambios. | Reduce retrasos y retrabajos derivados de modificaciones no controladas o inconsistencias entre versiones. |
| A07 — Medición | Indirectamente. Recopilación y análisis de indicadores. | Proporciona información objetiva para detectar desviaciones y apoyar las decisiones de seguimiento del proyecto. |
| A08 — Aseguramiento de la calidad | Indirectamente. Evaluación de entregables y seguimiento de no conformidades. | Identifica incumplimientos que pueden generar retrabajos y afectar la finalización de actividades críticas. |
| T02 — Definición de necesidades y requisitos de las partes interesadas | Potencialmente. Identificación, formulación y validación de requisitos de los interesados. | Sus resultados constituyen una entrada para la definición de requisitos del sistema y del software. Un retraso puede afectar el inicio de actividades dependientes. |
| T03 — Definición de requisitos del sistema y del software | Potencialmente. Especificación y revisión de requisitos funcionales y no funcionales. | Proporciona los requisitos y criterios de aceptación necesarios para orientar la arquitectura, el diseño y las actividades posteriores de evaluación. |
| T04 — Definición de la arquitectura | Potencialmente. Definición de componentes, interfaces y decisiones arquitectónicas. | Proporciona la estructura técnica necesaria para desarrollar el diseño detallado de los componentes. |
| T05 — Definición del diseño | Potencialmente. Diseño detallado de componentes, interfaces y modelos de datos. | Genera las especificaciones necesarias para orientar la implementación de los componentes del sistema. |
| T06 — Análisis del sistema | Potencialmente. Ejecución de pruebas de concepto y evaluación de alternativas técnicas. | Proporciona resultados que pueden condicionar la selección de alternativas arquitectónicas y otras decisiones técnicas necesarias para continuar el desarrollo. |
| T07 — Implementación | Potencialmente. Construcción de los componentes móviles, backend y panel administrativo. | Genera los componentes ejecutables necesarios para realizar la integración del sistema. |
| T08 — Integración | Potencialmente. Integración de componentes internos y servicios externos. | Genera la versión integrada del sistema necesaria para comprobar el funcionamiento conjunto de sus componentes y ejecutar las evaluaciones correspondientes. |
| T09 — Verificación | Potencialmente. Ejecución de pruebas funcionales y no funcionales y comprobación de correcciones. | Genera evidencias del cumplimiento de los requisitos y proporciona la versión verificada necesaria para la transición. |
| T10 — Transición | Potencialmente. Preparación de infraestructura, despliegue y puesta en servicio. | Habilita el entorno operativo necesario para la ejecución del piloto de EmergAlert. |
| T11 — Validación | Potencialmente. Evaluación de escenarios de uso y documentación de resultados de aceptación. | Permite determinar si la solución satisface las necesidades de los interesados y proporciona resultados para su operación durante el piloto. |
| T12 — Operación | Potencialmente. Ejecución y seguimiento del piloto. | Su duración puede condicionar el cumplimiento de los compromisos asociados al piloto y la finalización del proyecto. |
| T13 — Mantenimiento | Potencialmente. Corrección de incidencias y liberación de versiones corregidas. | Las correcciones necesarias para mantener el funcionamiento del sistema pueden afectar el cumplimiento de los hitos y compromisos del piloto. |

## 2. Selección consolidada (mínimo 3, principio de Pareto)

A partir de las tres tablas anteriores, seleccione un mínimo de tres (3) procesos que podrían representar la causa raíz de un posible fallo de calidad, cronograma o riesgo.

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
| E07 — Gestión de la calidad | Calidad / Riesgos | Este proceso condiciona directamente el cumplimiento de los requisitos de calidad de EmergAlert, ya que establece los objetivos, indicadores, criterios y métodos mediante los cuales se evalúan atributos como rendimiento, disponibilidad, seguridad, accesibilidad y usabilidad. Una gestión deficiente de la calidad puede generar inconsistencias entre los requisitos establecidos y los resultados esperados, afectando tanto la calidad del producto como la de los procesos utilizados para desarrollarlo. Además, incrementa el riesgo de incumplimiento de los criterios de aceptación acordados con el adquirente. |
| A02 — Evaluación y control del proyecto | Riesgos / Calidad / Ruta crítica | Este proceso permite identificar desviaciones durante la ejecución del proyecto, analizar sus causas y establecer acciones correctivas antes de que sus consecuencias se agraven. Una evaluación y control deficientes pueden favorecer la materialización o el agravamiento de riesgos técnicos, económicos y organizacionales, al no detectar oportunamente las condiciones que los originan ni evaluar la efectividad de las acciones implementadas. Esto puede comprometer el cumplimiento de los requisitos de calidad y de los plazos establecidos en el cronograma. |
| T07 — Implementación | Ruta crítica potencial / Calidad / Riesgos | Este proceso concentra la construcción de los componentes de EmergAlert, cuyos resultados constituyen entradas necesarias para los procesos posteriores de integración y verificación. Una ejecución deficiente, una productividad inferior a la estimada o la necesidad de retrabajos pueden prolongar las actividades de desarrollo, retrasar las actividades dependientes y comprometer el cumplimiento del plazo de seis meses. Adicionalmente, los defectos introducidos durante la implementación pueden afectar el cumplimiento de los requisitos de calidad e incrementar los riesgos técnicos asociados al funcionamiento del sistema. |

> Por cada proceso de esta tabla, cree una página de caracterización a partir del molde [[07b-Molde-Caracterizacion-Proceso]] — cree una página nueva (Wiki → New Page) con el nombre `07c-Proceso-<Nombre>` (luego `07d-Proceso-<Nombre>`, y así sucesivamente) y copie en ella el contenido del molde y enlácela desde esta tabla y desde `_Sidebar.md`.
