# Paso 2.1 — Actores

_Identificar los actores/roles mencionados o inferibles del modelo verbal
y de la extensión del Paso 1._

Técnica aplicada: lista y mapa de interesados (BABOK 3.2, técnica 10.43).

## Interesados

| Actor/Rol | Descripción | Mencionado explícitamente / Inferido |
|---|---|---|
| Ciudadano (usuario de la app) | Persona que instala la aplicación móvil (iOS/Android) en Cali, zona piloto. Es **receptor** de alertas cuando su ubicación está dentro del área de afectación y **reportante** de emergencias (ubicación, tipo de emergencia, tipo de afectación y gravedad preliminar, apoyado en los recursos educativos de la plataforma). También puede enviar PQRS. | Explícito (contexto del proyecto y requisitos funcionales) |
| Ciudadano con discapacidad | Subgrupo de ciudadanos que requiere que la app tome como referencia la norma de accesibilidad EN 301 549 (contraste, compatibilidad con tecnologías de asistencia, navegación accesible). | Explícito (requisitos no funcionales) |
| Ciudadano en zona rural | Subgrupo de ciudadanos ubicados en zonas con infraestructura limitada para la respuesta a emergencias. | Explícito (contexto del proyecto) |
| Administrador del sistema | Usa el panel de control para gestionar alertas; valida los reportes ciudadanos antes de que se publiquen como alerta; los descarta o actualiza; ajusta su gravedad; identifica duplicados; consulta la clasificación de prioridad y analiza emergencias pasadas. | Explícito (requisitos funcionales y funcionalidad adicional) |
| Autoridades / organismos gubernamentales | Entidades competentes en la gestión de emergencias (p. ej., la entidad municipal de gestión del riesgo de Cali y, en la expansión, la UNGRD). Pueden validar reportes y ajustar su gravedad, consultan la priorización y deciden cómo atender cada emergencia. | Explícito (contexto, descripción y extensión del modelo verbal) |
| Servicio Geológico Colombiano (SGC) | Entidad oficial de monitoreo sísmico. Sus alertas de sismos, con foco y área de afectación, se consideran validadas por su fuente y disparan alertas en EmergAlert. | Explícito (extensión del modelo verbal) |
| IDEAM | Instituto de Hidrología, Meteorología y Estudios Ambientales. Sus alertas por incendios forestales, deslizamientos y crecientes súbitas se consideran validadas por su fuente y disparan alertas en EmergAlert. | Explícito (extensión del modelo verbal) |
| Equipos de rescate | Bomberos, Defensa Civil, Cruz Roja y otros organismos de primera respuesta que atienden las emergencias en terreno. | Explícito (contexto del proyecto) |
| Organizaciones no gubernamentales (ONG) | Organizaciones que apoyan la atención humanitaria y la resiliencia de las comunidades. | Explícito (contexto del proyecto) |
| Analista de calidad / mejora continua | Usa el módulo de estadísticas para evaluar la calidad del producto (ISO/IEC 25010) y en uso (ISO/IEC 25019): usabilidad (SUS), fiabilidad, disponibilidad y rendimiento, además de indicadores de gestión (reportes recibidos y validados, alertas emitidas, tiempos de gestión) y PQRS. | Inferido (módulo de estadísticas) |
| Equipo de soporte y mantenimiento | Diagnostica y corrige las incidencias atribuibles a defectos del software en un tiempo promedio inferior a 24 horas y atiende las PQRS sobre el funcionamiento de la plataforma. | Inferido (requisito de mantenibilidad y mecanismo de PQRS) |
| Equipo de desarrollo | Equipo que construye la solución durante los seis meses del proyecto: investigación, desarrollo móvil (iOS/Android), backend en la nube, pruebas y lanzamiento. | Inferido (duración, fases y tecnologías del proyecto) |
| Adquiriente / entidad contratante | Entidad que financia el piloto en Cali y decide si se expande a nivel nacional. | Inferido (alcance: piloto y expansión) |
| Ente regulador de protección de datos | Autoridad de protección de datos personales en Colombia (Superintendencia de Industria y Comercio). Vigila el tratamiento de los datos personales y de ubicación. | Inferido (Ley 1581 de 2012 e ISO/IEC 27701) |
| Proveedores tecnológicos | Empresas que suministran los servicios externos del sistema. Son interesados porque tienen una relación contractual con el proyecto y de su nivel de servicio depende la disponibilidad de EmergAlert. Los servicios en sí se listan como actores tecnológicos. | Inferido (tecnologías del modelo verbal) |

## Actores tecnológicos (sistemas externos)

| Actor/Rol | Descripción | Mencionado explícitamente / Inferido |
|---|---|---|
| Sistemas de información del SGC y del IDEAM | Fuentes oficiales externas de alertas: describen cada emergencia, su foco y su área de afectación (radio o polígono). | Explícito (extensión del modelo verbal) |
| Servicio de notificaciones push | Servicio de las plataformas móviles que entrega las alertas a los dispositivos. | Explícito (objetivos específicos y requisitos funcionales) |
| Servicio de geolocalización | Proporciona la ubicación del usuario para determinar si está dentro del área de afectación y georreferenciar reportes. | Explícito (objetivos específicos y tecnologías) |
| Plataforma de infraestructura en la nube | Servicio externo que provee los servidores, el almacenamiento y el escalado sobre los que se despliega el backend de EmergAlert. | Explícito (tecnologías: backend escalable basado en la nube) |

## Mapa de interesados — matriz influencia / impacto

Incluye solo interesados; los actores tecnológicos no se analizan en la matriz.

| | **Impacto bajo** | **Impacto alto** |
|---|---|---|
| **Influencia alta** | Ente regulador de protección de datos, SGC, IDEAM → *Mantenerlos satisfechos* | Autoridades / organismos gubernamentales, Adquiriente, Administrador del sistema, Equipo de desarrollo → *Trabajar de cerca con ellos* |
| **Influencia baja** | Proveedores tecnológicos → *Monitorear* | Ciudadanos (incluidos los subgrupos), Equipos de rescate, ONG, Analista de calidad, Equipo de soporte → *Mantenerlos informados* |