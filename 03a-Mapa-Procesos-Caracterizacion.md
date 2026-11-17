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

De los procesos del ciclo de vida de la **ISO/IEC/IEEE 12207:2017**, seleccione los pertinentes al alcance del proyecto, clasificándolos en las tres categorías anteriores, y justifique brevemente por qué se incluye cada uno (*tailoring*). No es necesario citar textualmente ninguna cláusula en este paso — eso solo aplica al Paso 7.

## 3. Molde de caracterización (copiar y pegar por cada proceso)

Use este bloque una vez por cada proceso seleccionado, sin importar su tipo:

```
### Proceso: <Nombre del proceso>

- **Tipo:** Estratégico / De apoyo / Clave
- **Justificación de la selección:** <por qué se incluye este proceso en el tailoring del proyecto>
- **Entradas:** <...>
- **Actividades:** <...>
- **Salidas:** <...>
- **Recursos:** <...>
```

### 3.1 Procesos estratégicos

### Proceso: E01 — Adquisición

- **Tipo:** Estratégico.
- **Justificación de la selección:** EmergAlert depende de servicios tecnológicos externos para implementar funcionalidades como geolocalización, envío de notificaciones push y alojamiento del backend en la nube. Este proceso se selecciona para evaluar las alternativas disponibles, establecer las condiciones de adquisición y comprobar que los servicios elegidos satisfagan las necesidades funcionales, de calidad y económicas del proyecto. Es importante porque la contratación o utilización de servicios inadecuados podría afectar la disponibilidad, el rendimiento y la continuidad de la plataforma.
- **Entradas:**
  - Requisitos funcionales y no funcionales de EmergAlert.
  - Necesidades de servicios tecnológicos externos.
  - Presupuesto y restricciones del proyecto.
  - Criterios de selección y aceptación de servicios.
  - Información técnica y comercial de las alternativas disponibles.
- **Actividades:**
  1. Identificar los productos y servicios externos necesarios para el proyecto.
  2. Determinar cuáles requieren adquisición o contratación.
  3. Establecer criterios de evaluación relacionados con costo, disponibilidad, rendimiento, seguridad y compatibilidad.
  4. Comparar las alternativas disponibles.
  5. Seleccionar los servicios que mejor satisfagan los requisitos.
  6. Establecer las condiciones de adquisición y utilización.
  7. Verificar que los productos o servicios obtenidos cumplan con los criterios acordados.
- **Salidas:**
  - Plan de adquisiciones.
  - Registro de evaluación y selección de alternativas.
  - Acuerdos o condiciones de contratación, cuando correspondan.
  - Registro de productos y servicios adquiridos.
  - Evidencias de aceptación de los servicios.
- **Recursos:**
  - **Actores/roles:** Equipo de desarrollo; Adquiriente / entidad contratante.
  - **Recursos tecnológicos:** Documentación de proveedores, herramientas de comparación, servicios de geolocalización, notificaciones push e infraestructura en la nube.
  - **Otros recursos:** Presupuesto disponible y requisitos del proyecto.

### Proceso: E02 — Suministro

- **Tipo:** Estratégico.
- **Justificación de la selección:** El Equipo de desarrollo debe entregar al Adquiriente / entidad contratante una solución que cumpla con el alcance y los requisitos establecidos para el piloto de EmergAlert en Cali. Este proceso se selecciona para definir las condiciones de entrega, controlar los compromisos adquiridos y garantizar que los productos suministrados puedan ser evaluados y aceptados formalmente. Permite establecer una relación clara entre lo solicitado por la entidad contratante y lo entregado por el proyecto.
- **Entradas:**
  - Alcance y objetivos del proyecto.
  - Requisitos acordados.
  - Cronograma y entregables planificados.
  - Criterios de aceptación.
  - Acuerdos establecidos con el adquiriente.
  - Resultados de verificación y validación.
- **Actividades:**
  1. Identificar los productos y servicios que deben entregarse.
  2. Definir las condiciones y fechas de suministro.
  3. Establecer los compromisos de entrega y aceptación.
  4. Coordinar la preparación de los componentes y documentos.
  5. Comprobar que los entregables cumplan los requisitos acordados.
  6. Presentar los resultados al adquiriente.
  7. Registrar observaciones, aceptación y compromisos de soporte.
- **Salidas:**
  - Acuerdos de suministro.
  - Relación de entregables.
  - Versiones del sistema preparadas para entrega.
  - Documentación técnica y de usuario.
  - Registros de entrega y aceptación.
  - Compromisos de soporte, cuando correspondan.
- **Recursos:**
  - **Actores/roles:** Equipo de desarrollo; Adquiriente / entidad contratante; Analista de calidad / mejora continua; Equipo de soporte y mantenimiento.
  - **Recursos tecnológicos:** Repositorio del proyecto, herramientas de documentación y entorno de demostración.
  - **Otros recursos:** Cronograma, especificaciones y criterios de aceptación.

### Proceso: E03 — Gestión del modelo de ciclo de vida

- **Tipo:** Estratégico.
- **Justificación de la selección:** EmergAlert tiene una duración estimada de seis meses y contempla actividades de investigación, desarrollo, pruebas y lanzamiento. Este proceso se selecciona para establecer cómo se organizarán las etapas de trabajo, cuáles serán sus entregables y bajo qué condiciones se avanzará entre ellas. También permitirá realizar ajustes controlados en la forma de trabajo cuando surjan dificultades técnicas o cambios en los requisitos.
- **Entradas:**
  - Objetivos y alcance de EmergAlert.
  - Procesos seleccionados mediante el tailoring.
  - Restricciones de tiempo y recursos.
  - Requisitos iniciales.
  - Resultados de revisiones anteriores.
- **Actividades:**
  1. Definir el modelo de ciclo de vida que utilizará el proyecto.
  2. Establecer etapas, actividades y entregables.
  3. Identificar dependencias entre actividades.
  4. Definir hitos y criterios para avanzar entre etapas.
  5. Establecer cómo se revisará la aplicación del modelo.
  6. Evaluar periódicamente su efectividad.
  7. Documentar los ajustes y mejoras necesarios.
- **Salidas:**
  - Modelo de ciclo de vida del proyecto.
  - Descripción de etapas e hitos.
  - Procedimientos de trabajo.
  - Criterios de avance.
  - Registros de evaluación y mejora del modelo.
- **Recursos:**
  - **Actores/roles:** Equipo de desarrollo; Analista de calidad / mejora continua; Adquiriente / entidad contratante.
  - **Recursos tecnológicos:** Herramientas de planificación y repositorio de documentación.
  - **Otros recursos:** ISO/IEC/IEEE 12207:2017, cronograma y documentación del proyecto.

### Proceso: E07 — Gestión de la calidad

- **Tipo:** Estratégico.
- **Justificación de la selección:** EmergAlert debe proporcionar información confiable y oportuna durante situaciones de emergencia. El modelo verbal establece requisitos de disponibilidad del 99,9 %, rendimiento inferior a 2 segundos bajo las condiciones definidas, accesibilidad, seguridad y usabilidad. Este proceso se selecciona para establecer los objetivos de calidad, definir cómo serán evaluados y coordinar acciones de mejora cuando se detecten incumplimientos. Su aplicación permitirá gestionar la calidad durante todo el ciclo de vida y no únicamente al finalizar el desarrollo.
- **Entradas:**
  - Necesidades de negocio y de los interesados.
  - Requisitos funcionales y no funcionales.
  - Requisitos de calidad del sistema.
  - Criterios de aceptación.
  - Resultados de pruebas y mediciones.
  - Estándares y modelos de calidad aplicables.
- **Actividades:**
  1. Identificar los atributos de calidad prioritarios para EmergAlert.
  2. Establecer objetivos e indicadores verificables.
  3. Definir métodos y condiciones de evaluación.
  4. Elaborar el plan de gestión de la calidad.
  5. Coordinar las actividades de medición, aseguramiento, verificación y validación.
  6. Revisar los resultados de las evaluaciones.
  7. Identificar desviaciones frente a los objetivos.
  8. Establecer y supervisar acciones correctivas y de mejora.
- **Salidas:**
  - Plan de gestión de la calidad.
  - Objetivos e indicadores de calidad.
  - Criterios de evaluación.
  - Informes de seguimiento.
  - Registro de desviaciones y acciones correctivas.
  - Evidencias de cumplimiento de los objetivos.
- **Recursos:**
  - **Actores/roles:** Analista de calidad / mejora continua; Equipo de desarrollo; Equipo de soporte y mantenimiento; Adquiriente / entidad contratante.
  - **Recursos tecnológicos:** Herramientas de medición, pruebas y seguimiento; módulo de estadísticas de EmergAlert.
  - **Otros recursos:** ISO/IEC 25010, ISO/IEC 25019, EN 301 549 y requisitos de calidad del proyecto.


### Proceso: <Nombre del proceso>

- **Tipo:** Estratégico / De apoyo / Clave
- **Justificación de la selección:** <por qué se incluye este proceso en el tailoring del proyecto>
- **Entradas:** <...>
- **Actividades:** <...>
- **Salidas:** <...>
- **Recursos:** <...>

### 3.2 Procesos de apoyo

_(pegue aquí un bloque del molde por cada proceso de apoyo seleccionado)_

### 3.3 Procesos clave / misionales

> Recuerde: estos procesos, además de caracterizarse aquí, deben quedar representados en `docs/mapa-procesos.md` mediante el workflow de GitHub Actions correspondiente (flujo único o paralelo, según el modelo de ciclo de vida) — ver el `README.md` del repositorio.

_(pegue aquí un bloque del molde por cada proceso clave seleccionado)_

## 4. Diagrama del mapa de procesos

Elabore un diagrama (herramienta libre) que muestre los tres tipos de procesos y su relación entre sí, y arrástrelo directamente a este editor — GitHub lo sube y genera el enlace automáticamente.

<!-- Arrastra aquí la imagen del mapa de procesos -->
