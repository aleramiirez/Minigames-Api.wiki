## DockerFile

- Dentro de la raíz de la carpeta de cada microservicio añade un documento llamado Dockerfile.
- Agrega `FROM tuJDK`. Este comando especifica la imagen base que se utilizará para construir la imagen de Docker. Esto significa que nuestra aplicación se ejecutará en un entorno Java dentro de un contenedor Docker basado en `tuJDK`.
- La siguiente línea es `COPY target/nombreArchivo-SNAPSHOT.jar tuApodoArchivo.jar`. Este comando copia el archivo JAR de la aplicación de destino (nombreArchivo-0.0.1-SNAPSHOT.jar) desde el directorio target del sistema de archivos del host al directorio raíz del contenedor Docker, y le da el nombre tuApodoArchivo.jar.
- Por último, tenemos `ENTRYPOINT ["java", "-jar", "nombreArchivo.jar"]`. Esto significa que nuestra aplicación Spring Boot se ejecutará cuando se inicie el contenedor Docker.

## Docker Compose

[Ver archivo docker-compose.yml](https://github.com/aleramiirez/Minigames-Api/blob/main/docker-compose.yml)

- `version`: '4'. Este indica la versión de Docker Compose que se utilizará para interpretar el archivo. En este caso, se está utilizando la versión 4 de Docker Compose.
- `services`: Aquí comienza la sección donde se definen los servicios que se ejecutarán como contenedores Docker.
- `discovery-server`: Contenedor del servicio de Eureka para balancear la carga de los servicios.
- `api-gateway`: Contenedor del servicio de la API Gateway para redirigir a los otros servicios.
- `rabbitmq`: Contenedor de RabbitMQ para la mensajería entre servicios.
- `minigames-db`: Contenedor de la base de datos MySQL principal utilizada en el sistema.
- `minigames-audit-db`: Contenedor de la base de datos MySQL para la auditoría de usuarios.
- `login-service`: Contenedor del servicio de inicio de sesión y registro de la aplicación.
- `user-functions`: Contenedor del servicio de funciones de usuario.
- `audit-service`: Contenedor del servicio de auditoría de usuarios.
- `networks`: Red específica definida para los contenedores.
- `volumes`: Volúmenes para guardar los datos de cada base de datos sin que se pierdan al parar Docker.
