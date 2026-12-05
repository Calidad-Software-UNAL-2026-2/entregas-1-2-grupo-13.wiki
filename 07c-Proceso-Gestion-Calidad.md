# Paso 7 — Caracterización del proceso de Gestión de la Calidad

## 1. Identificación del proceso

- **Nombre del proceso:** E07 — Gestión de la Calidad (ISO/IEC/IEEE 12207:2017, cláusula 6.2.5, *Quality Management process*).
- **Relacionado con (de la tabla de selección de 07a):** Calidad — Requisitos de calidad transversales.
- **Justificación de la selección:** EmergAlert establece requisitos de calidad asociados al rendimiento, disponibilidad, seguridad, accesibilidad, usabilidad y mantenibilidad. Su cumplimiento requiere criterios de evaluación comunes y mecanismos de seguimiento y mejora durante el desarrollo. Este proceso permitirá formular el plan de gestión de la calidad, establecer las responsabilidades correspondientes y utilizar los resultados de las evaluaciones para orientar las mejoras necesarias, evitando que la calidad dependa únicamente de las pruebas finales.

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

El proceso 6.2.5 tiene como propósito asegurar que los productos y servicios, así como las actividades de gestión de la calidad, satisfagan los objetivos de calidad de la organización y del proyecto.

**Contexto que justifica la adaptación.** EmergAlert será desarrollado por un equipo de cinco integrantes, durante seis meses, mediante un ciclo de vida iterativo e incremental, con tres incrementos funcionales internos y una única entrega oficial al adquiriente. El modelo de ciclo de vida establece que E07 proporciona un plan de gestión de la calidad a T11 — Validación y recibe sus resultados como retroalimentación.

En consecuencia, el proceso se aplicará con alcance limitado a EmergAlert, sin establecer un sistema de gestión de calidad para toda la organización. El **plan de gestión de la calidad será un resultado de E07**, no una entrada preexistente.

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **6.2.5.3 a.1 — Establecer políticas, objetivos y procedimientos de gestión de la calidad.** | **Se aplica** | Se formulará el plan de gestión de la calidad de EmergAlert, consolidando los objetivos derivados de sus requisitos de calidad y definiendo los procedimientos para gestionarlos durante el proyecto. No se establecerán políticas corporativas generales, puesto que la adaptación se limita al sistema desarrollado. |
| **6.2.5.3 a.2 — Definir las responsabilidades y autoridades para implementar la gestión de la calidad.** | **Se aplica** | Se establecerán las responsabilidades relacionadas con la planificación, revisión y mejora de la calidad. Se tomará como referencia el rol de analista de calidad / mejora continua identificado entre los interesados, sin asumir que ya existe una asignación individual dentro del equipo. |
| **6.2.5.3 a.3 — Definir criterios y métodos de evaluación de calidad.** | **Se aplica** | Los requisitos de rendimiento, disponibilidad, seguridad, accesibilidad, usabilidad y mantenibilidad necesitan criterios que permitan determinar su cumplimiento. Se utilizarán como referencia las normas y métricas adoptadas por EmergAlert, incluyendo ISO/IEC 25010, ISO/IEC 25023 e ISO/IEC 25019. Los métodos específicos de medición y ejecución de pruebas se desarrollarán en A07 — Medición y T09 — Verificación. |
| **6.2.5.3 a.4 — Proporcionar recursos e información para la gestión de la calidad.** | **Se aplica parcialmente** | Se identificarán las herramientas, evidencias e información requeridas para gestionar la calidad. La asignación efectiva de recursos y la disponibilidad de entornos se coordinarán con A01 — Planificación y los procesos técnicos correspondientes, sin establecer una infraestructura independiente para E07. |
| **6.2.5.3 b.1 — Recopilar y analizar los resultados de las evaluaciones de aseguramiento de la calidad.** | **Se aplica** (durante los incrementos) | E07 utilizará los resultados generados por A08 — Aseguramiento de la calidad para identificar incumplimientos recurrentes, evaluar su relación con los objetivos establecidos y determinar necesidades de mejora. No realizará nuevamente las evaluaciones que corresponden a A08. |
| **6.2.5.3 b.2 — Evaluar la satisfacción del cliente.** | **Se aplica parcialmente** | Se contemplará la satisfacción del adquiriente respecto al cumplimiento de las necesidades y condiciones de aceptación del proyecto. La satisfacción de los ciudadanos podrá aportar información complementaria mediante T11 — Validación y los mecanismos de retroalimentación definidos, sin confundirla con la aceptación contractual del producto. |
| **6.2.5.3 b.3 — Realizar revisiones periódicas de las actividades de aseguramiento de la calidad del proyecto.** | **Se aplica** (durante los incrementos) | Se revisarán los resultados y la aplicación de las actividades de A08 con respecto a los objetivos y procedimientos establecidos en E07. Estas revisiones se relacionarán con los incrementos internos, sin crear auditorías organizacionales adicionales. |
| **6.2.5.3 b.4 — Supervisar el estado de las mejoras de calidad de procesos, productos y servicios.** | **Se aplica** | Se mantendrá seguimiento sobre las mejoras identificadas a partir de las evaluaciones, verificando su avance y los resultados obtenidos. El seguimiento se apoyará en los mecanismos de control del proyecto, evitando duplicar el proceso A02. |
| **6.2.5.3 c.1 — Planificar acciones correctivas cuando no se alcancen los objetivos de gestión de la calidad.** | **Se aplica de manera condicional** | Cuando las evaluaciones evidencien incumplimientos de los objetivos de calidad, E07 determinará las acciones de mejora necesarias. Su ejecución y control se coordinarán con A02 y los procesos técnicos afectados. |
| **6.2.5.3 c.2 — Planificar acciones preventivas cuando exista riesgo suficiente de incumplir los objetivos de calidad.** | **Se aplica de manera condicional** | Se utilizarán los riesgos identificados por A04 — Gestión de riesgos para determinar acciones preventivas relacionadas con la calidad, sin repetir la identificación y valoración de riesgos de A04. |
| **6.2.5.3 c.3 — Supervisar las acciones correctivas y preventivas hasta su finalización e informar a los interesados pertinentes.** | **Se aplica** | Se verificará el estado de las acciones y se comunicarán sus resultados a los interesados correspondientes. El cierre dependerá de la evidencia de que la acción fue realizada y evaluada. |

Las once tareas se conservan porque contribuyen a establecer o mantener los objetivos de calidad. La adaptación se concentra en reducir formalidades organizacionales y aprovechar los procesos de apoyo ya seleccionados, en lugar de crear procedimientos paralelos.

**Referencia normativa:** ISO/IEC/IEEE. (2017). *Systems and software engineering — Software life cycle processes*. ISO/IEC/IEEE 12207:2017, primera edición, cláusula 6.2.5.

## 3. Caracterización según CMMI

Para complementar ISO 12207 se seleccionan prácticas genéricas de **CMMI-DEV v1.3**, principalmente del objetivo genérico GG 2 — Institucionalizar un proceso administrado.

Esta selección se justifica porque E07 debe contar con planificación, recursos, responsabilidades y mecanismos de seguimiento propios. No se incorpora íntegramente el área PPQA (*Process and Product Quality Assurance*), dado que su propósito se encuentra representado en A08 — Aseguramiento de la calidad.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **GG 2 — Institucionalizar un proceso administrado.** | **Se aplica** | La gestión de la calidad debe mantenerse durante los incrementos y no limitarse a la formulación inicial de criterios. |
| **GP 2.2 — Planificar el proceso.** | **Se aplica** | Se consolida con 6.2.5.3 a.1 y a.3 mediante la formulación del plan de gestión de la calidad, sus objetivos, criterios y procedimientos. |
| **GP 2.3 — Proveer recursos.** | **Se aplica parcialmente** | Se identifican los recursos necesarios para gestionar la calidad y se coordina su disponibilidad con A01. No se establece una estructura de recursos independiente. |
| **GP 2.4 — Asignar responsabilidades.** | **Se aplica** | Se consolida con 6.2.5.3 a.2 mediante la definición de los responsables de gestionar, revisar y mejorar la calidad, sin introducir nuevos cargos organizacionales. |
| **GP 2.6 — Administrar la configuración de los productos de trabajo.** | **Se aplica** | El plan de gestión de la calidad y sus modificaciones se mantendrán bajo control de versiones mediante A05 — Gestión de la configuración. |
| **GP 2.7 — Identificar e involucrar a los interesados relevantes.** | **Se aplica** | Los objetivos de calidad deben considerar las necesidades del adquiriente, los ciudadanos, las autoridades y los demás interesados pertinentes. Su participación se organizará de acuerdo con las actividades de evaluación y validación previstas. |
| **GP 2.8 — Monitorear y controlar el proceso.** | **Se aplica parcialmente** | E07 revisará la aplicación del plan y el estado de las mejoras de calidad. Las desviaciones que afecten la planificación general serán gestionadas por A02, evitando duplicar el seguimiento del proyecto. |

Las demás prácticas genéricas no se seleccionan de forma independiente, puesto que sus propósitos están cubiertos por otros procesos o no justifican actividades adicionales para el alcance de EmergAlert.

Tampoco se selecciona **GG 3 — Institucionalizar un proceso definido**, ya que no se ha identificado un proceso estándar de calidad de la organización a partir del cual adaptar el proceso del proyecto.

Esta selección no implica el cumplimiento integral de CMMI ni la consecución de un nivel de madurez.

**Fuente:** CMMI Product Team. (2010). *CMMI for Development, Version 1.3* (CMU/SEI-2010-TR-033). Software Engineering Institute, Carnegie Mellon University.

## 4. Narrativa de implementación consolidada

**Planificación de la gestión de la calidad.** Durante la preparación del proyecto, E07 formulará el plan de gestión de la calidad de EmergAlert, tomando como entradas las necesidades de los interesados, los requisitos funcionales y no funcionales y las condiciones establecidas para el piloto en Cali (**ISO 6.2.5.3 a.1; CMMI GP 2.2**). Este plan establecerá los objetivos de calidad, los procedimientos para gestionarlos y los mecanismos para revisar sus resultados durante los incrementos.

Los objetivos estarán relacionados con las características de calidad definidas para EmergAlert: rendimiento, disponibilidad, seguridad, accesibilidad, usabilidad y mantenibilidad. Los criterios de evaluación se fundamentarán en los requisitos establecidos, utilizando las referencias normativas adoptadas en el modelo verbal, sin introducir nuevos umbrales de aceptación (**ISO a.3**).

**Responsabilidades y recursos.** Como parte de la planificación, se definirán los responsables de gestionar la calidad, revisar los resultados de las evaluaciones y coordinar las mejoras identificadas (**ISO a.2; CMMI GP 2.4**). Para ello, se considerarán los roles identificados en el análisis de interesados, incluido el analista de calidad / mejora continua. Las asignaciones individuales se establecerán en el propio plan.

También se identificarán los recursos y la información necesarios para ejecutar las actividades previstas, coordinando su disponibilidad con los procesos de planificación y apoyo (**ISO a.4; CMMI GP 2.3**). El plan se mantendrá bajo control de configuración mediante A05, conservando sus revisiones y modificaciones (**CMMI GP 2.6**).

**Evaluación y retroalimentación.** Durante los tres incrementos funcionales, E07 recibirá los resultados de A08 — Aseguramiento de la calidad y los utilizará para determinar si los procedimientos y criterios establecidos están contribuyendo al cumplimiento de los objetivos (**ISO b.1**).

Asimismo, los resultados de T11 — Validación y la retroalimentación de los interesados permitirán evaluar la satisfacción respecto al producto y detectar necesidades de mejora (**ISO b.2; CMMI GP 2.7**).

Se contemplarán revisiones durante los incrementos para analizar el cumplimiento de los procedimientos de calidad y el estado de las mejoras identificadas (**ISO b.3 y b.4**). Estas actividades serán complementarias al seguimiento de A02, que evaluará las desviaciones respecto a los planes generales del proyecto.

**Ejemplo de aplicación.** Se considera un escenario hipotético durante el incremento 2: las pruebas de rendimiento de las alertas geolocalizadas evidencian que los tiempos de respuesta superan el límite establecido en los requisitos de calidad.

Los resultados serían registrados por los procesos correspondientes y comunicados a E07. A partir de ellos, se revisaría si los criterios y procedimientos de calidad establecidos fueron suficientes para detectar oportunamente el incumplimiento (**ISO b.1 y b.3**).

Si se identifica la necesidad de una mejora, E07 planificaría las acciones pertinentes (**ISO c.1**) y coordinaría su tratamiento con A02 y los procesos técnicos involucrados. El resultado de nuevas evaluaciones permitiría determinar si las acciones fueron efectivas y si es necesario actualizar el plan de gestión de la calidad (**ISO b.4 y c.3; CMMI GP 2.8**).

De manera preventiva, E07 también podrá utilizar los resultados de A04 — Gestión de riesgos para planificar medidas que reduzcan la probabilidad de incumplimiento de los objetivos de calidad (**ISO c.2**).

Este ejemplo representa un escenario hipotético de aplicación, no un incumplimiento comprobado de EmergAlert.

**Resultado y alcance.** En esta entrega se establece el tailoring de E07 y se define que su principal producto será el plan de gestión de la calidad. La ejecución de las evaluaciones, el análisis de resultados y la gestión de acciones correctivas y preventivas se realizarán durante los incrementos correspondientes.

La finalidad es mantener la calidad como un objetivo gestionado durante todo el ciclo de vida, sin duplicar las responsabilidades de aseguramiento, medición, verificación, validación y control del proyecto.
