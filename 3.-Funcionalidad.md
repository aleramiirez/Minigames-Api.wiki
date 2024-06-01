### Funcionalidad de la API

La arquitectura de la API se basa en Spring Cloud Gateway y Eureka para enrutamiento y registro de servicios. A continuación, se describen las principales funcionalidades:

1. **Enrutamiento dinámico:** Utilizando Spring Cloud Gateway, la API permite definir múltiples rutas que redirigen las solicitudes a diferentes servicios basados en ciertos criterios, como la URL de la solicitud.

2. **Registro de servicios:** Mediante Eureka, los servicios pueden registrarse y descubrirse automáticamente, lo que facilita la comunicación entre los diferentes componentes de la aplicación.

3. **Autenticación y autorización:** La API proporciona endpoints para la autenticación y autorización de usuarios. Esto incluye funciones para iniciar sesión y registrar usuarios, con manejo adecuado de excepciones como campos vacíos, credenciales inválidas y usuarios ya existentes.

4. **Persistencia de datos:** Los servicios de la API interactúan con bases de datos MySQL para almacenar y recuperar información relacionada con los usuarios, como nombres de usuario, contraseñas y niveles de usuario.

5. **Mensajería asíncrona:** Se utiliza RabbitMQ para la comunicación asíncrona entre los servicios de la API. Esto permite la gestión eficiente de eventos, como auditorías de inicio de sesión y registro de usuarios, sin bloquear la ejecución del código principal.

6. **Manejo de excepciones global:** La API implementa un manejador global de excepciones que proporciona respuestas HTTP apropiadas para diferentes tipos de errores, como usuarios no encontrados, credenciales inválidas y campos vacíos.

En resumen, la API ofrece un conjunto completo de funcionalidades para la gestión de usuarios, incluyendo autenticación, registro, persistencia de datos, comunicación asíncrona y manejo de excepciones, todo ello dentro de una arquitectura escalable y flexible basada en microservicios.
