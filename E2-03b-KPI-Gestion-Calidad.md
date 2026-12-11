# Entrega 2 · Paso 3b — KPI del proceso de Gestión de la calidad (E07)
 
## 1. Identificación del proceso
 
- **Proceso:** E07 — Gestión de la calidad (ISO/IEC/IEEE 12207:2017, cláusula 6.2.5).
- **Caracterización en la Entrega 1:** [[07c-Proceso-Gestion-Calidad]]
- **Por qué fue crítico:** Calidad / Riesgos, según [[07a-Aplicacion-Normativa]]. Establece los objetivos, indicadores, criterios y métodos con los que se evalúan el rendimiento, la disponibilidad, la seguridad, la accesibilidad y la usabilidad de EmergAlert; una gestión deficiente genera inconsistencias entre los requisitos y los resultados, y aumenta el riesgo de incumplir los criterios de aceptación acordados con el adquiriente.
 
## 2. Objetivo GQM
 
> Objetivo: Analizar el proceso de gestión de la calidad (E07) con el propósito de controlarlo con respecto a la cobertura de la evaluación de los requisitos de calidad, la recurrencia de los incumplimientos y la prevención de los riesgos que amenazan los objetivos de calidad, desde el punto de vista del analista de calidad / mejora continua, en el contexto del desarrollo iterativo e incremental de EmergAlert (tres incrementos internos en 100 días laborables, con piloto en Cali).
 
## 3. Preguntas
 
Las preguntas permiten juzgar el objetivo y se derivan de los dos criterios que hicieron crítico al proceso en la Entrega 1: la calidad (P1 y P2) y los riesgos (P3).
 
| # | Pregunta | Origen |
|---|---|---|
| P1 | ¿Se evalúan en cada incremento los requisitos de calidad que el plan de gestión de la calidad prevé evaluar? | RNF-01 a RNF-06 (#39, #40, #41, #42, #43 y #44) |
| P2 | ¿Los incumplimientos de calidad ya tratados vuelven a aparecer en incrementos posteriores? | RNF-01 a RNF-06 (#39, #40, #41, #42, #43 y #44) |
| P3 | ¿Los riesgos que amenazan los objetivos de calidad tienen su acción preventiva en marcha antes de cada incremento? | RSG-01 #46, RSG-02 #47, RSG-08 #53, RSG-09 #54 y RSG-11 #56 |
 
## 4. KPI
 
La **meta** es el valor que se espera alcanzar; el **umbral de alerta** es el valor a partir del cual el proceso se considera desviado y debe analizarse. Todos los KPI miden el proceso, es decir, cómo trabaja el equipo, y no el producto.
 
| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 Cobertura de la evaluación de los requisitos de calidad | P1 | RNF evaluados con evidencia registrada en el incremento / RNF que el plan de gestión de la calidad programó evaluar en ese incremento × 100. Un RNF cuenta como evaluado cuando su resultado queda registrado en su issue (#39 a #44) o en el issue de la medida correspondiente, con la fecha y la evidencia. Se calcula al cierre de cada incremento. | Razón (%) | 100 % | Menos de 83 % | **Meta:** E07 se seleccionó para gestionar la calidad durante todo el desarrollo, *"evitando que la calidad dependa únicamente de las pruebas finales"* ([[07c-Proceso-Gestion-Calidad]]), así que todo RNF programado debe evaluarse en su incremento. **Umbral:** cuando el incremento programa los seis RNF, menos de 83 % significa que quedaron dos o más sin evaluar, y su verificación se acumula en ACT-20 #87, la verificación integral, que está en la ruta crítica. |
| KPI-2 Tasa de recurrencia de incumplimientos de calidad | P2 | Incumplimientos de un RNF que reaparecen en un incremento posterior al cierre de su acción correctiva / incumplimientos de RNF con acción correctiva cerrada × 100. Se cuenta como recurrencia un nuevo incumplimiento del mismo RNF y por la misma causa registrada. El dato sale de los issues de acción correctiva, que enlazan el RNF afectado y su causa. Se calcula al cierre de cada incremento. | Razón (%) | 0 % | Más de 0 % | **Meta:** una acción correctiva elimina la causa *"para que no se repita"* (Sesión 18, diap. 8). **Umbral:** coincide con la meta, como permite el molde E2-03a; cualquier recurrencia indica que se corrigió el síntoma y no la causa, y debe analizarse. El KPI complementa a la eficacia de las acciones correctivas de [[E2-03c-KPI-Evaluacion-Control]]: aquel mide si la acción funciona al cerrarse, y este, si el resultado se sostiene en los incrementos siguientes. |
| KPI-3 Cobertura preventiva de los riesgos de calidad | P3 | Riesgos de calidad con su acción preventiva en curso o terminada al inicio del incremento / riesgos de calidad con estrategia Mitigar o Evitar × 100. Se cuentan los cinco riesgos ligados a los requisitos de calidad: RSG-01 #46, RSG-02 #47, RSG-08 #53, RSG-09 #54 y RSG-11 #56. El estado de cada acción sale de su issue de riesgo y de la vista Registro de Riesgos del Project. Se calcula al inicio de cada incremento. | Razón (%) | 100 % | Menos de 100 % | **Meta:** los cinco riesgos tienen estrategia Mitigar o Evitar en el Registro de Riesgos, y la caracterización de E07 usa esos riesgos para planificar acciones preventivas (tarea 6.2.5.3 c.2). **Umbral:** coincide con la meta, como permite el molde E2-03a, porque basta un riesgo sin acción para exponer un objetivo de calidad: cuatro de los cinco tienen impacto alto en el Registro de Riesgos y afectan la disponibilidad, el rendimiento o la seguridad. |
 
**Fuentes:** Espinosa Bedoya, A. *Mejora del Proceso de Software* [Diapositivas, Sesión 18] (diap. 8). Calidad de Software (3007849), Universidad Nacional de Colombia, sede Medellín. Requisitos tomados de los issues RNF-01 a RNF-06 (#39 a #44) y riesgos, de los issues RSG-01 a RSG-16 (#46 a #61).
 