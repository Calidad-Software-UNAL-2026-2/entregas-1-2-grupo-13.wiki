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

_(explicación detallada, apoyándose en el mapa de procesos del Paso 3)_

El mapa de procesos elaborado en el Paso 3 contempla **22 procesos de ISO/IEC/IEEE 12207:2017**, distribuidos en cuatro procesos estratégicos, seis de apoyo y doce clave o misionales.

El mapa representa una secuencia principal de procesos clave, complementada por las contribuciones de los procesos estratégicos y de apoyo. Para adoptar el modelo iterativo e incremental, esta secuencia se utilizará como referencia para cada incremento, permitiendo repetir los procesos necesarios y retroalimentar las actividades anteriores cuando se identifiquen defectos, cambios o necesidades de mejora.

### 1. Procesos estratégicos

Los procesos estratégicos establecen las condiciones generales bajo las cuales se desarrollará y entregará EmergAlert.

- **E03 — Gestión del modelo de ciclo de vida:** establece la organización del desarrollo en incrementos e iteraciones, los criterios de avance y las condiciones para revisar el modelo. En el mapa de procesos proporciona el modelo de ciclo de vida al proceso T02.
- **E01 — Adquisición:** permite evaluar y obtener los servicios externos necesarios, como geolocalización, notificaciones push e infraestructura en la nube. En el mapa, sus acuerdos contribuyen al proceso T08 — Integración, donde estos servicios se conectan con los componentes desarrollados.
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
