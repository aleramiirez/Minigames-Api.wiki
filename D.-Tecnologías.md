> Para este proyecto he usado las siguientes tecnologías:

- Proyecto `Springboot` para realizar la API.
- `Java` como lenguaje de programación para al API.
- `RabbitMQ` para comunicar servicios y guardar los datos en una cola.
- `Docker` para desplegar las imagenes en `Docker Hub`, crear contenedores y desplegarlo en `Azure` con el `Docker Compose`.
- `Git Actions` para crear un `WorkFlow` y automatizar la limpieza e instalación del proyecto además de la construcción y subida de las imagenes a `Docker Hub`.
`Eureka Server` para crear un servidor de descubrimiento para los demás microservicios y balancear la carga.