El desarrollo de este proyecto se ha llevado a cabo utilizando las siguientes tecnologías:

#### API:

`Spring Boot`: Un marco de trabajo para el desarrollo rápido y sencillo de aplicaciones Java basadas en microservicios. Spring Boot ofrece una amplia gama de funcionalidades que simplifican el proceso de desarrollo, incluyendo la configuración automática, la inyección de dependencias y el arranque rápido.

#### Lenguaje de programación:

- Java: Un lenguaje de programación de propósito general ampliamente utilizado en el desarrollo de aplicaciones empresariales. Java es conocido por su robustez, escalabilidad y portabilidad, lo que lo convierte en una opción ideal para el desarrollo de microservicios.

#### Mensajería y almacenamiento de datos:

- `RabbitMQ`: Un broker de mensajes distribuido que permite la comunicación asincrónica entre microservicios. RabbitMQ ofrece alta disponibilidad, escalabilidad y persistencia de mensajes, lo que lo convierte en una solución ideal para el intercambio de datos entre microservicios.

#### Contenerización y despliegue:

- `Docker`: Una plataforma para la contenerización de aplicaciones, que permite empaquetar una aplicación y sus dependencias en un entorno aislado y portátil. Docker simplifica el proceso de despliegue y ejecución de aplicaciones en diferentes entornos.
- `Docker Hub`: Un registro público de imágenes Docker donde se pueden almacenar y compartir imágenes de aplicaciones. Docker Hub facilita la colaboración y distribución de aplicaciones entre equipos.
- `Docker Compose`: Una herramienta para definir y ejecutar aplicaciones multicontenedor. Docker Compose permite orquestar el despliegue y la gestión de aplicaciones distribuidas compuestas por múltiples contenedores.
- `Azure`: Una plataforma de computación en la nube que ofrece una amplia gama de servicios, incluyendo infraestructura como servicio (IaaS), plataforma como servicio (PaaS) y software como servicio (SaaS). Azure se utiliza para el despliegue y la ejecución de las aplicaciones contenedorizadas del proyecto.

#### Automatización de la integración continua:

- `Git Actions`: Una plataforma de integración continua (CI) y entrega continua (CD) nativa de GitHub. Git Actions permite automatizar el proceso de construcción, pruebas y despliegue de aplicaciones.

#### Descubrimiento de servicios y balanceo de carga:

- `Eureka Server`: Un servidor de descubrimiento de servicios que permite a los microservicios registrarse y encontrarse entre sí. Eureka Server también proporciona funcionalidades de balanceo de carga para distribuir el tráfico entre las instancias de los microservicios.