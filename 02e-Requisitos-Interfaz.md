# Paso 2.5 — Requisitos de Interfaz

_Interacciones con otros sistemas o servicios mencionados o inferidos
(APIs, pasarelas de pago, servicios de notificación, etc.)._

| Sistema/Servicio externo | Tipo de interacción | Justificación/Origen |
|---|---|---|
| Sistemas de información del SGC | Bases de datos de alertas de sismos, que describen la emergencia, su foco y su área de afectación (radio en km o polígono). | Explícito (extensión del modelo verbal) |
| Sistemas de información del IDEAM | Bases de datos de alertas de incendios, deslizamientos y crecientes súbitas, que describen la emergencia, su foco y su área de afectación (radio en km o polígono). | Explícito (extensión del modelo verbal) |
| Servicio de notificaciones push | Servicio mediante el cual las alertas llegan a los dispositivos de los ciudadanos. | Explícito (objetivos específicos y requisitos funcionales) |
| Servicio de geolocalización | Proporciona la ubicación del ciudadano para determinar si está dentro del área de afectación y para georreferenciar sus reportes. | Explícito (objetivos específicos y tecnologías) |
| Plataforma de infraestructura en la nube | Servicio externo sobre el que se despliega el backend de EmergAlert. | Inferido (tecnologías: backend escalable basado en la nube) |
