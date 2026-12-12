# Paso 1 — Extensión del Modelo Verbal

## Contexto del proyecto "EmergAlert"

En un mundo donde los desastres naturales y las emergencias son cada vez más frecuentes, la necesidad de un sistema eficaz de comunicación se vuelve crucial. En diversas regiones de Colombia, la falta de información oportuna puede resultar en pérdidas humanas y materiales significativas. En este contexto, el proyecto “EmergAlert” surge como una respuesta a la creciente demanda de soluciones tecnológicas que permitan alertar a la población de manera rápida y efectiva ante situaciones de emergencia, como terremotos, incendios forestales, deslizamientos y crecientes súbitas.

> Aclaración de alcance: El modelo verbal menciona 'otros desastres' sin especificarlos. Para el piloto se delimitan las emergencias a terremotos, incendios forestales, deslizamientos y crecientes súbitas, por ser los eventos con fuente oficial de alertas en Colombia (SGC e IDEAM).

El entorno donde se plantea implementar el software abarca áreas metropolitanas y rurales, donde las comunidades a menudo carecen de infraestructura adecuada para la respuesta a emergencias.

Los actores sociales involucrados incluyen a los ciudadanos, organismos gubernamentales, equipos de rescate y organizaciones no gubernamentales, todos ellos con un interés común en aumentar la resiliencia ante emergencias.

La relevancia de “EmergAlert” se manifiesta en su potencial para conectar a la población con información crítica y mejorar la coordinación entre los distintos niveles de respuesta ante emergencias. Este sistema no solo se limitará a enviar alertas, sino que también permitirá la interacción entre los usuarios y las autoridades, creando un ecosistema de comunicación bidireccional que fortalecerá la confianza y la efectividad en la gestión de crisis.


## Descripción "EmergAlert"

El proyecto “EmergAlert” consiste en el desarrollo de una plataforma de alertas instantáneas destinada a informar a los usuarios sobre situaciones de emergencia en tiempo real. Entre sus objetivos generales se encuentra la creación de una aplicación móvil que permita la recepción de alertas, así como el envío de reportes desde los usuarios hacia las autoridades competentes.

Las situaciones de emergencia se delimitarán a, terremotos, incendios forestales, deslizamientos y crecientes súbitas.  

Los objetivos específicos incluyen el desarrollo de un sistema de alertas basado en geolocalización, para enviar alertas personalizadas según la ubicación del usuario; la integración de una base de datos de emergencias y la implementación de un sistema de notificaciones push.

> Aclaración: Se interpreta el 'sistema de geolocalización' del modelo verbal como un sistema de alertas que usa los servicios de geolocalización de los dispositivos, no como el desarrollo de un servicio de posicionamiento propio.

La comunicación de alertas de emergencia se fundamentará en los principios del estándar Common Alerting Protocol (CAP 1.2), que establece un formato común para el intercambio de información sobre emergencias, incluyendo su identificación, ubicación, urgencia y área geográfica de aplicación.

En EmergAlert, la comunicación en tiempo real se entenderá como la transmisión y puesta a disposición oportuna de información sobre emergencias entre el sistema, los ciudadanos y las autoridades competentes, conforme a los tiempos de respuesta establecidos en los requisitos de calidad.

La informacion sobre los desastres naturales provienen del SGC (Servicio Geológico Colombiano - sismos), el IDEAM (Instituto de Hidrología, Meteorología y Estudios Ambientales - Incendios, deslizamientos y crecientes súbitasno) o reportes de usuarios, Las alertas emitidas por el SGC y el IDEAM se consideran validadas por su fuente y se publican sin revisión adicional. Las alertas por medio de reportes de usuarios solo se publican despues de la validacion y aprobación de un usuario administrador. Ademas las alertas presentes en las bases de datos de estas entidades gubernamentales describen la emergencia junto con informacion geografica de las areas de afectación (descrito en km a la redonda, o un polígonos), y el foco. La información geográfica de la emergencia reportada por el usuario procede de la descripción de la emergencia, y la ubicacion geografica del ciudadano.

La duración estimada del proyecto es de seis meses, distribuidos en fases de investigación, desarrollo, pruebas y lanzamiento.
Las tecnologías a utilizar incluyen desarrollo en plataformas móviles (iOS y Android), servicios de geolocalización y un backend escalable basado en la nube que permita gestionar grandes volúmenes de datos.

El alcance del proyecto abarca inicialmente una ciudad piloto, Cali, con la meta de expandirse a nivel nacional (Colombia) en el futuro.

## Requisitos Funcionales
- Los ciudadanos recibirán alertas en tiempo real sobre emergencias cercanas a su ubicación, facilitadas a través de notificaciones push en la aplicación.

  Se entenderá por emergencia cercana aquella donde la ubicacion geografica del usuario se encuentre dentro del area de afectación estimada por el SGC y el IDEAM (radio o polígono), además de establecer el criterio de cercania, proximidad euclidiana al foco donde se presenta la emergencia. El sistema utilizará este criterio de ubicacion para identificar a los ciudadanos que deben recibir la alerta, y de proximidad para identificar a quienes enviar con mayor urgencia las alertas.

- Los usuarios podrán reportar situaciones de emergencia indicando su localización, el tipo de emergencia (terremoto, incendio forestal, deslizamiento o creciente súbita) y el tipo de afectación (directa o indirecta).

  Los reportes serán recibidos por el sistema y puestos a disposición de los administradores o autoridades competentes para su revisión y validación. Un reporte ciudadano no se considerará automáticamente una emergencia confirmada ni generará una alerta pública, (en caso de ser un desastre natural no identificado por alguna de las 2 entidades gubernamentales) sin la validación correspondiente.

- Los administradores del sistema tendrán acceso a un panel de control donde podrán gestionar las alertas, revisar los reportes enviados por los usuarios y analizar datos sobre emergencias pasadas.

  Los administradores o autoridades competentes autorizadas podrán validar, descartar y actualizar los reportes de emergencias. El sistema permitirá conocer su estado, diferenciando entre reportes pendientes de validación, confirmados, descartados y finalizados.

  También se deberá contemplar la identificación de posibles reportes duplicados sobre una misma emergencia, con el propósito de evitar la difusión de información repetida y apoyar su adecuada gestión.

- Se implementará un módulo de estadísticas que permita evaluar la calidad y efectividad del sistema y realizar mejoras continuas.

  Este módulo contemplará métricas relacionadas con las características de calidad del software, como usabilidad, fiabilidad, disponibilidad y rendimiento, tomando como referencia el modelo de calidad ISO/IEC 25010 de la familia ISO 25000.

  Adicionalmente, permitirá analizar indicadores relacionados con el uso de la plataforma y la gestión de emergencias, como la cantidad de reportes recibidos, reportes validados, alertas emitidas y tiempos registrados durante su gestión.

  Para complementar esta evaluación se incorporará un mecanismo de PQRS (peticiones, quejas, reclamos y sugerencias), mediante el cual los usuarios podrán informar dificultades en el funcionamiento de la plataforma, formular preguntas y presentar recomendaciones.

  Aclaración: La evaluación de calidad del producto y la calidad en uso se apoyará en los modelos ISO/IEC 25010 e ISO/IEC 25019, respectivamente. Los indicadores operativos de gestión de emergencias se utilizarán como información complementaria para evaluar el funcionamiento del servicio.

## Requisitos no funcionales
- La usabilidad será prioritaria, con una interfaz amigable y fácil de navegar, orientada a usuarios de todas las edades, y flujos de trabajo intuitivos que guíen al usuario en el uso de la aplicación.

- El rendimiento del sistema deberá asegurar un tiempo de respuesta inferior a 2 segundos para la recepción de alertas, la interacción del usuario con la aplicación y las comunicaciones bidireccionales.

  Para las alertas de emergencia, este tiempo se medirá desde el momento en que una emergencia validada es registrada o publicada en la base de datos de emergencias hasta que la notificación llega al dispositivo del usuario destinatario.

  En la interacción con la aplicación, el tiempo se medirá desde que el usuario realiza una acción hasta que la aplicación muestra la respuesta correspondiente.

  En la comunicación bidireccional, el tiempo se medirá desde que un usuario o administrador envía información mediante el sistema hasta que esta queda disponible para el destinatario correspondiente.

- La disponibilidad se establecerá en un 99,9 %, entendida como la proporción de tiempo durante la cual la plataforma se encuentra operativa y accesible para prestar sus servicios.

  Este requisito busca garantizar la continuidad del servicio, especialmente durante situaciones de emergencia.

- En cuanto a la accesibilidad, la aplicación se desarrollará tomando como referencia los requisitos aplicables de la norma EN 301 549, relacionada con la accesibilidad de productos y servicios de tecnologías de información y comunicación.

  Se buscará facilitar la utilización de la plataforma por personas con discapacidad, considerando aspectos como la presentación comprensible de la información, el contraste visual, la compatibilidad con tecnologías de asistencia y la navegación accesible.

- En cuanto a escalabiladad EmergAlert deberá contar con la capacidad de soportar el crecimiento progresivo de usuarios y los incrementos extraordinarios de demanda que puedan presentarse durante situaciones de emergencia, manteniendo los requisitos establecidos de rendimiento y disponibilidad. Estos estandares estan definidos por la norma ISO/IEC 25010 donde clasifica la escalabilidad dentro de flexibilidad.

  Se distinguirá entre la concurrencia habitual, la concurrencia máxima durante emergencias y el volumen de notificaciones que deban distribuirse simultáneamente.

  La Resolución 2160 de 2020 del MinTIC, en su apartado 11.2, establece criterios de escalabilidad para los Servicios Ciudadanos Digitales, incluyendo la capacidad de soportar el crecimiento de usuarios, conexiones simultáneas y transacciones sin afectar el rendimiento del sistema. Como referencia, contempla que el número de usuarios pueda duplicarse en un período de **tres años**.

  Los umbrales específicos de capacidad serán determinados mediante la estimación de usuarios del piloto en Cali y el análisis de escenarios de carga normal y extraordinaria, tomando como referencia los lineamientos de escalabilidad del MinTIC y las necesidades de las autoridades competentes.

- En cuanto a la mantenibilidad, EmergAlert deberá desarrollarse bajo una arquitectura modular, documentada y con estándares de codificación claros que faciliten el diagnóstico, la corrección de defectos y la evolución del sistema sin introducir regresiones. Tomando como referencia la característica de mantenibilidad de la norma [ISO/IEC 25010](https://www.iso.org/standard/78176.html), el tiempo máximo de diagnóstico y corrección de incidencias atribuibles a defectos del software no deberá exceder las 24 horas desde el registro de la incidencia hasta la verificación de su corrección.

## Requisitos de calidad
- El tiempo máximo de respuesta para la recepción de una alerta deberá ser inferior a 2 segundos, medido desde el registro o publicación de una emergencia validada en la base de datos hasta la recepción de la notificación en el dispositivo del usuario.

>  Resolución de inconsistencia: El modelo verbal original establece que el tiempo máximo de respuesta al recibir una alerta no debe exceder los 5 segundos. Sin embargo, en los requisitos no funcionales se establece un tiempo inferior a 2 segundos. Se adopta el valor más exigente para mantener la consistencia del modelo.

- Las medidas de seguridad incluirán cifrado de datos y autenticación de usuarios para proteger la información sensible, tomando como referencia los requisitos de verificación de seguridad de OWASP ASVS.

  Para la protección de datos personales, incluyendo la información de geolocalización de los ciudadanos, se tomarán como referencia las disposiciones de la ISO/IEC 27701 y la legislación colombiana de protección de datos personales, particularmente la Ley 1581 de 2012.

  Se deberán establecer controles de acceso según los roles de los usuarios, restringiendo las funciones de validación, administración y publicación de alertas a los actores autorizados.

  La información de ubicación será utilizada para las finalidades propias del funcionamiento del sistema y tratada de acuerdo con las autorizaciones y condiciones legales aplicables.

- El nivel mínimo aceptable de usabilidad, medido con el SUS (System Usability Scale), deberá superar los 70 puntos, indicando una experiencia de usuario positiva.

  Esta medición se realizará mediante la aplicación del cuestionario SUS a usuarios representativos de la plataforma, y sus resultados podrán incorporarse al módulo de estadísticas para apoyar la mejora continua.

- La disponibilidad del sistema deberá ser de al menos 99,9 %, medida como la proporción de tiempo en que la plataforma permanece operativa y accesible durante un período de evaluación determinado.

>  Resolución de inconsistencia: El modelo verbal original establece una disponibilidad del 95 % en los requisitos de calidad, mientras que los requisitos no funcionales establecen un 99,9 %. Se adopta el valor más exigente, 99,9 %, para mantener la consistencia entre ambos apartados.

- La mantenibilidad del sistema se evaluará mediante el tiempo máximo de diagnóstico y corrección de incidencias atribuibles a defectos del software, el cual no deberá exceder las 24 horas.

>   Alcance de las incidencias: Se considerarán incidencias los errores o defectos propios de EmergAlert que afecten el funcionamiento esperado de sus funcionalidades, como fallos en la generación de notificaciones, procesamiento de reportes, geolocalización, autenticación o gestión de información.

Se excluyen las interrupciones ocasionadas exclusivamente por factores externos, como fallas de conectividad de los usuarios, indisponibilidad de servicios de terceros o problemas de infraestructura ajenos al software.

El tiempo de resolución se medirá desde el registro de la incidencia hasta la verificación de su corrección.

>  Nota: La mantenibilidad y la disponibilidad no tienen relacion y no se deben confundir, mantenibilidad hace alusion a defectos en el software, reporte y resolucion de estos defectos en un umbral de 24 horas, no tiene que ver con tener el servicio abajo o sin funcionamiento un software puede funcionar y prestar servicio con defectos en el mismo.

## Justificación
La justificación del proyecto radica en la posibilidad de salvar vidas y mitigar daños mediante una plataforma que envíe alertas instantáneas a través de teléfonos móviles.

Las ideas clave que sustentan el proyecto son la inmediatez, la accesibilidad y la fiabilidad de la información. Estas se reflejan principalmente en los requisitos no funcionales y de calidad establecidos, los cuales buscan garantizar que el sistema mantenga condiciones adecuadas de funcionamiento durante situaciones de emergencia.

La utilización de modelos y estándares de calidad como ISO/IEC 25010, ISO/IEC 25019, EN 301 549, ISO/IEC 27701 y OWASP ASVS permitirá orientar la evaluación de características como rendimiento, fiabilidad, usabilidad, accesibilidad y seguridad.
Asimismo, la incorporación de mecanismos de evaluación mediante estadísticas, cuestionarios de usabilidad y PQRS facilitará la identificación de dificultades y oportunidades de mejora desde la perspectiva de los usuarios y administradores.

El cumplimiento de estos requisitos contribuirá a que EmergAlert no solo sea funcional, sino también seguro, accesible y eficiente, apoyando la gestión de emergencias en la comunidad.

## Funcionalidad adicional propuesta por el equipo
Sistema de priorización de reportes realizados por los usuarios según la ubicación, el tipo y la gravedad de la emergencia.

El sistema permitirá clasificar y priorizar los reportes ciudadanos con el propósito de facilitar a las autoridades la identificación de situaciones que requieren mayor atención.

La priorización considerará inicialmente:
- Ubicación: localización geográfica del incidente, utilizada para identificar el área afectada y apoyar la asignación de los reportes a las autoridades competentes.
- Tipo de emergencia: categoría del incidente reportado desastres naturales u otras situaciones de emergencia.
- Gravedad: nivel de severidad estimado inicialmente por el usuario y precisado en segunda instancia por la autoridad competente / administrador.

La gravedad será preliminar y podrá ser revisada o ajustada por el administrador o la autoridad competente durante el proceso de validación, considerando la información adicional disponible sobre la situación.

El usuario tendrá acceso a recuros educativos y guias graficas en la plataforma  que le ayudará a decidir si el nivel de "riesgo" es grave, medio o bajo.

El sistema generará una clasificación de prioridad que será presentada en el panel administrativo, permitiendo que las autoridades consulten los reportes y orienten sus decisiones sobre la atención de las emergencias.

La priorización automática no sustituirá la validación de los reportes ni las decisiones de las autoridades responsables.

## Requisito de calidad asociado
El sistema deberá clasificar y poner a disposición de las autoridades competentes los reportes de emergencias graves en un tiempo inferior a 2 segundos, contado desde que el reporte es recibido por la plataforma hasta que su prioridad preliminar queda disponible en el panel administrativo.

Aclaración: Se diferencia el tiempo de procesamiento y presentación de los reportes, que depende directamente del sistema, del tiempo de atención por parte de las autoridades, que depende de factores externos a la plataforma.

## Justificación de la decisión
Para las autoridades es importante poder clasificar las emergencias y enfocar los recursos disponibles en las situaciones de mayor necesidad.

La incorporación de un sistema de priorización permitirá organizar los reportes ciudadanos utilizando información relacionada con la ubicación, el tipo y la gravedad preliminar de las emergencias, facilitando su revisión por parte de los responsables.
Esta funcionalidad busca apoyar la toma de decisiones y mejorar el flujo de información durante situaciones críticas, evitando que todos los reportes sean tratados únicamente según su orden de llegada.

Asimismo, el seguimiento de los tiempos de clasificación y atención permitirá obtener indicadores que contribuyan a evaluar la efectividad del proceso de gestión de emergencias y detectar oportunidades de mejora.

## Referencias
- OASIS. (2010). Common Alerting Protocol Version 1.2. OASIS Standard. [https://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2-os.html]
- Ministerio de Tecnologías de la Información y las Comunicaciones. (2020). Resolución 2160 de 2020. https://normograma.mintic.gov.co/mintic/compilacion/docs/resolucion_mintic_2160_2020.htm
- International Organization for Standardization. (2023). ISO/IEC 25010:2023. Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model. https://www.iso.org/standard/78176.html
- International Organization for Standardization. (2023). ISO/IEC 25019:2023. Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Quality-in-use model. https://www.iso.org/standard/78177.html
- International Organization for Standardization. (2016). ISO/IEC 25023:2016. Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Measurement of system and software product quality. https://www.iso.org/standard/35747.html
- International Organization for Standardization. (2025). ISO/IEC 27701:2025. Information security, cybersecurity and privacy protection — Privacy information management systems — Requirements and guidance. https://www.iso.org/standard/27701
- European Telecommunications Standards Institute. (2026). EN 301 549 V4.1.1: Accessibility requirements for ICT products and services. https://www.etsi.org/technical-groups/hf/
- OWASP Foundation. (2025). Application Security Verification Standard (ASVS), Version 5.0.0. https://asvs.owasp.org/
- Congreso de la República de Colombia. (2012). Ley Estatutaria 1581 de 2012, por la cual se dictan disposiciones generales para la protección de datos personales. https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=49981