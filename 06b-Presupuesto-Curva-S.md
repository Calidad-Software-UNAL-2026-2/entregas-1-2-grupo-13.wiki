# Paso 6.4 — Presupuesto y Curva S

El presupuesto de EmergAlert se estableció a partir de la estimación del esfuerzo, la duración del proyecto, los recursos humanos, la infraestructura tecnológica, las licencias comerciales y las reservas. Se consideró un equipo de cinco integrantes con dedicación exclusiva durante cinco meses, vinculados mediante contratos laborales a término indefinido.

## Presupuesto consolidado

| Concepto | Valor (COP) |
|---|---:|
| Recursos humanos | $242.121.833 |
| Infraestructura tecnológica y publicación | $4.022.305 |
| Licencias comerciales | $3.227.875 |
| **Presupuesto base** | **$249.372.013** |
| Reserva de contingencia | $20.878.500 |
| **Línea base de costos** | **$270.250.513** |
| Reserva de gestión | $27.025.051 |
| **Presupuesto total del proyecto** | **$297.275.564** |

El detalle de los cálculos, las fuentes de costos y los supuestos adoptados se encuentra en el archivo Excel consolidado del Paso 6.

## Reservas

| Concepto | Valor (COP) | Justificación |
|---|---:|---|
| Reserva de contingencia | $20.878.500 | Se calculó mediante el Valor Monetario Esperado (VME) de los 16 riesgos identificados en el Paso 5, considerando sus probabilidades de ocurrencia y los impactos económicos asociados a su materialización. Se tuvieron en cuenta únicamente los costos adicionales que no pueden ser absorbidos por los recursos ya presupuestados. Forma parte de la línea base de costos. |
| Reserva de gestión | $27.025.051 | Corresponde al 10 % de la línea base de costos. Se estableció considerando la incertidumbre tecnológica, la dependencia de servicios externos, la baja reutilización de componentes y las exigencias de disponibilidad y escalabilidad del sistema. Se destina a atender trabajos imprevistos comprendidos dentro del alcance del proyecto y su utilización está sujeta a autorización y control de cambios. No forma parte de la línea base de costos. |

## Curva S

La Curva S representa el costo planificado acumulado durante las 20 semanas de ejecución del proyecto. Para su construcción se distribuyeron temporalmente los costos laborales, las licencias comerciales, la infraestructura tecnológica y la reserva de contingencia, considerando el cronograma y las ventanas de exposición de los riesgos.

<img width="800" height="400" alt="Imagen1" src="https://github.com/user-attachments/assets/75934487-b98c-4bde-be4b-11701b95979f" />

### Análisis del comportamiento de la Curva S

La curva presenta un comportamiento predominantemente lineal, explicado por la estructura de costos del proyecto. Los recursos humanos y las licencias comerciales recurrentes representan aproximadamente el 90,79 % de la línea base de costos y mantienen un costo relativamente constante durante la ejecución.

Esta condición responde a la vinculación de cinco trabajadores con remuneración mensual y dedicación exclusiva. Por tanto, las variaciones en el esfuerzo requerido por las actividades no generan necesariamente variaciones proporcionales en el costo laboral de cada periodo.

Para contrastar este comportamiento, se construyó una curva de esfuerzo acumulado a partir de las 23 actividades del cronograma, distribuyendo el esfuerzo estimado de cada actividad dentro de su duración esperada mediante PERT.

<img width="800" height="400" alt="Imagen2" src="https://github.com/user-attachments/assets/9ab7c4c3-e26a-4434-a737-9a867d4b26a9" />

La comparación evidencia variaciones en la intensidad del trabajo planificado, mientras que los costos mantienen una tendencia más estable. Las desviaciones respecto al comportamiento lineal se explican principalmente por la incorporación del entorno piloto, las pruebas de carga, la publicación de las aplicaciones y la distribución temporal de la reserva de contingencia.

En consecuencia, no se fuerza una geometría sigmoidal convencional, sino que se conserva una representación coherente con la estructura económica del proyecto.

La línea base alcanza un valor acumulado de **$270.250.513 COP** al finalizar la semana 20. La reserva de gestión se mantiene fuera de esta curva, estableciendo un límite total de financiación de **$297.275.564 COP**.

---

## Resumen y conclusión del trabajo práctico en GitHub Projects

La planificación de EmergAlert se consolidó en GitHub Projects mediante la organización de las actividades derivadas de la EDT, su estimación, la asignación de recursos, el establecimiento de dependencias y la definición de hitos.

Los principales resultados obtenidos fueron:

| Elemento | Resultado |
|---|---|
| Actividades planificadas | 23 |
| Hitos | 6 |
| Requisitos funcionales | 26 |
| Esfuerzo de implementación funcional seleccionado | 1.911,72 horas-persona |
| Esfuerzo de los demás paquetes de trabajo | 872 horas-persona |
| Esfuerzo total estimado | 2.783,72 horas-persona |
| Recursos humanos | 5 integrantes |
| Capacidad laboral planificada | 4.000 horas-persona |
| Duración esperada mediante PERT | 100 días laborables |
| Duración del cronograma | 20 semanas |
| Actividades pertenecientes a la ruta crítica | 15 |
| Línea base de costos | $270.250.513 COP |
| Presupuesto total | $297.275.564 COP |

### Hitos del proyecto

| Hito | Entregable | Semana de finalización |
|---|---|---:|
| H-01 | Planificación y formalización del proyecto completadas | 1 |
| H-02 | Arquitectura y entorno base preparados | 4 |
| H-03 | Incremento 1 — Reportes y gestión de emergencias completado | 8 |
| H-04 | Incremento 2 — Alertas geolocalizadas completado | 12 |
| H-05 | Incremento 3 — Priorización y servicios complementarios completado | 17 |
| H-06 | Integración, validación y entrega final completadas | 20 |

### Ruta crítica

La aplicación del método CPM permitió identificar la siguiente secuencia de actividades críticas, cuya holgura total es igual a cero:

**ACT-01 → ACT-02 → ACT-04 → ACT-06 → ACT-08 → ACT-09 → ACT-11 → ACT-12 → ACT-13 → ACT-15 → ACT-18 → ACT-19 → ACT-20 → ACT-21 → ACT-23**

Esta secuencia requiere especial seguimiento durante la ejecución, puesto que los retrasos en sus actividades pueden afectar directamente la fecha de finalización del proyecto.

### Conclusión

La planificación permitió integrar el alcance, la estimación del esfuerzo, el cronograma, los recursos, los riesgos y el presupuesto en una propuesta coherente y trazable. La aplicación de FPA y Planning Poker permitió contrastar las estimaciones de implementación funcional, mientras que PERT y CPM facilitaron la determinación de la duración esperada, las holguras y la ruta crítica.

El cronograma resultante contempla una duración de 20 semanas, compatible con la restricción temporal de seis meses establecida para EmergAlert. Asimismo, el presupuesto incorpora reservas diferenciadas para los riesgos identificados y las incertidumbres no previstas.

GitHub Projects permite centralizar la planificación y facilitar el seguimiento de las actividades, los hitos y las dependencias. Los cálculos detallados se complementan mediante el archivo Excel consolidado, proporcionando una base de referencia para el posterior monitoreo y control del proyecto.

[Consultar planificación en GitHub Projects](https://github.com/orgs/Calidad-Software-UNAL-2026-2/projects/18/views/2)
