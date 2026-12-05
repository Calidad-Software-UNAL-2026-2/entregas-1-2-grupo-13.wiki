# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

Para EmergAlert, el equipo aborda la estimación de esfuerzos, el cronograma y el presupuesto como la continuación directa de la planificación del Paso 4: allí se definió el proyecto (objetivos, alcance, EDT y modelo de ciclo de vida) y se pospuso, de forma explícita, la actividad de planificar la gestión del proyecto, este paso la desarrolla. El tamaño del trabajo se estima con Análisis de Puntos de Función (FPA) y se contrasta con Planning Poker; la duración de las actividades se estima con PERT y se analiza con ruta crítica y Gantt en la vista Roadmap del Project; y el presupuesto se consolida con reservas de contingencia y de gestión en una curva S (página `06b-Presupuesto-Curva-S`). El tailoring de ISO/IEC/IEEE 12207:2017 (proceso 6.3.1) y de CMMI-DEV v1.3 (área PP) que se desarrolla a continuación declara qué partes de cada norma se aplican y por qué.
Este ejercicio fue liderado por Valentina Leon Beltran, distinta de quien lideró el Paso 5, de modo que, junto con los tres procesos mínimos del Paso 7, cada integrante del equipo realice un ejercicio completo e independiente de tailoring.


> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quien lideró el Paso 5, de modo que — junto con los tres
> (3) procesos mínimos del Paso 7 — cada uno de los cinco integrantes
> del equipo realice un ejercicio completo e independiente de
> *tailoring* de ISO/IEC/IEEE 12207 y CMMI.

## Desarrollo del tailoring

## 1. Introducción
### 1.1 Propósito del documento
Este documento describe cómo se lleva a cabo, bajo criterios normativos, la planificación de la gestión del proyecto: la estimación de esfuerzos, el cronograma y el presupuesto (Paso 6 de la Entrega 1). Toma como insumo la declaración de alcance, la EDT y el modelo de ciclo de vida del Paso 4, el mapa de procesos del Paso 3 y el Registro de Riesgos del Paso 5. Su resultado es la estimación de esfuerzo, el cronograma por hitos y actividades, y el presupuesto con sus reservas, que a su vez son la base para consolidar el Plan para la Dirección del Proyecto (PMP) en el Paso 8.

### 1.2 Documentos complementarios de esta sección

| Página / artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| [[03a-Mapa-Procesos-Caracterizacion]] | Mapa de procesos; A01 (Planificación del proyecto), A02 (Evaluación y control) y A04 (Gestión de riesgos) | Insumo: este proceso se caracteriza como A01; A02 da seguimiento a lo planificado |
| [[04a-Tailoring-Normativo-Planificacion-Proyecto]] | Tailoring del Paso 4 | Antecedente: dejó pospuesta la actividad b) de ISO 6.3.1.3 y CMMI SP 1.4 y SP 2.1 aplicados de forma preliminar |
| [[04b-Declaracion-Alcance]] | Objetivos, restricciones (temporal y económica), alcance y EDT por incrementos | Insumo: la EDT es la base de la estimación por paquetes de trabajo |
| [[04c-Modelo-Ciclo-Vida]] | Modelo iterativo e incremental y distribución por meses (preparación, tres incrementos e integración final) | Insumo: define las etapas y los hitos del cronograma |
| [[05a-Intro-Gestion-Riesgos]] + Issues `riesgo` (#46 a #61) | Estrategia y Registro de Riesgos | Insumo: los tratamientos que requieren tiempo, recursos o costo, y la reserva de contingencia |
| [[06a-Intro-Estimacion]] | Tailoring de la planificación de la gestión | Resultado de este proceso |
| Hoja de cálculo FPA + Planning Poker (adjunta en esta página) | Estimación de esfuerzo | Resultado de la aplicación normativa de este proceso |
| Project, vista *Roadmap* (Issues con label `actividad`) | Hitos, actividades, PERT, ruta crítica y Gantt | Resultado de la aplicación normativa de este proceso |
| [[06b-Presupuesto-Curva-S]] | Presupuesto, reservas y curva S | Resultado de la aplicación normativa de este proceso |

---

## 2. Uso y adaptación de las normas

### 2.1 ISO/IEC/IEEE 12207:2017 — Proceso 6.3.1 Planificación del Proyecto (Project Planning)

**Contexto que justifica la adaptación.** En el Paso 4 se ejecutó la actividad a) (definir el proyecto) y se dejó pospuesta la actividad b). Este paso la desarrolla, de las actividades propuestas en la seccion 6.3.1.3, se ejecutan las tareas de b) que traducen el alcance, la EDT y el modelo de ciclo de vida en un cronograma, un presupuesto, una asignación de roles y una definición de infraestructura y servicios, con profundidad acotada en las adquisiciones y sin consolidar todavía el plan completo, que corresponde al Paso 8. La actividad a) no se repite y la actividad c) queda fuera del alcance de la entrega. Este proceso se encuentra caracterizado como **A01 — Planificación del proyecto** en `03a-Mapa-Procesos-Caracterizacion`.

| Actividad y tarea de 6.3.1.3 | Texto de la norma (fragmento) | Decisión | Justificación |
|---|---|---|---|
| a) Definir el proyecto (tareas 1 a 5) | "Define the project." (p. 39) | **No se repite en este paso** | Se ejecutó íntegramente en el Paso 4 (`04a`, `04b`, `04c`). Sus productos (alcance, EDT y modelo de ciclo de vida) son el insumo de este paso. |
| b) Planificar la gestión del proyecto y la gestión técnica — tarea 1: definir y mantener el cronograma | "Define and maintain a project schedule…" (p. 39) | **Se aplica** | Se necesita convertir la EDT y las etapas del modelo iterativo e incremental en actividades con duración, dependencias e hitos, para verificar que los seis meses son alcanzables. Se apoya en estimaciones PERT, ruta crítica y Gantt. |
| b) tarea 2: definir los criterios de logro de las compuertas de etapa, las fechas de entrega y las dependencias externas | "Define achievement criteria for the life cycle stage decision gates…" (p. 40) | **Se aplica** | El modelo de ciclo de vida exige "criterios de finalización" por incremento. Aquí se fijan los hitos del cierre de cada incremento y se declaran como dependencias externas los servicios del SGC, el IDEAM y notificaciones push. |
| b) tarea 3: definir los costos y planificar un presupuesto | "Define the costs and plan a budget." (p. 40) | **Se aplica** | La restricción económica de `04b` exige operar "dentro del presupuesto aprobado". El presupuesto se construye a partir de las estimaciones de esfuerzo, la infraestructura y las reservas por riesgos. |
| b) tarea 4: definir roles, responsabilidades, rendición de cuentas y autoridades | "Define roles, responsibilities, accountabilities, and authorities." (p. 40) | **Se aplica parcialmente** | Se asigna el trabajo a los integrantes y se define quién responde por cada paquete. No se planifica adquisición de personal ni desarrollo de habilidades: el equipo es fijo|
| b) tarea 5: definir la infraestructura y los servicios requeridos | "Define the infrastructure and services required." (p. 40) | **Se aplica** | EmergAlert depende de nube, notificaciones push, geolocalización y dispositivos de prueba (Android e iOS). Estos recursos determinan costos y capacidad de trabajo. |
| b) tarea 6: planificar la adquisición de materiales y servicios externos | "Plan the acquisition of materials and enabling systems and services…" (p. 40) | **Se aplica parcialmente** | Solo se estima el costo y el momento de necesidad de los servicios externos (nube, notificaciones). No se planifican solicitud, selección de proveedores ni administración de contratos. `[PENDIENTE: definir si E01 — Adquisición forma parte del mapa de procesos; aparece en 04c pero no está caracterizado en 03a.]` |
| b) tarea 7: generar y comunicar un plan de gestión del proyecto y de gestión técnica, incluidas las revisiones | "Generate and communicate a plan for project and technical management…" (p. 40) | **No se aplica en este documento** | La consolidación del plan completo es el objetivo del Paso 8 (PMP, ISO/IEC/IEEE 16326). Este paso entrega sus componentes: estimación, cronograma y presupuesto. |
| c) Activar el proyecto (tareas 1 a 3) | "Activate the project." (p. 40) | **No se aplica** | Supone la aprobación formal de inicio y la ejecución real del plan por una organización, lo cual excede el alcance de esta entrega, centrada en la planificación. |

*Fuente: ISO/IEC/IEEE 12207:2017, cláusula 6.3.1, pp. 38-40.*

### 2.2 CMMI — Objetivo y prácticas genéricas

Se persigue el mismo objetivo genérico que en los Pasos 4 y 5: **GG 2 Institucionalizar un proceso administrado** (*Institutionalize a Managed Process*, CMMI-DEV v1.3, p. 69), con las mismas seis prácticas.

| Práctica genérica | Texto de CMMI-DEV v1.3 (fragmento) | Qué exige | Cómo se cumple en el proyecto |
|---|---|---|---|
| GP 2.2 Planificar el proceso | "Establish and maintain the plan for performing the process." (p. 72) | Definir y mantener un plan para ejecutar el proceso | Se define un plan breve con pasos secuenciales y criterio de salida: estimación de esfuerzo, cronograma, presupuesto y reservas, revisados por el equipo. |
| GP 2.3 Proveer recursos | "Provide adequate resources for performing the process…" (p. 76) | Disponer de los recursos necesarios | GitHub (wiki, Issues y Project con vista *Roadmap*), hoja de cálculo externa para FPA y Planning Poker, tiempo de trabajo del equipo y los artefactos de los Pasos 3 a 5 como insumo. |
| GP 2.4 Asignar responsabilidades | "Assign responsibility and authority for performing the process…" (p. 82) | Designar responsables | Valentina Leon Beltran lidera y coordina el proceso; las responsabilidades por paquete de trabajo se describen en la narrativa de implementación. |
| GP 2.6 Administrar la configuración | "Place selected work products of the process under appropriate levels of control." (p. 88) | Controlar los productos de trabajo | Historial de la wiki, historial de Issues y versionado de la hoja de cálculo. Las estimaciones, el cronograma y el presupuesto quedan como línea base de costo y cronograma. |
| GP 2.7 Identificar e involucrar a los interesados | "Identify and involve the relevant stakeholders of the process as planned." (p. 93) | Determinar interesados y su participación | Los interesados de referencia siguen siendo los de `02b-Actores`. El equipo participa en las sesiones de estimación y el docente/monitor aclara dudas. |
| GP 2.10 Revisar el estado con la alta gerencia | "Review the activities, status, and results of the process with higher level management…" (p. 114) | Revisar con un nivel superior de decisión | El equipo presenta estimaciones, cronograma y presupuesto al docente/monitor (que en el escenario de la licitación cumple el rol de alta gerencia/comité evaluador) antes de consolidarlos. |

*Fuentes: CMMI Product Team (2010), CMMI for Development, Version 1.3 (CMU/SEI-2010-TR-033); Una Introducción a CMMI (Axentia), p. 12.*

### 2.3 CMMI — Área de proceso Planificación del Proyecto (PP)

El propósito de PP es establecer y mantener los planes que definen las actividades del proyecto (CMMI-DEV v1.3, p. 281). Es el área que el Paso 4 aplicó de forma preliminar en SP 1.4 y SP 2.1; aquí se desarrollan con profundidad plena, junto con SP 1.2 y SP 2.4.

| Objetivo / práctica | Aplicación |
|---|---|
| **SG 1 Establecer estimaciones** (*Establish Estimates*, p. 282) | **Aplica** |
| SP 1.1 Estimar el alcance del proyecto (p. 283) | **No se repite:** se ejecutó en el Paso 4 como declaración de alcance y EDT de alto nivel. |
| SP 1.2 Establecer estimaciones de atributos de productos de trabajo y tareas (*Establish Estimates of Work Product and Task Attributes*, p. 284) | **Aplica con profundidad plena:**  el tamaño funcional de los módulos de software se estima mediante el Análisis de Puntos de Función (FPA), tomando como referencia los requisitos funcionales y su relación con los paquetes de trabajo de la EDT. Para los paquetes de trabajo que no representan funcionalidades del software, se utiliza Planning Poker como técnica de estimación del esfuerzo relativo. Los resultados constituyen una entrada para la estimación del esfuerzo, el costo y el cronograma del proyecto. |
| SP 1.3 Definir las fases del ciclo de vida del proyecto (p. 286) | **No se repite:** se ejecutó en el Paso 4 (`04c`). Sus etapas son la base de los hitos del cronograma. |
| SP 1.4 Estimar esfuerzo y costo (*Estimate Effort and Cost*, p. 287) | **Aplica con profundidad plena:** se transforma el tamaño en horas y costos con más de un método (FPA y Planning Poker), con su justificación, ya que la práctica desaconseja basarse en un único modelo. Incluye la infraestructura de apoyo. |
| **SG 2 Desarrollar el plan de proyecto** (*Develop a Project Plan*, p. 288) | **Aplica parcialmente** |
| SP 2.1 Establecer el presupuesto y el cronograma (*Establish the Budget and Schedule*, p. 289) | **Aplica con profundidad plena:** se identifican hitos, supuestos, restricciones y dependencias entre tareas, apoyados en PERT y ruta crítica (técnicas que la práctica menciona), y se consolida el presupuesto con curva S. |
| SP 2.2 Identificar los riesgos del proyecto (*Identify Project Risks*, p. 290) | **Aplica parcialmente:** la identificación y el análisis ya se hicieron en el Paso 5. Aquí solo se traducen los tratamientos con efecto en tiempo, recursos o costo a actividades y a la reserva de contingencia. |
| SP 2.3 Planificar la administración de datos del proyecto (p. 291) | **No se aplica:** fuera del alcance de esta entrega. |
| SP 2.4 Planificar los recursos del proyecto (*Plan the Project's Resources*, p. 293) | **Aplica:** se descomponen los paquetes de la EDT en unidades asignables y se determina el personal, las herramientas y los servicios necesarios. |
| SP 2.5 Planificar el conocimiento y las habilidades necesarios (p. 294) | **No se aplica:** no se planifica capacitación (coherente con GP 2.5 no seleccionada). |
| SP 2.6 Planificar la participación de los interesados (p. 295) | **No se aplica:** la gestión de comunicaciones e interesados no forma parte de esta entrega. |
| SP 2.7 Establecer el plan del proyecto (*Establish the Project Plan*, p. 296) | **No se aplica en este paso:** la consolidación formal del plan completo se ejecuta en el Paso 8 (PMP). |
| **SG 3 Obtener el compromiso con el plan** (p. 297) | **No se aplica:** se sustituye por la práctica genérica GP 2.10, más liviana y suficiente para el alcance de este ejercicio. |

*Fuentes: CMMI for Development, Version 1.3, área PP, pp. 281-297; Una Introducción a CMMI (Axentia), pp. 16-17.*

---

## 3. Narrativa de implementación: cómo se lleva a cabo el proceso

### 3.1 Institucionalización: un proceso planificado, con recursos y responsables

Con la declaración de alcance, la EDT y el modelo de ciclo de vida del Paso 4 consolidados y el Registro de Riesgos del Paso 5 disponible, el equipo de EmergAlert aborda la planificación de la gestión como un proceso administrado (GG 2), caracterizado en el mapa de procesos como A01 — Planificación del proyecto. Valentina Leon Beltran redactó en esta página el plan del proceso, con sus etapas —preparar insumos, estimar tamaño y esfuerzo, construir el cronograma, construir el presupuesto, integrar riesgos y revisar—, su orden y el criterio de salida: una estimación contrastada con dos técnicas, un cronograma con ruta crítica y un presupuesto con reservas, revisados con el docente/monitor (GP 2.2 Planificar el proceso). Como recursos, el equipo declaró el repositorio de GitHub (wiki, Issues y Project con la vista *Roadmap*), la hoja de cálculo externa, los artefactos de los Pasos 3 a 5 como insumo y las sesiones de trabajo del equipo (GP 2.3 Proveer recursos).

Las responsabilidades se repartieron así (GP 2.4 Asignar responsabilidades): Valentina Leon Beltran coordinó el proceso, definió la estrategia de estimación y consolidó los resultados; cada integrante del equipo participó en las sesiones de Planning Poker y estimó los paquetes de trabajo de los módulos más cercanos a su trabajo. `[PENDIENTE: confirmar quién construye la hoja de FPA, quién mantiene el cronograma en el Roadmap y quién el presupuesto de 06b.]` Los interesados de referencia siguieron siendo los de `02b-Actores`, por lo que no fue necesario volver a identificarlos (GP 2.7).

### 3.2 Declarar qué partes de las normas se aplican

Antes de producir cualquier artefacto, el equipo dejó por escrito el alcance del proceso en esta entrega, conforme a la sección 2. De ISO/IEC/IEEE 12207:2017, el paso ejecuta las tareas 1, 2, 3 y 5 de la actividad b) (cronograma, criterios de compuertas y dependencias, presupuesto, infraestructura y servicios), aplica de forma acotada las tareas 4 (roles) y 6 (adquisiciones), y difiere al Paso 8 la tarea 7 (plan consolidado). La actividad a) ya se ejecutó en el Paso 4 y la actividad c) queda fuera. Del CMMI, sigue el objetivo genérico GG 2 con las prácticas GP 2.2, 2.3, 2.4, 2.6, 2.7 y 2.10, y del área PP las prácticas SP 1.2, SP 1.4, SP 2.1 y SP 2.4 con profundidad plena, y SP 2.2 de forma parcial. Quedaron fuera, de forma explícita, SG 3, SP 2.3, SP 2.5, SP 2.6, SP 2.7 y GG 3, por las razones de la sección 2.

### 3.3 Estimar el tamaño de los paquetes de trabajo (FPA)

Con el alcance declarado, el equipo aplica la práctica SP 1.2 (estimar atributos de productos de trabajo y tareas), tomando como entrada la EDT de 04b y los `[PENDIENTE: cantidad]` requisitos funcionales distribuidos en los ocho módulos de EmergAlert.Para determinar el tamaño funcional del software se utiliza el Análisis de Puntos de Función (FPA). Se identifican las funciones transaccionales —entradas externas (EI), salidas externas (EO) y consultas externas (EQ)— y las funciones de datos —archivos lógicos internos (ILF) y archivos de interfaz externa (EIF)—.

La complejidad de las funciones se determina mediante el conteo de elementos de datos (DET), archivos referenciados (FTR) y subgrupos lógicos de registros (RET), aplicando las matrices de complejidad y los pesos correspondientes. Posteriormente, se calculan los puntos de función sin ajustar (UFP), se evalúan los 14 factores de ajuste y se obtienen los puntos de función ajustados (FP).Los grupos lógicos compartidos se contabilizan una sola vez y los requisitos que forman parte de una misma función elemental se analizan de manera conjunta, evitando duplicidades. El procedimiento, las justificaciones, los supuestos de conteo y los resultados se documentan en la hoja de cálculo adjunta.

### 3.4 Estimar esfuerzo y costo con una segunda técnica (Planning Poker)

Para obtener una segunda estimación independiente, el equipo ejecutó SP 1.4 (estimar esfuerzo y costo) con Planning Poker: cada integrante estimó de forma individual y simultánea el esfuerzo relativo de cada paquete de trabajo, se discutieron las diferencias grandes y se repitió la ronda hasta converger. Contrastar los resultados de FPA y de Planning Poker, en lugar de depender de un solo modelo, es lo que la práctica recomienda para tener confianza en la estimación. Las discrepancias relevantes entre ambas técnicas se registraron como supuestos, y el rango resultante alimentó el cronograma y el presupuesto. También se incluyó la infraestructura de apoyo (entornos de desarrollo y pruebas, nube y dispositivos Android e iOS). `[COMPLETAR: criterio de conversión de puntos de función y de puntos de historia a horas.]`

### 3.5 Construir el cronograma

Con las estimaciones, el equipo ejecutó la tarea 1 de la actividad b) (definir y mantener el cronograma), apoyada en CMMI SP 2.1. Partió de la distribución por meses de `04c` (preparación en el mes 1, incremento 1 en los meses 2 y 3, incremento 2 en el mes 4, incremento 3 en el mes 5 e integración y evaluación final en el mes 6) y la descompuso en actividades registradas como Issues con la etiqueta `actividad`, con sus predecesoras y sucesoras. A cada actividad se le asignó una estimación PERT (optimista, más probable y pesimista), se calculó la ruta crítica y se representó en el diagrama de Gantt de la vista *Roadmap* del Project. Como supuestos y restricciones quedaron registrados el plazo de seis meses (restricción temporal de `04b`) y la disponibilidad de los datos del SGC y del IDEAM.

Siguiendo la tarea 2 de b), cada cierre de incremento quedó como compuerta de decisión: se avanza al siguiente incremento cuando el incremento tiene sus funcionalidades integradas, verificadas y con los defectos críticos corregidos, criterios que `04c` pide definir. Las dependencias externas (fuentes oficiales, notificaciones push y servicios en la nube) se marcaron como hitos de riesgo, de modo que la integración con las fuentes oficiales se programa de forma temprana. `[COMPLETAR: fechas de hitos y criterios exactos de cada compuerta.]`

### 3.6 Planificar recursos, roles e infraestructura

Con SP 2.4 (planificar los recursos del proyecto) y las tareas 4 y 5 de la actividad b), el equipo descompuso los paquetes de la EDT en unidades asignables y definió quién responde por cada una, qué infraestructura requiere cada etapa (repositorio, entornos de desarrollo y pruebas, nube, servicio de notificaciones y dispositivos Android e iOS) y qué capacidad de trabajo tiene el equipo de cinco integrantes. Como el equipo es fijo y no se adquiere personal ni se planifica capacitación, la tarea 4 se aplicó de forma parcial. Para los servicios externos se estimó únicamente el costo y el mes en que se necesitan (tarea 6 aplicada de forma parcial), sin planificar la selección de proveedores.

### 3.7 Construir el presupuesto e integrar los riesgos

Con la tarea 3 de la actividad b) (definir los costos y planificar un presupuesto) y SP 2.1, el equipo convirtió las horas estimadas en costo de mano de obra, les sumó los costos de infraestructura y servicios externos y consolidó el resultado en el presupuesto de `06b-Presupuesto-Curva-S`, con su curva S. Para integrar los riesgos del Paso 5 aplicó SP 2.2 de forma parcial: tomó del Registro de Riesgos los tratamientos que requieren tiempo, recursos o costo, como la prueba de concepto planificada en el mes 1 para la integración con las fuentes oficiales (#49) y la vigilancia de los cambios de alcance con desviaciones mayores al 15 % (#55), y los costos de nube y de servicios (#57), y los incorporó como actividades del cronograma y como base de la reserva de contingencia. La reserva de gestión cubre las incertidumbres no identificadas. Los criterios y valores de ambas reservas se documentan en `06b`. `[COMPLETAR: método de cálculo de la reserva de contingencia.]`

### 3.8 Revisión con la alta gerencia y línea base

Antes de dar por cerrado el paso, el equipo aplicará GP 2.10 (revisar el estado con la alta gerencia): presentará las estimaciones, el cronograma con su ruta crítica y el presupuesto con sus reservas al docente/monitor, que en el escenario de la licitación representa al comité evaluador, e incorporará los ajustes que surjan. Con ellos, la estimación, el cronograma y el presupuesto quedan como línea base de esfuerzo, cronograma y costo, lo que cumple GP 2.6 (administrar la configuración): cualquier cambio posterior debe quedar registrado en el historial de la wiki o del Issue correspondiente y justificado, no simplemente sobrescrito. El seguimiento de las desviaciones frente a esta línea base se apoya en el proceso A02 — Evaluación y control del proyecto.

### 3.9 Resultado

Al terminar, el equipo habrá ejecutado las tareas 1, 2, 3 y 5 de la actividad b) y de forma acotada las tareas 4 y 6, junto con las prácticas SP 1.2, SP 1.4, SP 2.1 y SP 2.4 de CMMI, y parcialmente SP 2.2. Habrá dejado explícitamente diferidas la tarea 7 (plan consolidado) al Paso 8 y la actividad c) fuera del alcance. Este tailoring deja la base para que el Paso 8 consolide, sin reescribirlos, la estimación, el cronograma y el presupuesto dentro del PMP.

*Fuentes: ISO/IEC/IEEE 12207:2017, cláusula 6.3.1; CMMI for Development, Version 1.3 (CMU/SEI-2010-TR-033), área PP; Una Introducción a CMMI (Axentia); páginas `04a`, `04b`, `04c` y `05a` de esta wiki.*

---


---

## Estimación de esfuerzos (FPA + Planning Poker)

[EmergAlert_Estimacion_Funcional](https://docs.google.com/spreadsheets/d/1TIwkNLcVK1tGG7TMVj8sSfbAUR-Temvs/edit?usp=sharing&ouid=106157340579581574458&rtpof=true&sd=true)

_Desarrollar en una hoja de cálculo externa (Excel/Sheets) y adjuntarla
arrastrándola a este editor. Debajo, agregar la tabla-resumen con los
resultados finales de ambas técnicas._

### Resumen de resultados


| Técnica | Tamaño estimado | Factor de conversión | Esfuerzo estimado (h-persona) | Duración teórica (días laborables) | Observaciones|
| -- | -- | -- | -- | -- | --|
| FPA | 100,98 PF ajustados | 9 h/PF | 908,82 | 22,72 | Método de contraste de la estimación.|
| Planning Poker | 252 SP | 3,62 h/SP | 912,41 | 22,81 | Método seleccionado como base de la estimación del esfuerzo funcional.|

Ambas técnicas se aplicaron exclusivamente al alcance de los 25 requisitos funcionales de EmergAlert. La diferencia entre las estimaciones es de 3,59 horas-persona (0,40 %).
La duración teórica se calculó considerando un equipo de cinco integrantes con una dedicación de ocho horas diarias. No representa la duración definitiva del cronograma.

---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap". El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].
