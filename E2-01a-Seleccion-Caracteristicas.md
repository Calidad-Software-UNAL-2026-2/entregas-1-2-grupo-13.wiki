# Entrega 2 · Paso 1a — Selección de características de calidad de producto

> **Tipo de documento:** página de trabajo del equipo. Complete la tabla de la sección 1 en esta misma página. La caracterización y las medidas de cada característica seleccionada **no** van aquí: se registran como issues `[CAR-XX]` y `[MED-XX]` (sección 2).

---

## 1. Selección (ISO/IEC 25010:2011)

La selección de las características de calidad del producto se realizó teniendo en cuenta los requisitos no funcionales de la Entrega 1, el modelo verbal y su extensión, las necesidades del negocio y de los interesados, y la criticidad de las funcionalidades de EmergAlert. Se priorizaron aquellas características que inciden directamente en la comunicación oportuna, accesible y continua de las situaciones de emergencia.

| Característica | ¿Se incluye? (Sí / No) | Justificación | Issue [CAR-XX] |
|---|---|---|---|
| Adecuación funcional | No | Aunque la completitud y corrección de las funcionalidades son importantes para EmergAlert, su evaluación se abordará mediante las pruebas funcionales y los criterios de aceptación de los requisitos funcionales. Se priorizan otras características para el plan de medición. | — |
| Eficiencia de desempeño | Sí | La comunicación oportuna es fundamental para prevenir pérdidas humanas y materiales. El sistema debe responder en menos de 2 segundos y soportar incrementos extraordinarios de demanda sin degradar el servicio, conforme a los RNF #40 y #43 y las necesidades N-1, N-12 y N-13. | Pendiente |
| Compatibilidad | No | Aunque EmergAlert depende de la interoperabilidad con el SGC, el IDEAM y otros servicios externos, su verificación se abordará mediante las pruebas de integración y el cumplimiento de los requisitos de interfaz establecidos. | — |
| Usabilidad | Sí | EmergAlert está dirigido a ciudadanos con diferentes edades, capacidades y niveles de experiencia tecnológica, quienes deben comprender las alertas y reportar emergencias incluso en situaciones de estrés. Su inclusión se fundamenta en los RNF #39 y #42 y las necesidades N-6, N-11, NI-04 y NI-21. | Pendiente |
| Fiabilidad | Sí | La naturaleza crítica del sistema exige que sus servicios permanezcan disponibles cuando los ciudadanos y las autoridades los necesiten, especialmente durante situaciones de emergencia. Se sustenta en el objetivo de disponibilidad del 99,9 % establecido en el RNF #41, las condiciones de escalabilidad del RNF #43 y las necesidades N-14 y NI-24. | Pendiente |
| Seguridad | No | Aunque la protección de datos personales, la autenticación y el control de acceso son relevantes, su verificación se abordará mediante los controles y las pruebas de seguridad contemplados en el modelo verbal, tomando como referencia OWASP ASVS. Su exclusión del plan de medición no implica omitir los compromisos asociados a la necesidad N-8. | — |
| Mantenibilidad | No | A pesar de estar contemplada en el RNF #44, se priorizan las características con mayor incidencia directa en la prestación del servicio durante situaciones de emergencia. Su cumplimiento se verificará mediante revisiones de código, evaluación de la arquitectura y seguimiento de los tiempos de resolución de defectos. | — |
| Portabilidad | No | El alcance establece Android e iOS como plataformas objetivo, cuyo funcionamiento se verificará mediante las pruebas de aceptación correspondientes. No se contemplan necesidades específicas de migración o reemplazo de plataformas que justifiquen priorizar esta característica. | — |

La exclusión de una característica del plan de medición no implica eliminar los requisitos, necesidades o compromisos de calidad asociados, sino delimitar las características que serán objeto de medición específica en esta etapa.

> **Nota sobre los nombres de la Entrega 1:** el formulario de RNF no usaba exactamente los nombres de la norma. Ubique cada RNF en la característica de la ISO/IEC 25010:2011 que corresponda.

## 2. Caracterización y medidas (en Issues)

Por cada característica incluida:

1. Cree un issue con el formulario **Característica de calidad** (`[CAR-XX]`): definición adaptada al dominio y necesidades o RNF que la motivan. Asigne al integrante responsable.
2. Cree **como mínimo dos (2)** medidas de la ISO/IEC 25023:2016 con el formulario **Medida de calidad de producto** (`[MED-XX] <Subcaracterística>: <nombre de la medida>`). Se recomienda que sean de subcaracterísticas distintas, aunque no es obligatorio.
3. Asocie cada medida a su característica como **sub-issue**. Se hace desde la medida, después de crearla: abra el issue `[MED-XX]` → en el panel derecho, **Relationships** → **Add parent** → busque el issue `[CAR-XX]` y selecciónelo.
4. Agregue a cada medida el label `origen:rnf` o `origen:implicita`.

Mínimo esperado: **3 características y 6 medidas en total**. Las necesidades implícitas **no modifican** la línea base de requisitos de la Entrega 1: se registran como tales (con el label `origen:implicita`) y muestran qué faltó en el levantamiento de requisitos.

## 3. Vista "Plan de Medición" del Project

El equipo docente ya agregó al Project del equipo la vista **Plan de Medición** (una tabla filtrada por `label:"tipo:medida-producto"`, con la columna *Labels* visible). Falta un ajuste que debe hacer el equipo, **una sola vez**:

1. Abra el Project del equipo y seleccione la pestaña **Plan de Medición**.
2. Abra el menú de la vista (la flecha junto al nombre de la pestaña) → **Group by** → **Parent issue**.
3. Pulse **Save** para guardar la vista.

Así se ven todas las medidas agrupadas bajo su característica, y se distingue a simple vista cuáles provienen de un RNF y cuáles son necesidades implícitas. Una medida que aparece en el grupo *No Parent issue* aún no se ha asociado a su característica.
