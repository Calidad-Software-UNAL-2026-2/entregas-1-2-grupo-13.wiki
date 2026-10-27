# Paso 2.1 — Actores

_Identificar los actores/roles mencionados o inferibles del modelo verbal
y de la extensión del Paso 1._

Técnica aplicada: lista y mapa de interesados (BABOK 3.2, técnica 10.43).

## Interesados

| Actor/Rol | Descripción | Mencionado explícitamente / Inferido |
|---|---|---|
| Ciudadano (usuario de la app) | Persona que usa la aplicación móvil (iOS/Android) en Cali, ciudad piloto. Es **receptor** de alertas cuando su ubicación está dentro del área de afectación y **reportante** de emergencias (ubicación, tipo de emergencia, tipo de afectación y gravedad preliminar, apoyado en los recursos educativos de la plataforma). También puede enviar PQRS. | Explícito (contexto del proyecto y requisitos funcionales) |
| Ciudadano con discapacidad | Subgrupo de ciudadanos para quienes la app toma como referencia la norma de accesibilidad EN 301 549 (presentación comprensible, contraste visual, compatibilidad con tecnologías de asistencia, navegación accesible). | Explícito (requisitos no funcionales) |
| Ciudadano en zona rural | Subgrupo de ciudadanos de comunidades rurales, que a menudo carecen de infraestructura adecuada para la respuesta a emergencias. | Inferido (contexto: entorno de áreas metropolitanas y rurales) |
| Administrador del sistema | Usa el panel de control para gestionar alertas; valida los reportes ciudadanos antes de que se publiquen como alerta; los descarta o actualiza; ajusta su gravedad; identifica duplicados; consulta la clasificación de prioridad y analiza emergencias pasadas. | Explícito (requisitos funcionales y funcionalidad adicional) |
| Autoridades / organismos gubernamentales | Autoridades competentes que reciben los reportes ciudadanos. Pueden validarlos y ajustar su gravedad, consultan la priorización y orientan sus decisiones sobre la atención de las emergencias. | Explícito (contexto, descripción y extensión del modelo verbal) |
| Servicio Geológico Colombiano (SGC) | Fuente de información sobre sismos. Sus alertas se consideran validadas por su fuente y disparan el lanzamiento de alertas en EmergAlert. | Explícito (extensión del modelo verbal) |
| IDEAM | Instituto de Hidrología, Meteorología y Estudios Ambientales. Fuente de información sobre incendios forestales, deslizamientos y crecientes súbitas. Sus alertas se consideran validadas por su fuente y disparan el lanzamiento de alertas en EmergAlert. | Explícito (extensión del modelo verbal) |
| Equipos de rescate | Organismos de respuesta ante emergencias que comparten el interés en aumentar la resiliencia ante ellas. | Explícito (contexto del proyecto) |
| Organizaciones no gubernamentales (ONG) | Organizaciones que comparten el interés en aumentar la resiliencia ante emergencias. | Explícito (contexto del proyecto) |
| Analista de calidad / mejora continua | Usa el módulo de estadísticas para evaluar la calidad del producto (ISO/IEC 25010) y en uso (ISO/IEC 25019): usabilidad (SUS), fiabilidad, disponibilidad y rendimiento, además de indicadores de gestión (reportes recibidos y validados, alertas emitidas, tiempos de gestión) y PQRS. | Inferido (módulo de estadísticas) |
| Equipo de soporte y mantenimiento | Diagnostica y corrige las incidencias atribuibles a defectos del software en un tiempo promedio no mayor a 24 horas y atiende las PQRS sobre el funcionamiento de la plataforma. | Inferido (requisito de mantenibilidad y mecanismo de PQRS) |
| Equipo de desarrollo | Equipo que construye la solución durante los seis meses del proyecto, en fases de investigación, desarrollo, pruebas y lanzamiento, con desarrollo móvil (iOS/Android) y backend en la nube. | Inferido (duración, fases y tecnologías del proyecto) |
| Adquiriente / entidad contratante | Entidad que contrata el desarrollo del piloto en Cali, con la meta de expandirlo a nivel nacional. | Inferido (alcance: piloto y expansión) |
| Ente regulador de protección de datos | Autoridad encargada de vigilar el cumplimiento de la Ley 1581 de 2012 en el tratamiento de los datos personales y de geolocalización de los ciudadanos. | Inferido (Ley 1581 de 2012 e ISO/IEC 27701) |
| Proveedores tecnológicos | Empresas que suministran los servicios externos de los que depende el sistema (notificaciones push, geolocalización, nube). Los servicios en sí se listan como actores tecnológicos. | Inferido (tecnologías del modelo verbal) |

## Actores tecnológicos (sistemas externos)


| Actor/Rol | Descripción | Mencionado explícitamente / Inferido |
|---|---|---|
| Sistemas de información del SGC y del IDEAM | Bases de datos de alertas de estas entidades, que describen la emergencia, su foco y su área de afectación (radio en km o polígono). | Explícito (extensión del modelo verbal) |
| Servicio de notificaciones push | Servicio mediante el cual las alertas llegan a los dispositivos de los ciudadanos. | Explícito (objetivos específicos y requisitos funcionales) |
| Servicio de geolocalización | Proporciona la ubicación del ciudadano para determinar si está dentro del área de afectación y para georreferenciar sus reportes. | Explícito (objetivos específicos y tecnologías) |
| Plataforma de infraestructura en la nube | Servicio externo sobre el que se despliega el backend de EmergAlert. | Inferido (tecnologías: backend escalable basado en la nube) |

## Mapa de interesados — matriz influencia / impacto

Incluye solo interesados; los actores tecnológicos no se analizan en la matriz. La ubicación de cada actor en un cuadrante es un análisis del equipo.

| | **Impacto bajo** | **Impacto alto** |
|---|---|---|
| **Influencia alta** | Ente regulador de protección de datos, SGC, IDEAM → *Mantenerlos satisfechos* | Autoridades / organismos gubernamentales, Adquiriente, Administrador del sistema, Equipo de desarrollo → *Trabajar de cerca con ellos* |
| **Influencia baja** | Proveedores tecnológicos → *Monitorear* | Ciudadanos (incluidos los subgrupos), Equipos de rescate, ONG, Analista de calidad, Equipo de soporte → *Mantenerlos informados* |