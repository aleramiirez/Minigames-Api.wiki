# Minijuegos API

#### Alejandro Ramírez Luque, DAM

***

> Este proyecto se basa en una arquitectura de microservicios diseñada para soportar las funcionalidades esenciales de un juego, proporcionando una solución robusta y escalable. La infraestructura se compone de cinco microservicios principales: un servicio de login, un servicio de operaciones de usuario, un servicio de auditoría, una API Gateway y un Discovery Server. Cada uno de estos microservicios desempeña un papel crucial en la arquitectura general del sistema.


<div align="center">
  <img src="https://github.com/aleramiirez/Minigames-Api/assets/121113496/a7961dd0-f755-46f2-95c8-ff1a703fb733" alt="Proyecto" width="400"/>
</div>

- El servicio de login permite a los usuarios iniciar sesión y registrarse en el juego. Este servicio se comunica con el servicio de auditoría mediante RabbitMQ, lo que garantiza que la información de inicio de sesión y registro se almacene de forma fiable. RabbitMQ actúa como un intermediario de mensajes, creando una cola donde se guardan los datos enviados por el servicio de login. Si el servicio de auditoría se cae, los mensajes se almacenan en la cola hasta que el servicio se recupere, asegurando así que la información no se pierda.

- El servicio de operaciones de usuario proporciona funcionalidades como la búsqueda de jugadores por nombre de usuario. Este servicio expone endpoints que permiten realizar estas operaciones y facilita la comunicación con otros microservicios según sea necesario. Por otro lado, el servicio de auditoría registra en una base de datos aparte toda la información sobre los usuarios que se han logueado y registrado en el juego. Este servicio es esencial para mantener un historial detallado de las actividades de los usuarios, mejorando la transparencia y la seguridad del sistema.

- La API Gateway actúa como un punto de entrada unificado para todas las solicitudes, enroutándolas a los microservicios correspondientes a través del puerto 8080. Esta API Gateway facilita el balanceo de carga y mejora la gestión del tráfico entre los servicios, asegurando que las solicitudes se manejen de manera eficiente. El Discovery Server complementa esta funcionalidad proporcionando balanceo de carga y registro de servicios, lo que mejora la escalabilidad y la fiabilidad de la arquitectura de microservicios.

- Toda la infraestructura está dockerizada, lo que permite un despliegue y gestión simplificados de los microservicios. Utilizamos GitHub Actions para automatizar los workflows de integración y despliegue continuo (CI/CD). Estos workflows incluyen tareas de limpieza, instalación y subida de imágenes de Docker a Docker Hub, lo que garantiza la calidad y consistencia del código. El proyecto está desplegado en una máquina virtual en Azure, utilizando un servidor SQL para gestionar las dos bases de datos: una para los usuarios y otra para la auditoría.

- El manejo de excepciones se realiza a través de excepciones personalizadas y un controlador global de excepciones que captura y maneja todos los errores, proporcionando respuestas HTTP adecuadas. Esto asegura que el sistema pueda manejar errores de manera eficiente y mantener una experiencia de usuario fluida.

> En resumen, este proyecto representa una solución integral para la gestión de usuarios y auditoría en un entorno de juego, utilizando las mejores prácticas de arquitectura de microservicios y despliegue en la nube. La combinación de Docker, GitHub Actions, RabbitMQ y Azure crea una plataforma escalable, fiable y fácil de mantener.
