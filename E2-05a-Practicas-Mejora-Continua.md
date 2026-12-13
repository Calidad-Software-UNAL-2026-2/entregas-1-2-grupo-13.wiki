# Entrega 2 · Paso 5a — Prácticas de mejora continua

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 5 se documenta en esta página.

---

Seleccione **como mínimo tres (3) prácticas** que el equipo aplicará en el proyecto, con **al menos una técnica y una de gestión**. Cada práctica se elige porque **impacta al menos un KPI del Paso 3**. Fuentes de referencia: lo visto en clase y las prácticas del CMMI (incluidas las de los ejercicios de *tailoring* de la Entrega 1).

| Práctica | Naturaleza | Descripción de cómo se aplicará en el proyecto | Proceso que refuerza | KPI que impacta (y enlace a su página `E2-03b-KPI-<Proceso>` o la que corresponda)  |
|---|---|---|---|---|
| Revisión por pares y pruebas antes de fusionar (CMMI-DEV: VER) | Técnica | Antes de fusionar un PR que modifique la recepción de reportes ciudadanos o el envío de alertas, otro integrante revisará el código y verificará que las pruebas cubran el comportamiento esperado. Los defectos encontrados se registrarán en GitHub como detectados durante la implementación y se corregirán antes de fusionar. | T07: Implementación ([[07e-Proceso-Implementacion]]) | **KPI-2 Eficacia de detección de defectos en la implementación (DRE de T07)**. [[E2-03d-KPI-Implementacion]] |
| Vincular cada PR con su requisito y limitarlo a un cambio verificable (CMMI-DEV: REQM) | Técnica | Cada PR enlazará el issue del requisito e indicará qué criterio de aceptación verifica y con qué evidencia. Los cambios no relacionados se presentarán en PR separados. Así se busca detectar malentendidos antes de fusionar y evitar que otro PR tenga que corregir código ya integrado. | T07: Implementación ([[07e-Proceso-Implementacion]]) | **KPI-4 Tasa de retrabajo sobre cambios integrados**. [[E2-03d-KPI-Implementacion]] |
| Revisar semanalmente los bloqueos de la ruta crítica (CMMI-DEV: PMC) | De gestión | En la semana planificada se comparará el avance real de las actividades críticas con el Roadmap del Project. Se registrarán en el Project o en un issue la fecha de revisión, el estado de las actividades y las desviaciones detectadas. Para cada bloqueo se acordarán una acción, un responsable y una fecha de seguimiento. | A02: Evaluación y control del proyecto ([[07d-Proceso-Evaluacion-control-proyecto]]) | **KPI-1 Cumplimiento de las revisiones de seguimiento**. [[E2-03c-KPI-Evaluacion-Control]] |


> **Recuerde:** el PDCA (Paso 4) es la mejora formal y se activa cuando un indicador se desvía. Estas prácticas son hábitos que mejoran el proceso en pasos pequeños y constantes, y hacen más efectivos los ciclos formales.
