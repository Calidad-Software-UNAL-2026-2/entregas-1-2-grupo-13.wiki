# Entrega 2 · Paso 2a — Calidad en uso

> **Tipo de documento:** página de trabajo del equipo. La calidad en uso se evalúa considerando un usuario, una tarea y un contexto determinados, conforme al modelo ISO/IEC 25010:2011 y las medidas ISO/IEC 25022:2016.

## 1. Escenarios de uso

Los escenarios se definieron a partir de los actores de [[02b-Actores]], las necesidades del negocio y los interesados, y los requisitos funcionales y de interfaz de EmergAlert. Se emplean situaciones simuladas de emergencia para evaluar el uso de la plataforma sin generar alertas reales.

| Escenario | Actor | Tarea | Condiciones |
|---|---|---|---|
| **ESC-01** | Ciudadano (usuario de la app) | Consultar una alerta geolocalizada e identificar correctamente el tipo de emergencia y su ubicación o área de afectación. | Dispositivo Android o iOS con conexión a internet y ubicación autorizada, dentro del piloto de Cali. Se presenta una alerta ficticia mientras se simula una situación de urgencia. |
| **ESC-02** | Ciudadano (usuario de la app) | Registrar y enviar un reporte ciudadano con su ubicación, tipo de emergencia, tipo de afectación y gravedad preliminar. | Aplicación móvil con conectividad y permisos de ubicación. El participante reporta una emergencia ficticia sin ayuda. El reporte queda pendiente de validación y no genera una alerta pública. |
| **ESC-03** | Ciudadano con discapacidad | Consultar y comprender una alerta utilizando las funciones de accesibilidad pertinentes a sus necesidades. | Dispositivo móvil compatible con tecnologías de asistencia, como lector de pantalla o ampliación de texto. La actividad se desarrolla con conectividad disponible y un evento simulado. |
| **ESC-04** | Administrador del sistema | Revisar y validar o descartar un reporte ciudadano, consultando su ubicación, gravedad y estado. | Panel administrativo con acceso autorizado, conexión a internet y reportes ficticios. Se evalúa la gestión de la información sin afectar alertas reales. |

Los escenarios se concentran en las funcionalidades críticas de consulta de alertas, reporte ciudadano y validación administrativa. ESC-03 permite identificar dificultades de acceso y comprensión que podrían pasar inadvertidas al evaluar únicamente al ciudadano general.

## 2. Selección de características de calidad en uso

Se seleccionan tres características que permiten evaluar directamente si los ciudadanos alcanzan sus objetivos, cuánto esfuerzo requieren y cómo perciben la utilización de EmergAlert.

| Característica | ¿Se incluye? (Sí / No) | Justificación |
|---|---|---|
| **Efectividad** | **Sí** | Los ciudadanos necesitan recibir y comprender información sobre emergencias (N-1, NI-01) y comunicar incidentes correctamente (N-2, NI-02). Se requiere comprobar que puedan completar estas tareas sin asistencia, pues el funcionamiento técnico del sistema no garantiza que alcancen sus objetivos. |
| **Eficiencia** | **Sí** | EmergAlert debe permitir una interacción ágil y sencilla durante situaciones de emergencia (N-11, N-12, NI-21 y NI-22). Se evaluará el tiempo que necesitan los ciudadanos para completar una tarea, diferenciándolo del tiempo de respuesta técnico del producto. |
| **Satisfacción** | **Sí** | Los ciudadanos deben poder utilizar la aplicación de forma sencilla e intuitiva, independientemente de su edad o experiencia tecnológica (N-6, N-11 y NI-21). Además, la evaluación de calidad y la retroalimentación forman parte de los objetivos del proyecto (N-5 y NI-11). Se aprovechará el requisito existente de usabilidad medido mediante SUS. |
| **Ausencia de riesgo** | **No** | La prevención de daños y la protección de la información son fundamentales para EmergAlert (N-1, N-8 y NI-01). Sin embargo, medir directamente la exposición real de las personas a peligros derivados del uso de la aplicación requiere condiciones que no se contemplan en la evaluación inicial del piloto. Los riesgos de interacción se abordarán mediante pruebas funcionales, validación de escenarios críticos y gestión de riesgos, sin afirmar que estas evaluaciones demuestran ausencia de daño real. |
| **Cobertura del contexto** | **No** | EmergAlert busca atender contextos urbanos y rurales y permitir una expansión progresiva (N-6 y N-9). No obstante, el alcance inicial está delimitado al piloto de Cali, con dispositivos Android e iOS y dependencia de conectividad. Se evaluarán contextos definidos, incluidos escenarios de accesibilidad, sin medir todavía el desempeño en todos los contextos adicionales posibles. |

La exclusión de ausencia de riesgo y cobertura del contexto del plan específico de medición no elimina las necesidades relacionadas con seguridad, accesibilidad, conectividad o expansión del sistema.

## 3. Medidas de calidad en uso

Se selecciona una medida de ISO/IEC 25022:2016 por característica. Los umbrales que no provienen de los requisitos existentes se presentan como propuestas para aprobación del equipo.

| Característica | Objetivo (Basili) | Medida 25022 (código y nombre) | Escenario | Métrica y definición operativa | Escala | Umbral y justificación | Características de producto (Paso 1) que la influyen |
|---|---|---|---|---|---|---|---|
| **Efectividad** | Analizar el módulo de reportes ciudadanos de EmergAlert con el propósito de evaluarlo con respecto a la **efectividad**, desde el punto de vista del **ciudadano**, en el contexto de **ESC-02**. | **Ef-1-G — Tasks completed (Tareas completadas)** | ESC-02 | **X = A/B × 100**, donde A es el número de intentos en los que se completa correctamente el reporte sin asistencia y B es el número total de intentos. Se considera correcto cuando el reporte contiene todos los datos requeridos y queda registrado como pendiente de validación. | Razón, porcentaje de 0 a 100 %. | **Propuesta: ≥ 90 %.** Se busca que al menos nueve de cada diez intentos permitan completar correctamente una función esencial. El valor deberá aprobarse antes de realizar la evaluación. | **#92 — Usabilidad; #93 — Fiabilidad.** |
| **Eficiencia** | Analizar el módulo de reportes ciudadanos de EmergAlert con el propósito de evaluarlo con respecto a la **eficiencia**, desde el punto de vista del **ciudadano**, en el contexto de **ESC-02**. | **Ey-1-G — Task time (Tiempo de tarea)** | ESC-02 | **T = tiempo de finalización − tiempo de inicio.** Se mide desde que el usuario comienza a diligenciar el reporte hasta que completa correctamente su envío. Se registra el tiempo de cada intento exitoso y se calcula su mediana; los intentos fallidos se reportan por separado. | Razón, segundos. | **Propuesta: mediana ≤ 120 segundos.** Se busca que el ciudadano pueda reportar una emergencia sin una interacción prolongada. Es un límite de tiempo de uso propuesto, distinto del RNF técnico de respuesta inferior a 2 segundos. | **#92 — Usabilidad; #91 — Eficiencia de desempeño.** |
| **Satisfacción** | Analizar la aplicación móvil EmergAlert con el propósito de evaluarla con respecto a la **satisfacción**, desde el punto de vista del **ciudadano**, en el contexto de **ESC-01 y ESC-02**. | **SUs-1-G — Overall satisfaction (Satisfacción general)** | ESC-01 y ESC-02 | Se aplica el cuestionario **SUS** de diez preguntas, después de ejecutar las tareas. Los ítems impares se califican restando 1 a la respuesta y los pares restando la respuesta de 5. Se suman los resultados y se multiplican por 2,5. Se calcula el promedio de las puntuaciones individuales. | Puntuación SUS de 0 a 100. | **Promedio SUS > 70 puntos.** Se adopta el umbral establecido en el RNF #39 de EmergAlert. | **#92 — Usabilidad; #91 — Eficiencia de desempeño; #93 — Fiabilidad.** |

### Condiciones de evaluación

Las medidas se aplicarán durante pruebas controladas con participantes representativos de los ciudadanos destinatarios de EmergAlert. Se registrarán las condiciones de uso, el dispositivo utilizado, los resultados de las tareas y las dificultades observadas.

Para efectividad y eficiencia se utilizará ESC-02, permitiendo evaluar dos aspectos diferentes de una misma tarea: si el ciudadano consigue enviar correctamente el reporte y cuánto tiempo necesita para hacerlo.

La satisfacción se evaluará después de realizar las tareas de ESC-01 y ESC-02, mediante el cuestionario SUS. Los resultados individuales permitirán identificar diferencias entre participantes, mientras que el promedio se comparará con el umbral definido.

ESC-03 y ESC-04 podrán utilizarse como escenarios complementarios de validación para detectar barreras de accesibilidad y dificultades de gestión administrativa. No se les asigna una medida independiente en esta selección inicial.

### Relación entre calidad de producto y calidad en uso

Las características de producto seleccionadas en el Paso 1 influyen sobre la experiencia de los usuarios, pero su cumplimiento no garantiza automáticamente la calidad en uso.

Por ejemplo, una interfaz puede responder en menos de 2 segundos y, aun así, requerir demasiado tiempo para completar un reporte debido a instrucciones poco claras. De igual manera, una plataforma disponible puede resultar difícil de utilizar para determinadas personas.

Por esta razón, las medidas propuestas evalúan resultados de interacción de usuarios representativos y no únicamente el comportamiento técnico de EmergAlert.

### Estado de los umbrales

El umbral **SUS > 70** proviene del RNF #39 y se considera establecido para el proyecto. Los umbrales de **90 % de tareas completadas** y **120 segundos de mediana de tiempo de tarea** son propuestas para evaluación y aprobación del equipo; no representan resultados obtenidos ni nuevos requisitos aprobados.

## Referencias

- ISO/IEC. (2011). *ISO/IEC 25010:2011 — Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — System and software quality models*.
- ISO/IEC. (2016). *ISO/IEC 25022:2016 — Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Measurement of quality in use*.
- EmergAlert. [[02b-Actores]].
- EmergAlert. [[02c-Necesidades-Negocio]].
- EmergAlert. [[02d-Necesidades-Interesados]].
- EmergAlert. [[02e-Requisitos-Interfaz]].
- EmergAlert. Entrega 2 — Paso 1a: Selección de características de calidad de producto.
