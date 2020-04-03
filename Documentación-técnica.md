## Indice

1. [Descripción general](documentación-técnica#descripción-general)
2. [Licencia](documentación-técnica#licencia)
3. [Arquitectura de la solución](documentación-técnica#arquitectura-de-la-solución)
4. [App móvil](documentación-técnica#app-móvil)
5. [Aplicación web](documentación-técnica#aplicación-web)
6. [Infraestructura para el despliegue](documentación-técnica#infraestructura-para-el-despliegue)

## Descripción general

El software desarrollado por Ingenia (en adelante, eCaller Epidemias) se concibe desde su nacimiento como un proyecto de software libre, con el objetivo de poner en manos de la comunidad una herramienta que posibilite a los organismos de salud de cada país desplegar una solución que, por un lado, ayude a descongestionar los centros de atención de emergencias de llamadas y, por otro, facilite el seguimiento de los pacientes con COVID-19 de forma ágil y rápida.

## Licencia

eCaller Epidemias se ha desarrolado bajo la licencia GNU GPL v3.0 (https://www.gnu.org/licenses/gpl-3.0.html) para que todos aquellos organismos que deseen, puedan adaptarlo a sus necesidades.

## Arquitectura de la solución

La arquitectura de alto nivel de la solución software, así como las tecnologías seleccionadas para su implementación, se pueden visualizar en la siguiente imagen:

![arquitectura](https://github.com/eCaller/eCallerEpidemiaWeb/blob/master/docs/img/arquitectura.png)

## App móvil

La app móvil estará disponible en Google Play.
Ha sido diseñada para Android y en su diseño e implementación se han utilizado las siguientes tecnologías:
* **`Front-End`**: Webview y Vue.js.
* **`Back-End`**: API Rest para la comunicación con el servidor.

## Aplicación web

Ha sido desarrollada con las siguientes tecnologías:
* **`Front-End`**: Vue.js, Apache eCharts y Google Maps.
* **`Back-End`**: servidores de aplicaciones Nginx y Node.js, y PostgreSql como motor de base de datos para el almacenamiento de la información.

## Infraestructura para el despliegue

Por otro lado, una de las piezas fundamentales en el sistema es su facilidad de despliegue y escalabilidad. Ingenia recomienda su instalación en la nube de Amazon, lo que permite el uso de tecnologías como AWS Elastic Beanstalk (https://aws.amazon.com/es/elasticbeanstalk/) y Docker (https://www.docker.com/).