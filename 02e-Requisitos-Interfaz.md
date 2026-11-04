# Paso 2.5 — Requisitos de Interfaz

_Interacciones con otros sistemas o servicios mencionados o inferidos
(APIs, pasarelas de pago, servicios de notificación, etc.)._

**Técnica de apoyo:** BABOK v3, técnica 10.24 — Análisis de Interfaces (Interface Analysis).

| Sistema/Servicio externo | Tipo de interacción | Justificación/Origen |
|---|---|---|
| Sistemas de información del SGC | EmergAlert deberá recibir información sobre eventos sísmicos, incluyendo la ubicación del foco y su área de afectación (radio o polígono), para identificar las zonas potencialmente afectadas y generar las alertas correspondientes. | Explícito (extensión del modelo verbal). Se requiere información del SGC para identificar las áreas de afectación de los sismos.|
| Sistemas de información del IDEAM | EmergAlert deberá recibir información sobre alertas de incendios, deslizamientos y crecientes súbitas, incluyendo el tipo de emergencia, su ubicación y área de afectación, para identificar las comunidades potencialmente expuestas. | Explícito (extensión del modelo verbal). Se contempla información del IDEAM sobre amenazas ambientales y sus áreas de afectación.|
| Servicio de notificaciones push | EmergAlert deberá enviar al servicio externo la información de las alertas de emergencia y los destinatarios correspondientes, para permitir su entrega a los dispositivos móviles de los ciudadanos ubicados en las zonas afectadas.| Explícito (objetivos específicos y requisitos funcionales). El proyecto contempla el envío de alertas mediante notificaciones push en dispositivos iOS y Android.|
| Servicio de geolocalización | EmergAlert deberá obtener la ubicación geográfica del ciudadano para determinar si se encuentra dentro del área de afectación de una emergencia y asociar una ubicación a los reportes enviados.|Explícito (objetivos específicos y tecnologías). Se requiere información de ubicación para personalizar las alertas y georreferenciar los reportes ciudadanos.|
| Plataforma de infraestructura en la nube | EmergAlert deberá utilizar los servicios de infraestructura en la nube necesarios para ejecutar su backend y gestionar los recursos de procesamiento y almacenamiento requeridos por el sistema.| Inferido (tecnologías del proyecto). Se contempla un backend escalable basado en la nube para gestionar grandes volúmenes de información.|
