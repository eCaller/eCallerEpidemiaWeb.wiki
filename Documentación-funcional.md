## Indice

1. [Descripción general](documentación-funcional#descripción-general)
2. [Recepción de casos](documentación-funcional#recepción-de-casos)
3. [Seguimiento de casos](documentación-funcional#seguimiento-de-casos)
4. [Diseño del triage](documentación-funcional#diseno-triage)
5. [Monitorización de la epidemia](documentación-funcional#monitorización-epidemia)

## Descripción general

La aplicación web es una herramienta utilizada por miembros de la organización sanitaria para centralizar la recolección de los casos sospechosos notificados por los ciudadanos, realizar un seguimiento de los casos individuales, y monitorizar la magnitud y el grado de evolución de los brotes epidémicos.

## Recepción de casos

Todos los datos enviados desde la app móvil se almacenan y visualizan en la aplicación web, permitiendo iniciar tanto las actuaciones necesarias para el seguimiento individual del estado de salud de los usuarios, como el conocimiento gradual de la evolución de los distintos brotes epidemiológicos.

## Seguimiento de casos

Desde la aplicación web se facilitará información al usuario para que se someta a la realización de un test clínico de detección de la enfermedad, enviándole una cita para que la prueba sea realizada en su domicilio o en un centro de salud.

Los resultados de las pruebas y el seguimiento del proceso de contagio serán registrados de forma manual en la herramienta tras realizarse un seguimiento del estado de salud del usuario.

La gestión de un caso pasará por diversos estados, atendiendo al grado de evolución de los cuidados brindados al usuario:
- Pendiente de contactar con el usuario (a la espera de la cita).
- Pendiente de realización del test clínico (una vez establecida la cita).
- Pendiente de evolución (una vez realizado el test clínico y resultar positivo).

## Diseño del triage

Desde la aplicación web se permite el diseño de los protocolos de triage que se utilizan en la app móvil.
El sistema permite la creación de nuevas versiones de los protocolos de triage y su actualización en la app móvil de los usuarios. Esto permite desarrollar protocolos de detección cada vez más eficaces con el propósito de incrementar el nivel de certeza en la detección de casos positivos.

## Monitorización de la epidemia

El sistema dota a la organización sanitaria de los elementos necesarios para conocer el nivel de evolución de los brotes epidemiológicos por áreas geográficas, facilitando la identificación de zonas de riesgo (áreas donde se ha detectado una mayor concentración de personas que han contraído la enfermedad).

Para la representación geográfica de la información se utiliza Google Maps. La cuantificación y cualificación de los casos por áreas se refleja en el mapa mediante un conjunto de indicadores:
- Número de usuarios sospechosos, confirmados, recuperados, activos y decesos confirmados.
- Porcentuales de crecimiento y decrecimiento escalados por áreas geográficas.
- Zonas de mayor riesgo.

Estos indicadores pueden ser representados sobre las áreas seleccionadas en el mapa, o bien, visualizados en gráficas a través de diferentes tipologías.

La geo-localización de casos y usuarios específicos (atendiendo a la información suministrada desde la app móvil), así como la visualización de sus correspondientes estados constituye otra de las principales funcionalidades suministradas por la aplicación web.

El sistema permite mostrar información de los diferentes tipos de indicadores sobre diversos formatos: mapa, gráficas de diversa variedad, etc. Las múltiples combinaciones que se pueden establecer para obtener información sobre áreas geográficas concretas, dota al sistema de una capacidad importante para seguir la evolución de la epidemia.

La visualización de las zonas de riesgo constituye uno de los activos más relevantes de esta funcionalidad, puesto que permite mantener a los usuarios de la organización informados sobre cuáles son las áreas donde se ha registrado un mayor número de contagios.








El principal activo de la herramienta consiste en ofrecer un mecanismo de auto-evaluación para conocer si el usuario es un potencial portador de la enfermedad. Este mecanismo está constituido por un cuestionario de preguntas y respuestas pre-establecidas, donde las cuestiones están enfocadas a los siguientes aspectos:

1. Sintomatología del usuario.
2. Presenta factores de riesgo.
3. Ha convivido con otras personas ya contagiadas.
4. Ha visitado zonas de alto riesgo.

El objetivo de este cuestionario consiste en detectar y comunicar a la organización potenciales casos positivos. la relación de respuestas proporcionada, la app móvil determinará si el usuario puede ser considerado como un potencial caso positivo o negativo. Si hubiera indicios de ser un caso positivo, el usuario podrá remitir la información a la organización.

## Información sobre el COVID-19

La app móvi incorpora documentación para asesorar a los usuarios en materia de prevención y protocolos de actuación en referencia a diversos escenarios relacionados con la enfermedad:

- Datos de referencia del COVID-19.
- Prevención del contagio.
- Actitudes durante la realización de viajes.
- Conductas sociales.
- Factores de riesgo.
- Embarazo.
- Acondicionamiento del lugar de trabajo.
- Uso de mascarillas.
- Mitos sobre el COVID-19.

Este material forma parte de las recomendaciones publicadas por la OPS (Organización Panamericana de Salud), como institución vinculada a la OMS (Organización Mundial de la Salud).