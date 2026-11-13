# Paso 2.3 — Necesidades de los Interesados

_Derivadas de los actores y las necesidades de negocio: qué necesita
cada actor para que se cumpla la necesidad de negocio._

| ID | Interesado | Necesidad | Relacionada con (necesidad de negocio) |
|---|---|---|---|
| NI-01 | Ciudadano (usuario de la app) | Necesita recibir información oportuna, confiable y comprensible sobre las emergencias que puedan afectar su ubicación, para tomar decisiones de protección. | N-1, N-6, N-10 |
| NI-02 | Ciudadano (usuario de la app) | Necesita comunicar situaciones de emergencia a las autoridades de manera sencilla, proporcionando información sobre la ubicación y el tipo de incidente.| N-2 |
| NI-03 | Ciudadano (usuario de la app) | Necesita conocer si su reporte fue recibido y contar con información que le permita comprender qué acciones debe realizar ante una emergencia. | N-2, **N-3, N-6**|
| NI-04 | Ciudadano con discapacidad | Necesita acceder, comprender e interactuar de manera autónoma con la información y los procesos de reporte y recepción de alertas, independientemente de sus capacidades. | **N-1**, N-6 |
| NI-05 | Administrador del sistema | Necesita conocer, revisar y gestionar la información de las emergencias y los reportes ciudadanos, incluyendo su ubicación, tipo y gravedad para identificar las emergencias que requieren mayor atención y darle seguimiento | N-2, N-3, N-4 |
| NI-06 | Administrador del sistema | Necesita consultar información histórica e indicadores de funcionamiento que permitan identificar patrones y oportunidades de mejora en la gestión de emergencias. | N-5 |
| NI-07 | Autoridades / organismos gubernamentales | Necesitan recibir información suficiente, oportuna y geográficamente precisa sobre las emergencias reportadas para verificar los incidentes y evaluar sus posibles consecuencias. | N-2, N-3, N-10 |
| NI-08 | Autoridades / organismos gubernamentales | Necesitan establecer prioridades de atención según la ubicación, el tipo y la gravedad de las emergencias, para tomar decisiones sobre la asignación de recursos y coordinar la respuesta. | N-4, N-7 |
| NI-09 | Equipos de rescate | Necesitan conocer oportunamente la ubicación, naturaleza, gravedad y estado de las emergencias que deben atender, y disponer de información actualizada y coherente con la de las autoridades y demás organismos de respuesta, para preparar y ejecutar una respuesta adecuada, coordinar sus actuaciones y evitar esfuerzos duplicados. |N-2, N-4, N-7 |
| NI-10 | Organizaciones no gubernamentales (ONG) | Necesitan conocer las zonas y comunidades afectadas, así como las necesidades de apoyo relacionadas con las emergencias, para orientar sus actividades humanitarias, sin comprometer la privacidad de los ciudadanos. | N-7 , N-8|
| NI-11 | Analista de calidad / mejora continua | Necesita disponer de indicadores y datos confiables sobre usabilidad, rendimiento, disponibilidad, fiabilidad y atención de incidencias, además de analizar los resultados de evaluaciones, para evaluar la efectividad del sistema y proponer acciones de mejora continua.| N-5, N-6 |
| NI-12 | Equipo de soporte y mantenimiento | Necesita identificar, diagnosticar y dar seguimiento a las fallas e incidencias del sistema para restablecer oportunamente el servicio. | N-5, N-6 |
| NI-13 | Equipo de soporte y mantenimiento | Necesita contar con información técnica suficiente y acceso autorizado a los recursos necesarios para realizar actividades de mantenimiento sin comprometer la seguridad de los datos. | N-6, N-8 |
| NI-14 | Equipo de desarrollo | Necesita disponer de requisitos claros, consistentes, verificables y priorizados que permitan construir una solución alineada con las necesidades de los usuarios y los objetivos del proyecto. | N-1, N-6 |
| NI-15 | Equipo de desarrollo | Necesita conocer las restricciones de seguridad, accesibilidad, rendimiento, integración y escalabilidad para desarrollar una solución que pueda mantenerse y ampliarse a otras regiones. | N-6, N-8, N-9, N-10 |
| NI-16 | Adquiriente / entidad contratante | Necesita evidencias sobre el cumplimiento de los objetivos del piloto en Cali y sobre la calidad y efectividad de la solución, para determinar la conveniencia de su expansión nacional. | N-5, N-9 |
| NI-17 | Adquiriente / entidad contratante | Necesita conocer el avance, los resultados y los riesgos del proyecto para evaluar el cumplimiento del alcance y del plazo previsto de seis meses. | N-9 |
| NI-18 | Ente regulador de protección de datos | Necesita que el tratamiento de la información personal y de ubicación de los ciudadanos cumpla la normativa aplicable y permita verificar las medidas de protección y control de acceso. | N-8 |
| NI-19 | Proveedores tecnológicos | Necesitan contar con información clara sobre los servicios tecnológicos requeridos por EmergAlert y las condiciones de integración con el sistema, para garantizar que los servicios proporcionados funcionen correctamente y contribuyan a la continuidad de la plataforma. | N-6, N-9|
| NI-20 | Ciudadano (usuario de la app) | Necesita disponer de un medio para presentar peticiones, quejas, reclamos y sugerencias (PQRS) relacionadas con el funcionamiento de EmergAlert, así como consultar el estado y las respuestas de sus solicitudes, para comunicar dificultades y contribuir a la mejora continua del sistema.| N-5 |
| NI-21 | Ciudadano (usuario de la app) | Necesita usar la aplicación con facilidad, sin importar su edad, situacion de discapacidad o su experiencia con la tecnología, para consultar alertas y reportar emergencias sin dificultad. | N-11, N-14 |
| NI-22 | Administrador del sistema / Autoridades | Necesitan que la plataforma responda sin demoras al consultar, validar y gestionar reportes y alertas, para no retrasar las decisiones durante una emergencia. | N-3, N-12 |
| NI-23 | Ciudadano (usuario de la app) | Necesita seguir recibiendo las alertas a tiempo aun cuando muchas personas usan la aplicación al mismo tiempo durante una emergencia. | N-6, N-13 |
| NI-23 | Todos los interesados | Necesitan una plataforma siempre activa para poder reportar, administrar y compartir informacion siempre que se necesite en situaciones críticas. | N-6, N-13 |

> Los requisitos funcionales y no funcionales (desglose de estas
> necesidades) se gestionan como **Issues**: cada módulo es un issue padre
> (`tipo:modulo`) y sus requisitos son sub-issues (`tipo:funcional` /
> `tipo:no-funcional`). Se listan, agrupados por módulo, en la vista
> "Registro de Requisitos" del GitHub Project — no en esta página.
