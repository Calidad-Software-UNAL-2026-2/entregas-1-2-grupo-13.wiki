
# Paso 3 — Mapa de Procesos y Modelo de Ciclo de Vida

## 1. Qué se hace aquí y qué se hace en GitHub Actions

Esta página es el lugar donde se caracteriza el **mapa de procesos completo** del proyecto: procesos **estratégicos**, **de apoyo** y **clave/misionales**.

El workflow de GitHub Actions (`.github/workflows/mapa-procesos-*.yml`), que genera `docs/mapa-procesos.md`, **solo representa los procesos clave/misionales** — es decir, los procesos técnicos del ciclo de vida del software (p. ej. Requisitos, Diseño, Implementación, Testing). Los procesos estratégicos y de apoyo **no se representan ahí**: se caracterizan únicamente en esta página.

En resumen:

| Tipo de proceso | Dónde se caracteriza |
|---|---|
| Estratégico | Solo aquí |
| De apoyo | Solo aquí |
| Clave / misional | Aquí **y** en `docs/mapa-procesos.md` (vía el workflow de Actions) |

## 2. Selección y tailoring de procesos

De los procesos del ciclo de vida de la **ISO/IEC/IEEE 12207:2017**, se seleccionaron 22 procesos pertinentes al alcance de EmergAlert: 4 estratégicos, 6 de apoyo y 12 clave/misionales.

La selección considera el desarrollo de una plataforma de alertas geolocalizadas, reportes ciudadanos y gestión de emergencias, con un piloto inicial en Cali y una duración estimada de seis meses.

## 3. Caracterización de los procesos

### 3.1 Procesos estratégicos

### Proceso: E01 — Adquisición

- **Tipo:** Estratégico.
- **Justificación de la selección:** EmergAlert requiere servicios externos de geolocalización, notificaciones push e infraestructura en la nube. Este proceso permite seleccionar alternativas que satisfagan los requisitos técnicos, económicos y de calidad.
- **Entradas:** Requisitos del sistema, necesidades de servicios externos, presupuesto y criterios de selección.
- **Actividades:**
  1. Identificar los productos y servicios que deben adquirirse.
  2. Evaluar alternativas según costo, seguridad, disponibilidad y compatibilidad.
  3. Seleccionar proveedores y establecer condiciones de adquisición.
  4. Comprobar el cumplimiento de los criterios de aceptación.
- **Salidas:** Plan de adquisiciones, acuerdos con proveedores y registros de evaluación y aceptación.
- **Recursos:** Equipo de desarrollo, Adquiriente / entidad contratante, documentación de proveedores y presupuesto.

### Proceso: E02 — Suministro

- **Tipo:** Estratégico.
- **Justificación de la selección:** Permite organizar y controlar la entrega de EmergAlert al Adquiriente / entidad contratante, asegurando que la solución corresponda con los requisitos y compromisos establecidos para el piloto.
- **Entradas:** Alcance, requisitos acordados, cronograma, entregables y criterios de aceptación.
- **Actividades:**
  1. Definir los compromisos y condiciones de entrega.
  2. Preparar los productos y la documentación correspondiente.
  3. Comprobar el cumplimiento de los requisitos acordados.
  4. Formalizar la entrega y registrar su aceptación.
- **Salidas:** Acuerdo de suministro, entregables del sistema y registros de entrega y aceptación.
- **Recursos:** Equipo de desarrollo, Adquiriente / entidad contratante, Analista de calidad / mejora continua y repositorio documental.

### Proceso: E03 — Gestión del modelo de ciclo de vida

- **Tipo:** Estratégico.
- **Justificación de la selección:** EmergAlert debe organizar sus actividades de investigación, desarrollo, pruebas y lanzamiento durante seis meses. Este proceso permite establecer las etapas de trabajo, sus criterios de avance y los ajustes necesarios.
- **Entradas:** Objetivos, alcance, procesos seleccionados, restricciones y requisitos iniciales.
- **Actividades:**
  1. Definir el modelo de ciclo de vida del proyecto.
  2. Establecer etapas, hitos, entregables y criterios de avance.
  3. Evaluar periódicamente la aplicación del modelo.
  4. Incorporar y documentar las mejoras necesarias.
- **Salidas:** Modelo de ciclo de vida, procedimientos de trabajo y registros de evaluación y mejora.
- **Recursos:** Equipo de desarrollo, Analista de calidad / mejora continua, Adquiriente / entidad contratante y herramientas de planificación.

### Proceso: E07 — Gestión de la calidad

- **Tipo:** Estratégico.
- **Justificación de la selección:** EmergAlert debe cumplir requisitos críticos de rendimiento, disponibilidad, seguridad, accesibilidad y usabilidad. Este proceso permite planificar, supervisar y mejorar la calidad del producto y de los procesos utilizados para desarrollarlo.
- **Entradas:** Requisitos de calidad, necesidades de los interesados, criterios de aceptación y resultados de evaluaciones.
- **Actividades:**
  1. Establecer objetivos, indicadores y criterios de calidad.
  2. Definir las actividades y métodos de evaluación.
  3. Supervisar los resultados de medición y aseguramiento.
  4. Gestionar acciones correctivas y de mejora.
- **Salidas:** Plan de gestión de la calidad, informes de seguimiento y registro de acciones de mejora.
- **Recursos:** Analista de calidad / mejora continua, Equipo de desarrollo, Equipo de soporte y mantenimiento y modelos de calidad ISO/IEC 25010 e ISO/IEC 25019.

### 3.2 Procesos de apoyo

### Proceso: A01 — Planificación del proyecto

- **Tipo:** De apoyo.
- **Justificación de la selección:** Permite organizar las actividades, recursos y entregables necesarios para desarrollar EmergAlert dentro de los seis meses previstos, estableciendo una referencia para controlar su ejecución.
- **Entradas:** Objetivos, alcance, requisitos, recursos disponibles, restricciones y riesgos iniciales.
- **Actividades:**
  1. Descomponer el trabajo en actividades y entregables.
  2. Estimar esfuerzo, duración y costos.
  3. Establecer dependencias, responsabilidades e hitos.
  4. Elaborar y mantener el plan del proyecto.
- **Salidas:** Plan para la Dirección del Proyecto (PMP), EDT, cronograma y estimaciones de recursos y costos.
- **Recursos:** Equipo de desarrollo, Adquiriente / entidad contratante, Analista de calidad / mejora continua y herramientas de planificación.

### Proceso: A02 — Evaluación y control del proyecto

- **Tipo:** De apoyo.
- **Justificación de la selección:** Permite detectar retrasos, desviaciones de costos, cambios de alcance y problemas de calidad que puedan comprometer el desarrollo y lanzamiento del piloto de EmergAlert.
- **Entradas:** PMP, líneas base, informes de avance, indicadores, riesgos y solicitudes de cambio.
- **Actividades:**
  1. Comparar el avance real con la planificación.
  2. Identificar desviaciones y analizar sus causas.
  3. Definir y ejecutar acciones correctivas.
  4. Verificar resultados y actualizar los planes cuando corresponda.
- **Salidas:** Informes de seguimiento, registro de desviaciones, acciones correctivas y actualizaciones aprobadas del PMP.
- **Recursos:** Equipo de desarrollo, Analista de calidad / mejora continua, Adquiriente / entidad contratante y herramientas de seguimiento.

### Proceso: A04 — Gestión de riesgos

- **Tipo:** De apoyo.
- **Justificación de la selección:** EmergAlert depende de servicios externos y maneja información crítica. Este proceso permite anticipar y tratar riesgos como fallos de notificaciones, indisponibilidad, problemas de integración, seguridad o retrasos del proyecto.
- **Entradas:** Objetivos, requisitos, arquitectura, dependencias tecnológicas, restricciones e incidentes conocidos.
- **Actividades:**
  1. Identificar riesgos técnicos, operativos y organizacionales.
  2. Evaluar su probabilidad e impacto.
  3. Priorizar riesgos y definir medidas de tratamiento.
  4. Supervisar los riesgos y actualizar las respuestas.
- **Salidas:** Plan de gestión de riesgos, matriz de riesgos y registros de seguimiento.
- **Recursos:** Equipo de desarrollo, Analista de calidad / mejora continua, Equipo de soporte y mantenimiento, herramientas de seguimiento y documentación de servicios externos.

### Proceso: A05 — Gestión de la configuración

- **Tipo:** De apoyo.
- **Justificación de la selección:** Permite controlar los cambios en código, requisitos, documentación y configuraciones de EmergAlert, evitando inconsistencias entre versiones que puedan afectar funcionalidades críticas.
- **Entradas:** Código fuente, requisitos, documentación, configuraciones y solicitudes de cambio.
- **Actividades:**
  1. Identificar los elementos sujetos a control de configuración.
  2. Establecer líneas base y mecanismos de versionamiento.
  3. Evaluar y controlar los cambios.
  4. Verificar la integridad de las versiones y mantener su trazabilidad.
- **Salidas:** Plan de gestión de la configuración, líneas base, historial de cambios y versiones controladas.
- **Recursos:** Equipo de desarrollo, Equipo de soporte y mantenimiento, Analista de calidad / mejora continua y Git/GitHub.

### Proceso: A07 — Medición

- **Tipo:** De apoyo.
- **Justificación de la selección:** EmergAlert necesita mediciones objetivas para evaluar el cumplimiento de requisitos como disponibilidad, rendimiento y usabilidad, además de analizar estadísticas de alertas y reportes para apoyar la mejora continua.
- **Entradas:** Requisitos de calidad, indicadores, resultados de pruebas y registros operativos.
- **Actividades:**
  1. Definir métricas, métodos y condiciones de medición.
  2. Recopilar y validar los datos necesarios.
  3. Calcular indicadores y analizar resultados.
  4. Comparar las mediciones con los objetivos y comunicar los hallazgos.
- **Salidas:** Plan de medición, registros de mediciones e informes de resultados.
- **Recursos:** Analista de calidad / mejora continua, Equipo de desarrollo, Administrador del sistema, módulo de estadísticas y herramientas de monitoreo.

### Proceso: A08 — Aseguramiento de la calidad

- **Tipo:** De apoyo.
- **Justificación de la selección:** Permite evaluar objetivamente si los procesos y productos de EmergAlert cumplen los procedimientos y criterios de calidad acordados, identificando incumplimientos antes de que comprometan el proyecto.
- **Entradas:** Plan de calidad, procedimientos, estándares, entregables y evidencias del trabajo realizado.
- **Actividades:**
  1. Planificar las revisiones de calidad.
  2. Evaluar el cumplimiento de procedimientos y criterios establecidos.
  3. Registrar y comunicar los hallazgos.
  4. Verificar la ejecución y cierre de las acciones correctivas.
- **Salidas:** Informes de aseguramiento de la calidad, registro de no conformidades y evidencias de cierre.
- **Recursos:** Analista de calidad / mejora continua, Equipo de desarrollo, Equipo de soporte y mantenimiento y listas de verificación.

### 3.3 Procesos clave / misionales

> Recuerde: estos procesos, además de caracterizarse aquí, deben quedar representados en `docs/mapa-procesos.md` mediante el workflow de GitHub Actions correspondiente (flujo único o paralelo, según el modelo de ciclo de vida) — ver el `README.md` del repositorio.

### Proceso: T02 — Definición de necesidades y requisitos de las partes interesadas

- **Tipo:** Clave.
- **Justificación de la selección:** EmergAlert debe responder a necesidades de ciudadanos, autoridades y demás interesados. Este proceso permite comprender sus expectativas y establecer los requisitos que orientarán el desarrollo del sistema.
- **Entradas:** Modelo verbal extendido, necesidades de negocio, lista de interesados y escenarios de emergencia.
- **Actividades:**
  1. Identificar y analizar las necesidades de los interesados.
  2. Describir escenarios y condiciones de uso.
  3. Formular y priorizar los requisitos de los interesados.
  4. Resolver ambigüedades, validar requisitos y establecer trazabilidad.
- **Salidas:** Especificación de requisitos de los interesados, concepto de operación y matriz de trazabilidad.
- **Recursos:** Equipo de desarrollo, Analista de calidad / mejora continua, Ciudadano (usuario de la app), Ciudadano con discapacidad, Administrador del sistema, Autoridades / organismos gubernamentales, Adquiriente / entidad contratante y herramientas de documentación.

### Proceso: T03 — Definición de requisitos del sistema y del software

- **Tipo:** Clave.
- **Justificación de la selección:** Permite transformar las necesidades de los interesados en requisitos funcionales y no funcionales verificables, definiendo el comportamiento esperado de EmergAlert y sus condiciones de calidad.
- **Entradas:** Requisitos de los interesados, concepto de operación, restricciones y servicios externos identificados.
- **Actividades:**
  1. Definir funcionalidades, interfaces y reglas del sistema.
  2. Especificar los atributos y criterios de calidad.
  3. Revisar la consistencia, viabilidad y verificabilidad de los requisitos.
  4. Mantener la trazabilidad y controlar sus modificaciones.
- **Salidas:** Especificación de requisitos del sistema y del software, criterios de aceptación y matriz de trazabilidad.
- **Recursos:** Equipo de desarrollo, Analista de calidad / mejora continua, Administrador del sistema, Autoridades / organismos gubernamentales, Adquiriente / entidad contratante y documentación de interfaces externas.

### Proceso: T04 — Definición de la arquitectura

- **Tipo:** Clave.
- **Justificación de la selección:** EmergAlert requiere integrar aplicación móvil, backend, panel administrativo y servicios externos. Este proceso permite definir una estructura que responda a los requisitos de seguridad, disponibilidad, rendimiento y escalabilidad.
- **Entradas:** Requisitos del sistema, atributos de calidad, restricciones, servicios externos e informes de análisis técnico y resultados de pruebas de concepto.
- **Actividades:**
  1. Identificar los componentes y sus responsabilidades.
  2. Definir las interfaces y mecanismos de comunicación.
  3. Evaluar alternativas frente a los requisitos de calidad.
  4. Seleccionar y documentar las decisiones arquitectónicas.
- **Salidas:** Documento de arquitectura, vistas de componentes y registro de decisiones arquitectónicas.
- **Recursos:** Equipo de desarrollo, Analista de calidad / mejora continua, Equipo de soporte y mantenimiento, herramientas de modelado y documentación de servicios externos.

### Proceso: T05 — Definición del diseño

- **Tipo:** Clave.
- **Justificación de la selección:** Permite detallar los componentes definidos en la arquitectura para orientar su implementación, incluyendo interfaces, estructuras de datos y reglas de gestión y priorización de emergencias.
- **Entradas:** Arquitectura, requisitos del sistema, interfaces y restricciones técnicas.
- **Actividades:**
  1. Detallar los componentes y flujos de información.
  2. Diseñar las interfaces móviles y administrativas.
  3. Definir modelos de datos y reglas de funcionamiento.
  4. Revisar y documentar el diseño frente a los requisitos.
- **Salidas:** Diseño detallado, modelos de datos y prototipos de interfaces.
- **Recursos:** Equipo de desarrollo, Analista de calidad / mejora continua, Administrador del sistema, Ciudadano (usuario de la app), Ciudadano con discapacidad y herramientas de modelado.

### Proceso: T06 — Análisis del sistema

- **Tipo:** Clave.
- **Justificación de la selección:** EmergAlert requiere evaluar decisiones técnicas relacionadas con el envío masivo de alertas, la geolocalización y la integración con fuentes oficiales. Este proceso permite comparar alternativas y seleccionar soluciones fundamentadas.
- **Entradas:** Problemas técnicos, requisitos, alternativas, modelos y criterios de evaluación.
- **Actividades:**
  1. Definir los objetivos y criterios del análisis.
  2. Preparar y ejecutar simulaciones o pruebas de concepto.
  3. Analizar resultados, limitaciones y riesgos.
  4. Documentar conclusiones y recomendaciones.
- **Salidas:** Informes de análisis técnico y resultados de pruebas de concepto.
- **Recursos:** Equipo de desarrollo, Analista de calidad / mejora continua, Equipo de soporte y mantenimiento, herramientas de simulación y datos de prueba.

### Proceso: T07 — Implementación

- **Tipo:** Clave.
- **Justificación de la selección:** Permite construir los componentes de EmergAlert conforme al diseño establecido, materializando funcionalidades como reportes ciudadanos, geolocalización, priorización y notificaciones.
- **Entradas:** Diseño detallado, requisitos asignados, interfaces y estándares de desarrollo.
- **Actividades:**
  1. Preparar los entornos de desarrollo.
  2. Implementar los componentes móviles, backend y panel administrativo.
  3. Ejecutar pruebas unitarias y corregir defectos.
  4. Versionar y documentar los componentes construidos.
- **Salidas:** Código fuente versionado, componentes ejecutables y evidencias de pruebas unitarias.
- **Recursos:** Equipo de desarrollo, Analista de calidad / mejora continua, Git/GitHub, herramientas de programación y entornos de desarrollo.

### Proceso: T08 — Integración

- **Tipo:** Clave.
- **Justificación de la selección:** EmergAlert combina componentes internos y servicios externos que deben funcionar coordinadamente. Este proceso permite comprobar el intercambio de información y la ejecución correcta de los flujos principales del sistema.
- **Entradas:** Componentes implementados, especificaciones de interfaces, servicios externos y entorno de integración.
- **Actividades:**
  1. Definir el orden y los criterios de integración.
  2. Conectar los componentes internos y servicios externos.
  3. Probar los flujos de recepción, validación y notificación.
  4. Corregir incompatibilidades y documentar los resultados.
- **Salidas:** Versión integrada, registros de integración y reporte de incompatibilidades.
- **Recursos:** Equipo de desarrollo, Analista de calidad / mejora continua, Equipo de soporte y mantenimiento, entornos de integración y servicios externos del sistema.

### Proceso: T09 — Verificación

- **Tipo:** Clave.
- **Justificación de la selección:** Permite comprobar mediante evidencia objetiva que EmergAlert cumple sus requisitos funcionales y no funcionales, especialmente los relacionados con geolocalización, rendimiento, disponibilidad, seguridad y accesibilidad.
- **Entradas:** Requisitos verificables, versión del sistema, criterios de aceptación y entorno de pruebas.
- **Actividades:**
  1. Diseñar casos de prueba asociados a los requisitos.
  2. Ejecutar pruebas funcionales y no funcionales.
  3. Comparar los resultados con los criterios establecidos.
  4. Registrar defectos y comprobar las correcciones.
- **Salidas:** Plan e informe de verificación, evidencias de pruebas y registro de defectos.
- **Recursos:** Analista de calidad / mejora continua, Equipo de desarrollo, Equipo de soporte y mantenimiento, herramientas de pruebas y dispositivos móviles.

### Proceso: T10 — Transición

- **Tipo:** Clave.
- **Justificación de la selección:** Permite trasladar EmergAlert desde el entorno de desarrollo y pruebas al entorno operativo del piloto en Cali, asegurando que la plataforma esté correctamente configurada y preparada para su utilización.
- **Entradas:** Versión verificada, entorno de destino, criterios de puesta en servicio y procedimientos de soporte.
- **Actividades:**
  1. Preparar la infraestructura y el entorno piloto.
  2. Instalar, configurar y comprobar el funcionamiento del sistema.
  3. Preparar la documentación y orientar a los responsables de operación.
  4. Establecer contingencias y formalizar la transición.
- **Salidas:** Versión desplegada, plan y registros de transición y documentación operativa.
- **Recursos:** Equipo de desarrollo, Equipo de soporte y mantenimiento, Administrador del sistema, Analista de calidad / mejora continua, Adquiriente / entidad contratante e infraestructura en la nube.

### Proceso: T11 — Validación

- **Tipo:** Clave.
- **Justificación de la selección:** Permite comprobar que EmergAlert satisface las necesidades reales de ciudadanos y autoridades durante el piloto, más allá del cumplimiento técnico de sus requisitos.
- **Entradas:** Necesidades de los interesados, escenarios de uso, versión evaluable y criterios de validación.
- **Actividades:**
  1. Preparar escenarios y simulaciones representativas.
  2. Evaluar la recepción de alertas y el reporte de emergencias.
  3. Observar la gestión de reportes y evaluar usabilidad y accesibilidad.
  4. Analizar resultados y documentar las decisiones de aceptación.
- **Salidas:** Plan e informe de validación, resultados de pruebas con usuarios y registro de observaciones.
- **Recursos:** Ciudadano (usuario de la app), Ciudadano con discapacidad, Administrador del sistema, Autoridades / organismos gubernamentales, Equipo de desarrollo, Analista de calidad / mejora continua y Adquiriente / entidad contratante.

### Proceso: T12 — Operación

- **Tipo:** Clave.
- **Justificación de la selección:** Permite mantener el funcionamiento de EmergAlert durante el piloto, supervisando la recepción de reportes, distribución de alertas, disponibilidad y atención de incidentes operativos.
- **Entradas:** Sistema desplegado, informe de validación del piloto, procedimientos operativos, indicadores y planes de continuidad.
- **Actividades:**
  1. Supervisar el funcionamiento y rendimiento de la plataforma.
  2. Gestionar alertas y reportes desde el panel administrativo.
  3. Registrar y atender incidentes operativos y PQRS.
  4. Aplicar contingencias y generar informes de operación.
- **Salidas:** Registros e informes de operación, incidentes y solicitudes atendidas.
- **Recursos:** Administrador del sistema, Equipo de soporte y mantenimiento, Analista de calidad / mejora continua, Autoridades / organismos gubernamentales, panel administrativo y herramientas de monitoreo.

### Proceso: T13 — Mantenimiento

- **Tipo:** Clave.
- **Justificación de la selección:** Permite corregir defectos y realizar mejoras controladas para conservar el funcionamiento de EmergAlert durante el piloto, evitando que las modificaciones afecten las funcionalidades existentes.
- **Entradas:** Reportes de defectos, solicitudes de mantenimiento, PQRS, registros operativos y versión vigente.
- **Actividades:**
  1. Registrar, clasificar y diagnosticar incidencias.
  2. Evaluar y priorizar las modificaciones necesarias.
  3. Implementar correcciones y ejecutar pruebas de regresión.
  4. Liberar versiones actualizadas y documentar los cambios.
- **Salidas:** Versiones corregidas, registros de mantenimiento y evidencias de pruebas de regresión.
- **Recursos:** Equipo de soporte y mantenimiento, Equipo de desarrollo, Analista de calidad / mejora continua, Administrador del sistema, Git/GitHub y herramientas de seguimiento de incidencias.

## 4. Diagrama del mapa de procesos

Elabore un diagrama (herramienta libre) que muestre los tres tipos de procesos y su relación entre sí, y arrástrelo directamente a este editor — GitHub lo sube y genera el enlace automáticamente.

<!-- Arrastra aquí la imagen del mapa de proce
<img width="2644" height="1171" alt="Diagrama-Mapa_Procesos" src="https://github.com/user-attachments/assets/50f17310-9ef5-44a1-b349-9268c19ff81e" />
sos -->
