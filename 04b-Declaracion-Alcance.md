# Paso 4.1-4.2 — Declaración de Alcance, EDT y Entregables

## 1. Objetivos del proyecto

| Objetivo | Descripción |
| -------- | ----------- |
| Objetivo general    | Desarrollar y validar, en un período estimado de seis meses, un sistema de alertas y gestión de emergencias para la ciudad de Cali, Colombia, mediante una aplicación móvil para Android e iOS que permita informar oportunamente a los ciudadanos sobre situaciones de riesgo según su ubicación, facilitar el reporte de emergencias y apoyar su gestión por las autoridades competentes, considerando criterios de seguridad, accesibilidad, confiabilidad y escalabilidad.|
| Objetivo específico 1 | Garantizar la comunicación oportuna y geográficamente pertinente de las alertas de emergencia, utilizando información de fuentes oficiales como el Servicio Geológico Colombiano (SGC) y el IDEAM, para informar a los ciudadanos que se encuentren dentro de las áreas potencialmente afectadas.|
| Objetivo específico 2|Facilitar la comunicación bidireccional entre ciudadanos y autoridades competentes, permitiendo el reporte de emergencias, el seguimiento de su estado y la presentación de peticiones, quejas, reclamos y sugerencias (PQRS), con el fin de promover la participación ciudadana y mejorar el flujo de información. |
|Objetivo específico 3	|Fortalecer la gestión y priorización de emergencias, proporcionando a las autoridades herramientas para validar reportes ciudadanos, identificar posibles duplicados, administrar alertas públicas y consultar información relevante según la ubicación, el tipo y la gravedad de los eventos.|
|Objetivo específico 4|	Favorecer el seguimiento y la evaluación de la gestión de emergencias, mediante estadísticas e indicadores que permitan analizar los reportes recibidos, las alertas emitidas y los tiempos de gestión, con el propósito de apoyar la toma de decisiones y la mejora continua del servicio.|
## 2. Restricciones del proyecto

| Tipo | Restricción |
| ---- | ----------- |
| Temporal| El desarrollo y la validación de EmergAlert deberán realizarse dentro de un período estimado de seis meses, cumpliendo los entregables y actividades establecidos en la planificación del proyecto.|
|Geográfica	|La implementación inicial del sistema estará limitada a la ciudad de Cali, Colombia, como zona piloto. La expansión a otras regiones del país quedará fuera del alcance de esta primera etapa.|
|Económica	|El proyecto deberá desarrollarse dentro del presupuesto aprobado, considerando los recursos humanos, tecnológicos y financieros disponibles.|
|Tecnológica	|La aplicación deberá ser compatible con dispositivos Android e iOS y ajustarse a las capacidades y restricciones de ambos sistemas operativos.|
|Dependencia de fuentes externas	|La identificación de emergencias y sus áreas de afectación dependerá de la disponibilidad, actualización y precisión de la información proporcionada por fuentes oficiales como el Servicio Geológico Colombiano (SGC) y el IDEAM.|
|Operativa — Geolocalización|La recepción de alertas geolocalizadas dependerá de la disponibilidad de la ubicación del ciudadano. Si el usuario desactiva este permiso, EmergAlert no podrá determinar si se encuentra dentro de una zona de afectación y deberá advertirle que no recibirá alertas basadas en su ubicación.|
|Operativa — Notificaciones|La recepción de notificaciones push estará condicionada a los permisos del dispositivo y a la disponibilidad de conexión con los servicios de notificación. Si el usuario desactiva estos permisos, no podrá recibir avisos de emergencia mediante notificaciones push.|
|Operativa — Validación de reportes|Los reportes realizados por ciudadanos no podrán generar automáticamente alertas públicas sin validación de las autoridades o administradores autorizados, salvo que la emergencia ya haya sido identificada mediante fuentes oficiales.|
|Legal y de seguridad|El tratamiento de datos personales y de ubicación deberá cumplir la legislación colombiana aplicable, especialmente la Ley 1581 de 2012, garantizando la protección de la información y el acceso según los permisos de cada usuario.|

## 3. Qué entra en el alcance

El proyecto contempla las siguientes funcionalidades y capacidades:

### 3.1. Aplicación móvil para ciudadanos

Desarrollo de una aplicación móvil compatible con dispositivos Android e iOS, a través de la cual los ciudadanos podrán recibir alertas de emergencia, reportar incidentes y acceder a la información y los servicios disponibles en la plataforma.

### 3.2. Gestión de alertas de emergencias

El sistema permitirá generar y distribuir alertas relacionadas exclusivamente con cuatro tipos de desastres naturales: terremotos, incendios forestales, deslizamientos y crecientes súbitas.

La información de estas emergencias procederá de fuentes oficiales, específicamente el Servicio Geológico Colombiano (SGC) y el Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM), así como de reportes realizados por los ciudadanos.

Las alertas provenientes de las entidades oficiales se considerarán validadas por su fuente y podrán publicarse sin revisión adicional. Las emergencias reportadas por ciudadanos requerirán validación y aprobación administrativa antes de generar alertas públicas.

### 3.3. Sistema de geolocalización y distribución de alertas

Se implementará un sistema que utilice los servicios de geolocalización de los dispositivos móviles para determinar qué ciudadanos deben recibir alertas según su ubicación.

La identificación de los destinatarios se realizará considerando las áreas de afectación de las emergencias, representadas mediante radios o polígonos geográficos. Adicionalmente, se empleará la proximidad euclidiana respecto al foco del incidente como criterio para determinar la urgencia en la distribución de las alertas.

### 3.4. Notificaciones y comunicación en tiempo real

La plataforma permitirá enviar notificaciones push a los dispositivos móviles de los ciudadanos ubicados en las zonas de afectación.

Asimismo, facilitará la comunicación bidireccional entre los usuarios y las autoridades competentes, permitiendo transmitir reportes e información relacionada con las emergencias.

La estructura de las alertas tomará como referencia los principios del estándar Common Alerting Protocol (CAP 1.2).

### 3.5. Reporte ciudadano de emergencias

Los ciudadanos podrán registrar reportes indicando la ubicación geográfica del incidente, el tipo de emergencia y el tipo de afectación, diferenciando entre directa e indirecta.

Los reportes serán almacenados y puestos a disposición de los administradores o autoridades autorizadas para su revisión.

### 3.6. Validación y administración de reportes

Se desarrollará un panel administrativo que permita consultar, revisar, validar, descartar y actualizar reportes de emergencias.

El sistema contemplará los estados pendiente de validación, confirmado, descartado y finalizado. También permitirá identificar posibles reportes duplicados para apoyar la gestión de incidentes y evitar la difusión de información repetida.

### 3.7. Priorización de reportes ciudadanos

Se implementará un mecanismo de clasificación y priorización de reportes basado en tres criterios: ubicación geográfica, tipo de emergencia y gravedad estimada.

Los ciudadanos podrán indicar una gravedad preliminar, clasificada como baja, media o grave, con apoyo de recursos educativos y guías gráficas disponibles en la plataforma.

Los administradores o autoridades competentes podrán revisar y ajustar esta clasificación durante la validación. La prioridad resultante será presentada en el panel administrativo para apoyar la identificación de situaciones que requieren mayor atención.

### 3.8. Base de datos y gestión de información histórica

Se integrará una base de datos destinada a almacenar y gestionar información relacionada con las emergencias, los reportes ciudadanos, las alertas y sus respectivos estados.

La plataforma permitirá consultar y analizar datos históricos sobre emergencias para apoyar la gestión administrativa y la evaluación del funcionamiento del sistema.

### 3.9. Módulo de estadísticas y evaluación de calidad

Se desarrollará un módulo de estadísticas que permita analizar indicadores relacionados con el uso de la plataforma y la gestión de emergencias, incluyendo reportes recibidos, reportes validados, alertas emitidas y tiempos registrados durante su gestión.

También permitirá evaluar características de calidad como usabilidad, fiabilidad, disponibilidad y rendimiento, tomando como referencia ISO/IEC 25010 e ISO/IEC 25019.

Se contempla la aplicación del cuestionario System Usability Scale (SUS) para evaluar la experiencia de los usuarios.

### 3.10. Mecanismo de PQRS

La plataforma incorporará un mecanismo de peticiones, quejas, reclamos y sugerencias mediante el cual los usuarios podrán comunicar dificultades de funcionamiento, formular preguntas y presentar recomendaciones de mejora.

### 3.11. Seguridad y protección de información

Se implementarán mecanismos de autenticación, cifrado y control de acceso según los roles de los usuarios, restringiendo las operaciones de validación, administración y publicación de alertas a los actores autorizados.

El tratamiento de información personal, particularmente los datos de geolocalización, contemplará las disposiciones aplicables de la legislación colombiana y las referencias de seguridad y privacidad establecidas en el modelo verbal.

### 3.12. Requisitos de calidad y funcionamiento

La plataforma deberá desarrollarse considerando los siguientes objetivos:

- Tiempos de respuesta inferiores a dos segundos para la recepción de alertas, las interacciones con la aplicación y la comunicación bidireccional.
- Disponibilidad mínima del 99,9 %.
- Puntuación de usabilidad SUS superior a 70 puntos.
- Clasificación y presentación de reportes graves en el panel administrativo en menos de dos segundos.
- Tiempo promedio de diagnóstico y corrección de defectos del software no superior a 24 horas.
- Capacidad de escalabilidad ante el crecimiento de usuarios y los incrementos extraordinarios de demanda durante emergencias.
- Accesibilidad e interfaces intuitivas, considerando las necesidades de personas con discapacidad.
- Arquitectura modular, documentada y mantenible.

## 4. Qué NO entra en el alcance

De acuerdo con los límites establecidos en el modelo verbal, se identifican las siguientes exclusiones:

### 4.1. Implementación inicial fuera de Cali

El despliegue operativo inicial en otras ciudades o regiones de Colombia no forma parte del piloto. La expansión nacional se contempla como una meta futura del proyecto.

### 4.2. Gestión de tipos de emergencias no delimitados

El proyecto no contempla inicialmente la gestión de emergencias distintas de terremotos, incendios forestales, deslizamientos y crecientes súbitas.

Aunque el modelo verbal menciona otras posibles situaciones de emergencia, estas no forman parte de las cuatro categorías establecidas para el piloto.

### 4.3. Desarrollo de un sistema propio de posicionamiento geográfico

EmergAlert no desarrollará una tecnología de posicionamiento independiente. Utilizará los servicios de geolocalización disponibles en los dispositivos móviles para obtener la información geográfica requerida por sus funcionalidades.

### 4.4. Publicación automática de alertas a partir de reportes ciudadanos no validados

Los reportes realizados por ciudadanos no producirán automáticamente alertas públicas cuando correspondan a emergencias no identificadas por las fuentes oficiales.

Su publicación estará condicionada a la validación y aprobación de administradores o autoridades competentes autorizadas.

### 4.5. Sustitución de las decisiones de las autoridades competentes

El sistema de clasificación y priorización de reportes no reemplazará los procedimientos de validación ni las decisiones de las autoridades responsables.

EmergAlert proporcionará información organizada y prioridades preliminares para apoyar la toma de decisiones, pero la determinación administrativa sobre los reportes permanecerá bajo responsabilidad de los actores autorizados.

### 4.6. Ejecución y coordinación operativa de la atención de emergencias

El proyecto no contempla ejecutar directamente las acciones de respuesta ante emergencias, como rescates, evacuaciones, desplazamiento de personal o asignación efectiva de recursos de atención.

La responsabilidad funcional de EmergAlert se concentra en la comunicación, clasificación, validación, publicación y gestión de información. El tiempo de atención operativa por parte de las autoridades se diferencia expresamente del tiempo de procesamiento de la plataforma.

### 4.7. Garantía de funcionamiento de servicios e infraestructura externos

Las interrupciones ocasionadas exclusivamente por fallos de conectividad de los usuarios, indisponibilidad de servicios de terceros o problemas de infraestructura ajenos al software no se incluirán en las incidencias atribuibles a defectos propios de EmergAlert para el cálculo del tiempo promedio de diagnóstico y corrección.

Esta exclusión no elimina los requisitos de disponibilidad y rendimiento establecidos para la plataforma.

### 4.8. Infraestructura Fisica TI

Facilitará el acceso a personas de zonas rurales que no tienen medios directos para comnicarse con las autoridades competentes, el alcance es una plataforma que les bridara un portal para comunicarse, no infraestructura 4G/5G o formas alternativas sin intertet para aquellas personas en zonas sin cobertura por empresas que prestan estos servicios.

> Los criterios de aceptación y las exclusiones no se redactan como
> secciones separadas: quedan cubiertos implícitamente por los

> requisitos no funcionales y por lo declarado aquí como fuera de alcance.

## 5. EDT / WBS

_Herramienta libre (diagrams.net, PowerPoint, Excel, a mano, etc.).
Arrastra la imagen/captura directamente a este editor — GitHub la sube
y genera el enlace automáticamente._

<!-- Arrastra aquí la imagen del EDT -->
<img width="1674" height="812" alt="EDT- Calidad de software drawio" src="https://github.com/user-attachments/assets/5ed588ce-8102-46bb-954c-deca26fb2a06" />


## 6. Índice de entregables del proyecto

A continuación se enumeran todos los artefactos que componen este proyecto, dónde viven y qué contienen, a modo de índice rápido de todo el repositorio.

| Artefacto                                         | Ubicación                                                                                          | Contenido, según la rúbrica                                                                                                                                                                                                                |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Extensión del modelo verbal                       | Wiki: `01-Extension-Modelo-Verbal`                                                                 | Funcionalidad adicional no contemplada explícitamente en el enunciado, junto con el requisito de calidad asociado, señaladas como decisión del equipo.                                                                                     |
| Tailoring de requisitos (referencia)              | Wiki: `02a-Tailoring-Normativo-Requisitos`                                                         | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI, articulado con BABOK v3, para el proceso de requisitos. Material de referencia, no es un entregable evaluable por sí mismo.                                                  |
| Actores                                           | Wiki: `02b-Actores`                                                                                | Actores y roles mencionados o inferibles del modelo verbal y de su extensión.                                                                                                                                                              |
| Necesidades del negocio                           | Wiki: `02c-Necesidades-Negocio`                                                                    | El porqué de alto nivel del proyecto: qué problema de negocio resuelve.                                                                                                                                                                    |
| Necesidades de los interesados                    | Wiki: `02d-Necesidades-Interesados`                                                                | Necesidades derivadas de los actores y de las necesidades de negocio: qué requiere cada actor para que la necesidad de negocio se satisfaga.                                                                                               |
| Requisitos de interfaz                            | Wiki: `02e-Requisitos-Interfaz`                                                                    | Interacciones con otros sistemas o servicios mencionados o inferidos (APIs, pasarelas de pago, notificaciones, etc.).                                                                                                                      |
| Requisitos funcionales/no funcionales             | Issues: módulos (`tipo:modulo`, issues padre) y requisitos (`tipo:funcional` / `tipo:no-funcional`, sub-issues) + Project, vista **Registro de Requisitos** | Requisitos de solución: funcionales, agrupados por módulo del sistema, y no funcionales.                                                                                                                                                   |
| Mapa de procesos (completo)                       | Wiki: `03a-Mapa-Procesos-Caracterizacion`                                                           | Selección justificada de los procesos del ciclo de vida (estratégicos, de apoyo y clave), con su desglose de Entradas, Actividades, Salidas y Recursos, y el diagrama del mapa de procesos resultante.                                     |
| Mapa de procesos (clave, generado)                | `docs/mapa-procesos.md`                                                                            | Representación interactiva, generada por el workflow de GitHub Actions, de las Entradas, Actividades, Salidas y Recursos de los procesos clave seleccionados.                                                                              |
| Tailoring de planificación (referencia)           | Wiki: `04a-Tailoring-Normativo-Planificacion-Proyecto`                                             | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI para el proceso de planificación del proyecto. Material de referencia, no es un entregable evaluable por sí mismo.                                                            |
| Alcance, EDT y entregables                        | Wiki: `04b-Declaracion-Alcance`                                                                    | Objetivos, restricciones, declaración de alcance (qué entra y qué no entra en el proyecto) y Estructura de Desglose del Trabajo (EDT/WBS), con su diagrama correspondiente.                                                                |
| Modelo de ciclo de vida                           | Wiki: `04c-Modelo-Ciclo-Vida`                                                                      | Definición formal y justificada del modelo de ciclo de vida del proyecto, a partir del mapa de procesos del Paso 3, con su representación gráfica.                                                                                         |
| Introducción a gestión de riesgos                 | Wiki: `05a-Intro-Gestion-Riesgos`                                                                   | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la gestión de riesgos, con cita textual de las cláusulas seleccionadas, e introducción de cómo el equipo la abordará.                                                                  |
| Registro de riesgos                               | Issues (label `riesgo`) + Project, vista **Registro de Riesgos**                                   | Riesgos identificados, documentados con causa, efecto, responsable, análisis cualitativo (probabilidad × impacto) y plan de acción, consolidados como línea base de riesgos del proyecto.                                                  |
| Introducción a estimación + FPA/Planning Poker    | Wiki: `06a-Intro-Estimacion`                                                                        | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la estimación, el cronograma y el presupuesto, con cita textual de las cláusulas seleccionadas; estimación de esfuerzos mediante Análisis de Puntos de Función (FPA) y Planning Poker. |
| Cronograma, PERT y ruta crítica                   | Issues (label `actividad`) + Project, vista **Roadmap**                                            | Cronograma por hitos y actividades, con estimación PERT (optimista, más probable, pesimista), análisis de ruta crítica y diagrama de Gantt.                                                                                                |
| Presupuesto y curva S                             | Wiki: `06b-Presupuesto-Curva-S`                                                                     | Presupuesto con reservas de contingencia y de gestión, integrado en una tabla o gráfico de curva S.                                                                                                                                        |
| Aplicación normativa (identificación y selección) | Wiki: `07a-Aplicacion-Normativa`                                                                   | Identificación de los procesos involucrados en la gestión de calidad, riesgos y ruta crítica, y selección justificada de un mínimo de tres procesos críticos, siguiendo el principio de Pareto.                                            |
| Caracterización de procesos (una por proceso)     | Wiki: `07b-Molde-Caracterizacion-Proceso` (molde, no se modifica) y una página por proceso (`07c-Proceso-<Nombre>`, `07d-Proceso-<Nombre>`, ...)                  | Caracterización de cada proceso seleccionado según ISO/IEC/IEEE 12207 y CMMI, con cita textual de cada cláusula, y narrativa de implementación que integra explícitamente todos los elementos seleccionados.                               |
| PMP                                               | Wiki: `08a-PMP`                                                                                    | Estructura del Plan de Gestión del Proyecto según la ISO 16326:2009, con la cobertura explícita de cada sección de la norma a partir de lo desarrollado en los Pasos 1 a 7.                                                                |
| Contrato                                          | Wiki: `08b-Contrato`                                                                               | Contrato del proyecto, según la forma y estructura explicada en clase.                                                                                                                                                                     |

> **Nota:** cualquier página de wiki nueva que se genere durante el proyecto (por ejemplo, al duplicar el molde de caracterización del Paso 7 para procesos adicionales) debe añadirse **tanto a este índice como a la barra de navegación** (`_Sidebar.md`). Un artefacto que no aparece en ninguno de los dos lugares se considera, a efectos prácticos, inexistente para quien lo califica.
