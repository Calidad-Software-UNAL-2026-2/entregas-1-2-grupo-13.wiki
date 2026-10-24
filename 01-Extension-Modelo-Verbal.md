# Paso 1 — Extensión del Modelo Verbal

## Descripción "EmergAlert"
El proyecto “EmergAlert” consiste en el desarrollo de una plataforma de alertas instantáneas destinada a informar a los usuarios sobre situaciones de emergencia en tiempo real. Entre sus objetivos generales se encuentra la creación de una aplicación móvil que permita la recepción de alertas, así como el envío de reportes desde los usuarios hacia las autoridades competentes.

Los objetivos específicos incluyen el desarrollo de un sistema de alertas basado en geolocalización; para enviar alertas personalizadas según la ubicación del usuario, la integración de una base de datos de emergencias y la implementación de un sistema de notificaciones push. La duración estimada del proyecto es de seis meses, distribuidos en fases de investigación, desarrollo, pruebas y lanzamiento.

Las tecnologías a utilizar incluyen desarrollo en plataformas móviles (iOS y Android), servicios de geolocalización, y un backend escalable basado en la nube que permita gestionar grandes volúmenes de datos. El alcance del proyecto abarca inicialmente una ciudad piloto, Cali; con la meta de expandirse a nivel nacional (Colombia) en el futuro.

## Requisitos Funcionales

- Los ciudadanos recibirán alertas en tiempo real sobre emergencias cercanas a su ubicación, facilitadas a través de notificaciones push en la aplicación.

- Los usuarios podrán reportar situaciones de emergencia, indicando su localización y el tipo de emergencia.

- Los administradores del sistema tendrán acceso a un panel de control donde podrán gestionar las alertas, revisar los reportes enviados por los usuarios y analizar datos sobre emergencias pasadas.

- Módulo de estadísticas que permita evaluar la efectividad del sistema y realizar mejoras continuas, donde se encontrará metricas de usabilidad, fiabilidad, disponibilidad y rendimiento especificados del modelo verbal y la ISO 25000.

## Requisitos no funcionales

- La usabilidad será prioritaria, con una interfaz amigable y fácil de navegar, orientada a usuarios de todas las edades.

- El rendimiento del sistema deberá asegurar un tiempo de respuesta inferior a 2 segundos para la recepción de alertas y la interacción en la aplicación.

- La disponibilidad se establecerá en un 99.9%, garantizando que el sistema esté operativo en todo momento, especialmente durante emergencias. 

- En cuanto a la accesibilidad, la aplicación se desarrollará cumpliendo con estándares de accesibilidad __UNE-EN 301549__ para garantizar su uso por personas con discapacidad.

- Además, la escalabilidad del sistema permitirá soportar un aumento en la cantidad de usuarios sin deteriorar su rendimiento.

## Requisitos de calidad
- El tiempo máximo de respuesta al recibir una alerta no exceda los 2 segundos.
> Se encuentra en una incosistencia en: "El tiempo máximo de respuesta al recibir una alerta no exceda los 5 segundos", ya que en los requisitos NO funcionales se establecio dichas respuesta deben ser menor a 2 segundos, por eso tomamos el menor valor.

- Las medidas de seguridad incluyan encriptación de datos y autenticación de usuarios para proteger la información sensible segun ISO/IEC 27701, y el estandar OWASP ASVS.

- El nivel mínimo aceptable de usabilidad, medido con el SUS (System Usability Scale), deberá superar 70 puntos, indicando una experiencia de usuario positiva.

- Las métricas de confiabilidad se establecerán con un objetivo del 99% de disponibilidad 
> En este requisito, notamos una incosistencia en modelo verdad, orignalmente establece que:"Las métricas de confiabilidad se establecerán con un objetivo del 95% de disponibilidad", sin embargo en los requisitos no funcionales ya se habia se establecido que la disponibilidad sería del 99%, por este razon tomamos el mayor porcentaje.

- La ~~mantenibilidad~~ fiabilidad del sistema se medirá mediante el tiempo promedio de resolución de incidencias, que no deberá exceder las 24 horas.

## Justificación 
Las ideas clave que sustentan el proyecto son la inmediatez, la accesibilidad y la fiabilidad de la información. Estas se ven reflejadas de mejor manera en lo requisito no funcionales planteados y ayudan a justificarlos mismos.

El medio de los requisitos de calidad asegurarán que “EmergAlert” no solo sea funcional, sino también seguro y eficiente, contribuyendo de manera significativa a la gestión de emergencias en la comunidad.

## Funcionalidad adicional propuesta por el equipo

Sistema de priorizacion de reportes hechos por usuarios basados en localizacion, tipo y gravedad de la emergencia.

Esto genera un reporte de prioridad en el panel administrativo para que las autoridades y administradores puedan consultar y tomar accion frente al desastre natural.

## Requisito de calidad asociado

El tiempo promedio de la atencion de los reportes graves de usuarios por parte de las autoridades menor a un tiempo x. 

## Justificación de la decisión

Para las autoridades es importante poder clasificar las emergencias y enfocar los recursos disponibles para los más necesitados.