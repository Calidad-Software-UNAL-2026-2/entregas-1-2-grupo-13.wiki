# Entrega 2 · Paso 3c — KPI del proceso de Evaluación y control del proyecto (A02)
 
## 1. Identificación del proceso
 
- **Proceso:** A02 — Evaluación y control del proyecto (ISO/IEC/IEEE 12207:2017, cláusula 6.3.2).
- **Caracterización en la Entrega 1:** [[07d-Proceso-Evaluacion-control-proyecto]]
- **Por qué fue crítico:** Riesgos / Calidad / Ruta crítica, según [[07a-Aplicacion-Normativa]]. Es el proceso que identifica las desviaciones del proyecto, analiza sus causas y establece las acciones correctivas; si falla, los riesgos técnicos, económicos y organizacionales se materializan sin detectarse a tiempo, y se comprometen los requisitos de calidad y los plazos del cronograma. La ruta crítica tiene 15 actividades con holgura 0, así que un retraso que no se detecte a tiempo mueve la fecha final del proyecto.

## 2. Objetivo GQM
 
> Objetivo: Analizar el proceso de evaluación y control del proyecto (A02) con el propósito de controlarlo con respecto a la periodicidad del seguimiento, la rapidez y la eficacia de las acciones correctivas y el cumplimiento de la línea base de costos, desde el punto de vista del adquiriente / entidad contratante, en el contexto del desarrollo de EmergAlert (100 días laborables distribuidos en 20 semanas, con piloto en Cali).
 
## 3. Preguntas
 
Las preguntas permiten juzgar el objetivo y se derivan de los tres criterios que hicieron crítico al proceso en la Entrega 1: la ruta crítica (P1), la calidad (P2) y los riesgos de gestión del proyecto (P3 y P4).
 
| # | Pregunta | Origen |
|---|---|---|
| P1 | ¿El avance de la ruta crítica se revisa con la periodicidad planificada? | Actividades de la ruta crítica con holgura 0: ACT-01 #68, ACT-02 #69, ACT-04 #71, ACT-06 #73, ACT-08 #75, ACT-09 #76, ACT-11 #78, ACT-12 #79, ACT-13 #80, ACT-15 #82, ACT-18 #85, ACT-19 #86, ACT-20 #87, ACT-21 #88 y ACT-23 #90 |
| P2 | ¿Las acciones correctivas sobre los requisitos de calidad resuelven la desviación que las originó? | RNF-01 a RNF-06 (#39, #40, #41, #42, #43 y #44) |
| P3 | ¿Las desviaciones detectadas reciben una acción correctiva a tiempo? | Riesgos de gestión del proyecto: RSG-04 #49, RSG-10 #55 y RSG-15 #60 |
| P4 | ¿El costo del proyecto se mantiene dentro de la línea base? | RSG-12 #57 ("Los costos de la nube y de los servicios superan el presupuesto") |
 
## 4. KPI
 
La **meta** es el valor que se espera alcanzar; el **umbral de alerta** es el valor a partir del cual el proceso se considera desviado y debe analizarse. Todos los KPI miden el proceso, es decir, cómo trabaja el equipo, y no el producto.
 
| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 Cumplimiento de las revisiones de seguimiento | P1 | Revisiones de seguimiento realizadas en la semana planificada / revisiones planificadas × 100. Se planifica una revisión por semana, en la que se compara el avance real de las actividades de la ruta crítica con el Roadmap del Project. Una revisión cuenta como realizada si queda registrada en el Project o en un issue, con la fecha, el estado de las actividades críticas y las desviaciones encontradas. Se calcula cada semana y se consolida al cierre de cada incremento. | Razón (%) | 100 % | Menos de 90 % | **Meta:** las 15 actividades de la ruta crítica tienen holgura 0, así que una semana sin revisión es una semana en la que un retraso puede pasar inadvertido. **Umbral:** el proyecto tiene 20 semanas ([[06b-Presupuesto-Curva-S]]); por debajo de 90 % se han omitido más de dos revisiones, y el seguimiento deja de ser confiable. La revisión semanal también incluye, cada 15 días, la revisión de los riesgos de nivel alto que exige [[05a-Intro-Gestion-Riesgos]]. |
| KPI-2 Eficacia de las acciones correctivas sobre requisitos de calidad | P2 | Acciones correctivas cuya reevaluación confirma que el RNF afectado vuelve a cumplirse / acciones correctivas cerradas × 100. Se cuentan las acciones correctivas originadas por una desviación frente a un RNF (#39 a #44). El dato sale de los issues de acción correctiva, que deben enlazar el RNF afectado y la evidencia de la nueva evaluación. Se calcula al cierre de cada incremento. | Razón (%) | 100 % | Menos de 80 % | **Meta:** la caracterización de A02 establece que una acción correctiva solo se cierra cuando hay evidencia de que la desviación fue atendida (CMMI PMC SP 2.3, [[07d-Proceso-Evaluacion-control-proyecto]]). **Umbral:** si menos de 4 de cada 5 acciones funcionan, las desviaciones de calidad se acumulan hasta ACT-20 #87, la verificación integral, que está en la ruta crítica. |
| KPI-3 Tiempo de respuesta ante desviaciones | P3 | Promedio de días laborables entre el registro de una desviación y la aprobación de su acción correctiva. Se cuentan las desviaciones registradas como issue (de cronograma, de costo o de calidad). Las fechas salen del issue de la desviación y del comentario o cambio de estado en que se aprueba la acción. Se calcula al cierre de cada incremento. | Razón (días laborables) | 3 días o menos | Más de 5 días | **Meta:** 3 días queda por debajo de la desviación estándar de la ruta crítica (3,7 días, calculada con las desviaciones PERT de sus 15 actividades), así que el tiempo de decidir no supera la variabilidad normal del cronograma (Sesión 13, diap. 41). **Umbral:** 5 días laborables es una semana completa; si una desviación pasa una revisión semanal sin acción aprobada, el control no está funcionando. |
| KPI-4 Desviación del costo acumulado frente a la curva S | P4 | (Costo real acumulado − costo planificado acumulado) / costo planificado acumulado × 100. El costo planificado se toma de la curva S de [[06b-Presupuesto-Curva-S]]. El costo real suma las horas registradas por cada integrante, valoradas con el costo por hora del presupuesto, más los gastos de infraestructura y licencias causados. Se calcula cada semana. | Razón (%) | 0 % o menos | Más de 5 % | **Meta:** la línea base de costos ($270.250.513) ya incluye la reserva de contingencia calculada para los 16 riesgos, así que no debería superarse. **Umbral:** pasar de 5 % significa consumir la mitad de la reserva de gestión, que equivale al 10 % de la línea base y requiere autorización y control de cambios ([[06b-Presupuesto-Curva-S]]); a partir de ese punto hay que analizar la causa y evaluar una replanificación (ISO 6.3.2.3 c.2). |
 
**Fuentes:** Espinosa Bedoya, A. *Método GQM* [Diapositivas, Sesión 13] (diap. 41). Calidad de Software (3007849), Universidad Nacional de Colombia, sede Medellín. Datos del cronograma tomados de los issues ACT-01 a ACT-23 (#68 a #90); presupuesto y curva S tomados de [[06b-Presupuesto-Curva-S]].
 