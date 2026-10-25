# Paso 2.1 — Actores

_Identificar los actores/roles mencionados o inferibles del modelo verbal
y de la extensión del Paso 1._

Técnica aplicada: lista y mapa de interesados (BABOK 3.2, técnica 10.43).

## Interesados

| Actor/Rol | Descripción | Mencionado explícitamente / Inferido |
|---|---|---|
| Ciudadano (usuario de la app) | Persona que instala la aplicación móvil (iOS/Android) en Cali, zona piloto. Cumple dos roles: **receptor** de alertas según su ubicación y **reportante** de emergencias (ubicación + tipo). | Explícito (contexto del proyecto y requisitos funcionales) |
| Ciudadano con discapacidad| Subgrupo de ciudadanos que requiere que la app cumpla la norma de accesibilidad UNE-EN 301549 y una interfaz apta para todas las edades. | Explícito (requisitos no funcionales, extensión del modelo verbal) |
| Ciudadano en zona rural | Subgrupo de ciudadanos ubicados en zonas con infraestructura limitada para la respuesta a emergencias. | Inferido (contexto del proyecto) |
| Administrador del sistema | Usa el panel de control para gestionar alertas, revisar reportes ciudadanos, consultar el reporte de prioridad y analizar datos de emergencias pasadas. | Explícito (requisitos funcionales y funcionalidad adicional de la extensión) |
| Autoridades / organismos gubernamentales | Entidades competentes en la gestión de emergencias (p. ej., la entidad municipal de gestión del riesgo de Cali y, en la expansión, la UNGRD). Reciben los reportes y deciden cómo atender cada emergencia. | Explícito (contexto y descripción del proyecto, extensión del modelo verbal) |
| Equipos de rescate | Bomberos, Defensa Civil, Cruz Roja y otros organismos de primera respuesta que atienden las emergencias en terreno. | Explícito (contexto del proyecto) |
| Organizaciones no gubernamentales (ONG) | Organizaciones que apoyan la atención humanitaria y la resiliencia de las comunidades. | Explícito (contexto del proyecto) |
| Analista de calidad / mejora continua | Usa el módulo de estadísticas para evaluar la efectividad del sistema (SUS, disponibilidad, rendimiento, fiabilidad, tiempo de atención de reportes graves) según ISO 25000. | Inferido (módulo de estadísticas) |
| Equipo de soporte y mantenimiento | Atiende las incidencias del sistema y debe resolverlas en un tiempo promedio inferior a 24 horas. | Inferido (requisito de mantenibilidad) |
| Equipo de desarrollo | Equipo que construye la solución durante los seis meses del proyecto: análisis, desarrollo móvil (iOS/Android), backend en la nube y pruebas, hasta el lanzamiento. | Inferido (duración, fases y tecnologías del proyecto) |
| Patrocinador / entidad contratante | Entidad que financia el piloto en Cali y decide si se expande a nivel nacional. | Inferido (alcance: piloto y expansión) |
| Ente regulador de protección de datos | Autoridad de protección de datos personales en Colombia (Superintendencia de Industria y Comercio). Vigila el tratamiento de los datos de ubicación y personales. | Inferido (requisitos de seguridad, ISO/IEC 27701) |
| Proveedores tecnológicos | Empresas que suministran los servicios externos del sistema. Son interesados porque tienen una relación contractual con el proyecto y de su nivel de servicio depende la disponibilidad de EmergAlert. Los servicios en sí se listan como actores tecnológicos. | Inferido (tecnologías del modelo verbal) |

## Actores tecnológicos (sistemas externos)

Sistemas con los que EmergAlert interactúa. Sus interfaces se detallan en [02e-Requisitos-Interfaz](02e-Requisitos-Interfaz).

| Actor/Rol | Descripción | Mencionado explícitamente / Inferido |
|---|---|---|
| Servicio de notificaciones push | Servicio de las plataformas móviles que entrega las alertas a los dispositivos. | Explícito (objetivos específicos y requisitos funcionales) |
| Servicio de geolocalización | Proporciona la ubicación del usuario para segmentar alertas y georreferenciar reportes. | Explícito (objetivos específicos y tecnologías) |
| Plataforma de nube (backend) | Infraestructura escalable que aloja el backend y gestiona grandes volúmenes de datos. | Explícito (tecnologías) |
| Base de datos de emergencias | Repositorio de emergencias con el que se integra el sistema. | Explícito (objetivos específicos) |

## Mapa de interesados — matriz influencia / impacto

Incluye solo interesados.

| | **Impacto bajo** | **Impacto alto** |
|---|---|---|
| **Influencia alta** | Ente regulador de protección de datos → *Mantenerlo satisfecho* | Autoridades / organismos gubernamentales, Patrocinador, Administrador del sistema, Equipo de desarrollo → *Trabajar de cerca con ellos* |
| **Influencia baja** | Proveedores tecnológicos → *Monitorear* | Ciudadanos (incluidos los subgrupos), Equipos de rescate, ONG, Analista de calidad, Equipo de soporte → *Mantenerlos informados* |

