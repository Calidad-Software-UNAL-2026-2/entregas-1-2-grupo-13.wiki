# Paso 4.4 — Modelo de Ciclo de Vida

_Definición formal del modelo de ciclo de vida del proyecto (p. ej.
cascada, paralelo, iterativo, incremental, etc.), a partir del mapa de
procesos generado en el Paso 3 (ver `docs/mapa-procesos.md`)._

## Modelo seleccionado

**Modelo de ciclo de vida iterativo e incremental.**

Para el desarrollo de EmergAlert se selecciona un modelo de ciclo de vida **iterativo e incremental**, mediante el cual las funcionalidades del sistema se construirán, integrarán, verificarán y validarán progresivamente durante los seis meses previstos para el proyecto.

El enfoque **incremental** permitirá dividir el desarrollo en conjuntos de funcionalidades que se incorporarán progresivamente a una versión integrada del sistema. Por su parte, el enfoque **iterativo** permitirá revisar y mejorar las funcionalidades desarrolladas a partir de los resultados de las pruebas, el análisis técnico y la retroalimentación de los interesados.

Aunque el proyecto contempla una única entrega oficial al Adquiriente / entidad contratante, se producirán incrementos funcionales internos que permitirán evaluar el avance y detectar problemas antes de la entrega final.

## Orden y relación entre los procesos seleccionados

El mapa de procesos elaborado en el Paso 3 contempla **21 procesos de ISO/IEC/IEEE 12207:2017**, distribuidos en tres procesos estratégicos, seis de apoyo y doce clave o misionales.

El mapa representa una secuencia principal de procesos clave, complementada por las contribuciones de los procesos estratégicos y de apoyo. Para adoptar el modelo iterativo e incremental, esta secuencia se utilizará como referencia para cada incremento, permitiendo repetir los procesos necesarios y retroalimentar las actividades anteriores cuando se identifiquen defectos, cambios o necesidades de mejora.

<p align="center"><img width="70%" alt="Secuencia de procesos clave EmergAlert" src="https://github.com/user-attachments/assets/b9c83a58-2b29-4478-916c-a2342c47f8e6" /></p>

**Figura 1. Secuencia principal de los procesos clave de EmergAlert (T02 a T13)**, según la ejecución del workflow `mapa-procesos-flujo-unico` de GitHub Actions; su resultado se documenta en [docs/mapa-procesos.md](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-13/blob/main/docs/mapa-procesos.md). La figura muestra el orden de referencia, que se repite en cada incremento. Los procesos estratégicos y de apoyo no aparecen en el flujo; su relación con los procesos clave se explica a continuación, y la caracterización de los 21 procesos se encuentra en [[03a-Mapa-Procesos-Caracterizacion]].

### 1. Procesos estratégicos

Los procesos estratégicos establecen las condiciones generales bajo las cuales se desarrollará y entregará EmergAlert.

- **E03 — Gestión del modelo de ciclo de vida:** establece la organización del desarrollo en incrementos e iteraciones, los criterios de avance y las condiciones para revisar el modelo. En el mapa de procesos proporciona el modelo de ciclo de vida al proceso T02.
- **E02 — Suministro:** establece los compromisos de entrega y aceptación frente al Adquiriente / entidad contratante. En el mapa se relaciona con T10 — Transición, al proporcionar las condiciones acordadas para preparar la entrega del sistema.
- **E07 — Gestión de la calidad:** establece los objetivos y criterios de calidad que deben cumplirse durante el proyecto. En el mapa proporciona el plan de gestión de la calidad a T11 — Validación y recibe sus resultados como retroalimentación para identificar oportunidades de mejora.

Estos procesos no se ejecutarán únicamente al comienzo del proyecto. Sus resultados se mantendrán vigentes y podrán revisarse cuando los incrementos revelen nuevas necesidades o condiciones que afecten la planificación, los servicios contratados o los objetivos de calidad.

### 2. Procesos de apoyo

Los procesos de apoyo acompañarán transversalmente el desarrollo, proporcionando planificación, control, medición y mecanismos de mejora.

- **A01 — Planificación del proyecto:** proporciona el PMP y el cronograma que orientan la ejecución de los procesos clave, especialmente la definición inicial de necesidades y requisitos (T02). La planificación se actualizará cuando se aprueben modificaciones que afecten los incrementos.
- **A04 — Gestión de riesgos:** identifica y evalúa las incertidumbres del proyecto, como fallos de integración, problemas de geolocalización o incumplimiento de tiempos de respuesta. En el mapa aporta la matriz de riesgos a T04 — Definición de la arquitectura, aunque sus resultados también podrán utilizarse en otras decisiones técnicas.
- **A02 — Evaluación y control del proyecto:** compara el avance real con el plan establecido y define acciones correctivas ante desviaciones. En el mapa, estas acciones contribuyen a T07 — Implementación, permitiendo ajustar las actividades de desarrollo.
- **A08 — Aseguramiento de la calidad:** evalúa el cumplimiento de los procedimientos y criterios establecidos. En el mapa proporciona informes de aseguramiento a T09 — Verificación, contribuyendo a identificar incumplimientos y realizar correcciones.
- **A07 — Medición:** recopila y analiza indicadores de funcionamiento y calidad. En el mapa recibe información de T12 — Operación y proporciona resultados que permiten evaluar el desempeño del sistema y orientar mejoras.
- **A05 — Gestión de la configuración:** controla las versiones del código, la documentación y las configuraciones. En el mapa mantiene una relación de intercambio con T13 — Mantenimiento, que utiliza versiones controladas y produce modificaciones que deben incorporarse al historial de configuración.

En el modelo seleccionado, estos procesos se aplicarán durante los incrementos según las necesidades del proyecto. Esto permitirá que la planificación, la gestión de riesgos, el aseguramiento y la medición acompañen el desarrollo en lugar de concentrarse exclusivamente al inicio o al final.

### 3. Procesos clave o misionales

Los procesos clave conforman la secuencia principal representada en el mapa de procesos. Su aplicación se organizará de la siguiente manera:

**1. Definición de necesidades y requisitos**

El proceso **T02 — Definición de necesidades y requisitos de las partes interesadas** identifica las expectativas y condiciones de uso de ciudadanos, administradores, autoridades y demás interesados.

Sus resultados alimentan **T03 — Definición de requisitos del sistema y del software**, donde estas necesidades se transforman en especificaciones funcionales y no funcionales verificables.

En cada incremento se revisarán y detallarán los requisitos correspondientes a las funcionalidades que se desarrollarán, conservando la trazabilidad con las necesidades originales.

**2. Análisis, arquitectura y diseño**

A partir de los requisitos definidos, **T06 — Análisis del sistema** permite evaluar problemas técnicos y comparar alternativas.

Sus resultados sirven de apoyo para **T04 — Definición de la arquitectura**, donde se establece la organización general de los componentes y sus interfaces.

Posteriormente, **T05 — Definición del diseño** detalla los flujos, estructuras de datos, interfaces y reglas necesarias para implementar las funcionalidades.

Esta relación es importante para EmergAlert porque existen decisiones que deben sustentarse mediante pruebas o análisis, como la selección de destinatarios por áreas geográficas, la integración con las fuentes oficiales de emergencias y el envío masivo de notificaciones.

La arquitectura general se definirá inicialmente y podrá ajustarse de manera controlada cuando las evaluaciones de los incrementos lo requieran.

**3. Implementación e integración**

El proceso **T07 — Implementación** transforma los diseños en componentes ejecutables, desarrollando las funcionalidades previstas para cada incremento.

A continuación, **T08 — Integración** conecta estos componentes con el resto del sistema y con los servicios externos correspondientes.

La integración no se reservará exclusivamente para el final del proyecto. Cada incremento deberá incorporarse a una versión funcional del sistema, permitiendo identificar oportunamente incompatibilidades entre sus componentes.

**4. Verificación y validación**

Mediante **T09 — Verificación**, se comprobará que los componentes y funcionalidades desarrollados cumplan los requisitos especificados.

Por su parte, **T11 — Validación** permitirá evaluar si las funcionalidades satisfacen las necesidades de los interesados en escenarios representativos de uso.

Aunque el mapa presenta la transición (T10) antes de la validación (T11), el modelo seleccionado permitirá realizar validaciones internas sobre los incrementos antes de su despliegue definitivo. La validación final se realizará sobre la solución integrada en las condiciones previstas para el piloto.

Los resultados de verificación y validación podrán generar nuevas iteraciones para corregir defectos, ajustar diseños o precisar requisitos.

**5. Transición, operación y mantenimiento**

Una vez que la versión integrada haya superado las evaluaciones correspondientes, **T10 — Transición** permitirá preparar el entorno del piloto en Cali, realizar el despliegue y formalizar la entrega del sistema.

Posteriormente, **T12 — Operación** permitirá gestionar el funcionamiento de la plataforma, supervisar indicadores y atender las solicitudes e incidencias que se presenten durante el piloto.

Finalmente, **T13 — Mantenimiento** permitirá realizar correcciones y modificaciones controladas para conservar el funcionamiento del sistema.

Estos procesos se concentran principalmente en la preparación y ejecución del piloto, aunque las actividades de mantenimiento podrán aplicarse a versiones internas cuando se detecten defectos que requieran corrección.

### 4. Aplicación de las iteraciones y los incrementos

La secuencia de procesos clave presentada en el mapa no se interpretará como un recorrido único e irreversible.

Cada incremento utilizará los procesos necesarios para definir, diseñar, construir, integrar, verificar y validar las funcionalidades correspondientes. Cuando los resultados de las pruebas o revisiones evidencien problemas, se retornará a los procesos afectados para realizar los ajustes necesarios.

Por ejemplo:

- Una falla detectada en **T09 — Verificación** puede requerir regresar a **T07 — Implementación**.
- Un problema arquitectónico identificado en **T06 — Análisis del sistema** puede requerir revisar **T04 — Definición de la arquitectura**.
- Una necesidad no satisfecha durante **T11 — Validación** puede requerir modificar los requisitos definidos en **T02 o T03**.

Estas relaciones de retroalimentación complementan las conexiones representadas en el mapa de procesos del Paso 3 y permiten materializar el carácter iterativo del modelo.

Para EmergAlert se propone la siguiente organización general:

| Etapa | Período estimado | Resultado esperado |
|---|---|---|
| Preparación | Mes 1 | Requisitos prioritarios, arquitectura inicial y evaluación de riesgos e integraciones críticas. |
| Incremento 1 | Meses 2 y 3 | Funcionalidades de reportes ciudadanos, geolocalización y gestión administrativa. |
| Incremento 2 | Mes 4 | Integración de información oficial y funcionalidades de alertas geolocalizadas. |
| Incremento 3 | Mes 5 | Priorización de reportes, estadísticas, PQRS y refinamiento de funcionalidades y atributos de calidad. |
| Integración y evaluación final | Mes 6 | Sistema integrado, verificado y validado, preparado para la transición al piloto. |

Esta distribución constituye una propuesta de planificación y podrá ajustarse mediante los procesos A01 — Planificación y A02 — Evaluación y control.

Las integraciones críticas y los requisitos transversales de calidad deberán evaluarse desde las primeras etapas, aunque su implementación completa esté prevista para incrementos posteriores.

## Justificación

_(por qué este modelo se adapta al dominio y alcance del proyecto)_

### 1. Adecuación al dominio y alcance de EmergAlert

El modelo iterativo e incremental se selecciona porque permite equilibrar las necesidades de desarrollo, integración y evaluación de una plataforma destinada a comunicar información crítica durante situaciones de emergencia.

EmergAlert contempla funcionalidades que pueden organizarse progresivamente, como el reporte de emergencias, su validación, la gestión administrativa, la integración con fuentes oficiales, las alertas geolocalizadas y los mecanismos de priorización.

Sin embargo, estas funcionalidades presentan dependencias técnicas importantes. El sistema requiere interactuar con los servicios de información del SGC y del IDEAM, los mecanismos de geolocalización, las notificaciones push y la infraestructura en la nube.

Además, establece requisitos exigentes de calidad, como disponibilidad del 99,9 %, tiempos de respuesta inferiores a 2 segundos bajo las condiciones especificadas, accesibilidad, seguridad y capacidad para soportar incrementos extraordinarios de demanda.

Estas características hacen conveniente comprobar la viabilidad y el cumplimiento de los requisitos desde etapas tempranas, sin esperar a que todos los componentes estén completamente implementados.

El modelo incremental permitirá obtener versiones internas progresivamente más completas, mientras que el enfoque iterativo facilitará corregir defectos y ajustar decisiones a partir de los resultados obtenidos.

La existencia de una única entrega final no contradice este enfoque, ya que **los incrementos constituyen resultados internos de desarrollo y evaluación, no necesariamente entregas oficiales al adquiriente**.

### 2. Ventajas del modelo seleccionado

- **Detección temprana de problemas técnicos:** permite comprobar progresivamente las integraciones con fuentes oficiales y servicios externos, reduciendo la posibilidad de descubrir incompatibilidades importantes al finalizar el proyecto.
- **Evaluación continua de la calidad:** facilita ejecutar pruebas de rendimiento, seguridad, disponibilidad, accesibilidad y funcionamiento durante el desarrollo, en lugar de concentrarlas exclusivamente en las etapas finales.
- **Flexibilidad controlada ante cambios:** permite ajustar requisitos, diseños y componentes cuando las evaluaciones identifiquen necesidades no satisfechas, manteniendo el control mediante los procesos de configuración y seguimiento seleccionados.
- **Reducción progresiva de riesgos:** permite evaluar primero las decisiones técnicas más inciertas y utilizar los resultados para orientar los incrementos posteriores.
- **Resultados funcionales intermedios:** facilita evaluar el progreso mediante componentes integrados y funcionales, aunque se realice una sola entrega oficial.
- **Compatibilidad con el tailoring:** permite aplicar los procesos estratégicos y de apoyo transversalmente, mientras los procesos clave se ejecutan de forma recurrente según las necesidades de cada incremento.

### 3. Desventajas y medidas para controlarlas

El modelo seleccionado también presenta limitaciones que deben considerarse durante la planificación.

| Desventaja | Consecuencia para EmergAlert | Medida de control |
|---|---|---|
| Mayor esfuerzo de integración y pruebas | Cada incremento requiere comprobar su compatibilidad con los componentes existentes. | Planificar pruebas de integración y regresión utilizando T08 y T09. |
| Posibilidad de retrabajo | Los ajustes de una iteración pueden afectar funcionalidades desarrolladas anteriormente. | Mantener trazabilidad de requisitos y controlar cambios mediante A05. |
| Dependencia de una arquitectura inicial adecuada | Una arquitectura deficiente puede dificultar la incorporación de nuevos incrementos. | Evaluar las decisiones críticas mediante T06 antes de consolidar la arquitectura. |
| Dificultad para controlar cambios frecuentes | Las modificaciones pueden afectar el cronograma de seis meses. | Priorizar los requisitos y controlar el alcance mediante A01 y A02. |
| Necesidad de coordinación continua | Los incrementos requieren comunicación y seguimiento entre los integrantes del equipo. | Definir responsabilidades, entregables y criterios de finalización para cada incremento. |
| Sobrecarga de documentación y evaluación | Repetir actividades sin adaptación puede consumir recursos innecesarios. | Aplicar los procesos seleccionados de manera proporcional al alcance y riesgo de cada incremento. |

Estas medidas permiten aprovechar las ventajas del modelo sin perder el control del plazo, la calidad y los recursos disponibles.

### 4. Comparación con otros modelos de ciclo de vida

**Modelo en cascada**

El modelo en cascada representa una alternativa viable porque EmergAlert tiene un alcance inicial definido, una duración limitada y una única entrega oficial.

Sin embargo, una entrega única no exige que el desarrollo sea completamente secuencial.

En EmergAlert todavía existen incertidumbres relacionadas con las integraciones externas, los criterios geográficos de notificación y el cumplimiento de los requisitos de rendimiento. Aunque cascada permite planificar pruebas tempranas, su estructura secuencial clásica no favorece tanto la incorporación sistemática de resultados funcionales y su refinamiento durante el desarrollo.

Por esta razón, se prefiere el modelo iterativo e incremental, que permite integrar y evaluar componentes progresivamente antes de la entrega definitiva.

**Modelo en V**

El modelo en V resulta atractivo por su énfasis en la relación entre requisitos y actividades de verificación y validación, especialmente importante para los requisitos de calidad de EmergAlert.

No obstante, su aplicación clásica conserva una estructura predominantemente secuencial que puede dificultar la incorporación de cambios significativos durante el desarrollo.

El modelo seleccionado permite mantener la trazabilidad entre requisitos y pruebas mediante T03, T09 y T11, ejecutando estas actividades en diferentes incrementos. Así, se conservan las ventajas de planificación de pruebas del modelo en V sin depender de un único recorrido secuencial.

**Modelo en espiral**

El modelo en espiral ofrece ventajas importantes para proyectos con riesgos técnicos elevados, debido a que organiza sus ciclos alrededor de la identificación, evaluación y reducción de riesgos.

En EmergAlert existen riesgos relacionados con la disponibilidad de información oficial, la entrega de notificaciones, la protección de datos y la escalabilidad. Sin embargo, aplicar formalmente un modelo en espiral completo podría introducir una complejidad de gestión considerable para un proyecto de seis meses.

El enfoque iterativo e incremental permite atender estas incertidumbres mediante evaluaciones tempranas y la aplicación continua de A04 — Gestión de riesgos, sin convertir el análisis formal de riesgos en el eje organizador de todos los ciclos de desarrollo.

**Desarrollo ágil y Scrum**

Los enfoques ágiles son compatibles con el desarrollo iterativo e incremental, por lo que no representan necesariamente alternativas excluyentes.

Scrum podría utilizarse para organizar la ejecución mediante períodos cortos de trabajo y revisiones frecuentes, pero incorporarlo formalmente supondría adoptar reglas y responsabilidades adicionales que no son necesarias para definir el modelo de ciclo de vida.

En consecuencia, se selecciona el enfoque iterativo e incremental como estructura general, manteniendo la posibilidad de utilizar prácticas ágiles de planificación y retroalimentación sin introducir nuevos roles en el proyecto.

**Modelo basado en prototipos**

El desarrollo mediante prototipos permite explorar requisitos y evaluar tempranamente interfaces y funcionalidades.

En EmergAlert puede resultar útil para comprobar la facilidad de uso de la aplicación móvil, la comprensión de las alertas y los procedimientos de reporte ciudadano.

Sin embargo, el prototipado por sí solo no proporciona una estructura suficiente para organizar todos los procesos seleccionados, especialmente integración, transición, operación y mantenimiento.

Por ello, se utilizará como una técnica complementaria dentro de las iteraciones cuando sea necesario evaluar requisitos o alternativas de diseño.

### 5. Conclusión de la selección

La selección del modelo iterativo e incremental no se fundamenta únicamente en su flexibilidad, sino en su capacidad para atender las características específicas de EmergAlert: dependencias tecnológicas externas, requisitos exigentes de calidad, necesidad de verificar funcionalidades críticas y un plazo de desarrollo limitado.

Aunque otros modelos presentan ventajas relevantes, el enfoque seleccionado permite combinar la planificación y trazabilidad de los modelos secuenciales con la evaluación progresiva, la gestión continua de riesgos y el refinamiento de las funcionalidades.

Su aplicación resulta coherente con el mapa de procesos del Paso 3 y con el tailoring realizado sobre ISO/IEC/IEEE 12207:2017, siempre que el equipo establezca incrementos internos verificables, criterios de finalización y mecanismos de retroalimentación.

De esta manera, EmergAlert podrá avanzar hacia una **única entrega final del piloto en Cali**, respaldada por un proceso de construcción, integración y evaluación progresiva que reduzca los riesgos asociados al funcionamiento de la plataforma.
