## Descripción del Microservicio de Login

### Visión General
El microservicio `Login-Service` se encarga de la autenticación y el registro de usuarios en la aplicación. Este servicio maneja las solicitudes de inicio de sesión y registro, validando credenciales y gestionando datos de usuario. Además, se integra con un sistema de auditoría para registrar eventos significativos como inicios de sesión y registros.

### Componentes Clave

#### Modelo de Usuario
El modelo de usuario define la estructura de los datos de usuario en la base de datos. Incluye campos como el nombre de usuario, la contraseña y el nivel de usuario. Las restricciones de validación aseguran que los nombres de usuario y las contraseñas no estén vacíos, manteniendo la integridad de los datos.

#### Modelo de Solicitud de Usuario
Este modelo encapsula los datos necesarios para las operaciones de inicio de sesión y registro. Facilita la transferencia de datos desde el cliente al servidor de una manera estructurada y segura.

#### Repositorio de Usuarios
El repositorio de usuarios proporciona una interfaz para realizar operaciones CRUD (crear, leer, actualizar, eliminar) sobre los datos de usuario en la base de datos. Además, incluye métodos personalizados para buscar usuarios por nombre de usuario y verificar la existencia de nombres de usuario, garantizando la unicidad de los mismos.

#### Servicios de Usuario
La capa de servicios implementa la lógica de negocio para las operaciones de autenticación y registro. Esto incluye la validación de entradas, el cifrado de contraseñas utilizando BCrypt, y la interacción con el repositorio de usuarios. Al autenticar, si las credenciales son correctas, se registra un evento de auditoría y se actualiza el último inicio de sesión del usuario.

#### Controlador de Usuario
El controlador expone endpoints REST para manejar las solicitudes de inicio de sesión y registro. Este componente recibe las solicitudes HTTP, delega el procesamiento a la capa de servicios y devuelve respuestas HTTP apropiadas, incluyendo códigos de estado y datos de usuario en formato JSON.

### Manejo de Excepciones
El manejo global de excepciones proporciona respuestas coherentes y significativas para diferentes tipos de errores, como usuario no encontrado, nombre de usuario ya existente, credenciales inválidas y campos vacíos. Esto asegura que los clientes reciban información clara sobre cualquier problema que ocurra durante la interacción con el servicio.

### Integración de Auditoría
El servicio se integra con RabbitMQ para enviar mensajes de auditoría. Cada vez que un usuario se registra o inicia sesión, se crea un registro de auditoría que incluye información como el usuario que realizó la acción, la fecha y hora, y el tipo de solicitud. Estos registros se envían a una cola de mensajes para su procesamiento y almacenamiento posterior.

### Configuración de RabbitMQ
La configuración de RabbitMQ establece las colas, intercambios y vinculaciones necesarios para la comunicación de mensajes JSON. También se define un convertidor de mensajes para serializar los datos en formato JSON antes de enviarlos.

### Publicador de RabbitMQ
El servicio de publicación de RabbitMQ envía los mensajes de auditoría en formato JSON a través del intercambio y la clave de enrutamiento configurados. Este componente asegura que los eventos de auditoría se transmitan de manera fiable al sistema de auditoría.

### Configuración de la Aplicación
La configuración del microservicio incluye detalles para la conexión a la base de datos MySQL y RabbitMQ, así como la configuración para usar Eureka para el descubrimiento de servicios. Esto facilita la integración del microservicio en un entorno de microservicios más amplio y asegura una comunicación eficiente y segura con otros servicios y componentes de la infraestructura.

En resumen, el `Login-Service` es un componente crucial para la autenticación y gestión de usuarios en la aplicación, proporcionando funcionalidades robustas y seguras, al mismo tiempo que asegura un seguimiento detallado de las actividades a través de la auditoría.

## Descripción del Microservicio de Funciones de Usuario

### Visión General
El microservicio `User-Functions` proporciona funcionalidades relacionadas con la gestión de usuarios, incluyendo la obtención de información de usuarios y la actualización de niveles de usuario. Este servicio interactúa con una base de datos para recuperar y actualizar los datos de usuario.

### Componentes Clave

#### Modelo de Datos de Usuario
El modelo de datos define la estructura de los usuarios en la base de datos, incluyendo campos como el nombre de usuario, la contraseña y el nivel del usuario. Esto proporciona una representación coherente y estructurada de los usuarios en el sistema.

#### Repositorio de Usuarios
El repositorio de usuarios proporciona métodos para realizar operaciones CRUD en los datos de usuario, como buscar usuarios por nombre de usuario. Esta capa facilita la interacción con la base de datos y garantiza la integridad de los datos de usuario.

#### Servicios de Usuario
La capa de servicios implementa la lógica de negocio para las funcionalidades de obtención de usuarios y actualización de niveles de usuario. Estos servicios interactúan con el repositorio de usuarios para realizar operaciones en los datos de usuario.

#### Controlador de Usuario
El controlador expone endpoints REST para manejar las solicitudes relacionadas con los usuarios, como obtener información de usuario y actualizar niveles de usuario. Este componente recibe las solicitudes HTTP, las delega a los servicios correspondientes y devuelve respuestas HTTP apropiadas.

### Manejo de Excepciones
El manejo global de excepciones garantiza que se proporcionen respuestas HTTP apropiadas para diferentes tipos de errores, como usuarios no encontrados o campos vacíos. Esto asegura una experiencia de usuario consistente y mejora la robustez del servicio.

### Configuración de la Aplicación
La configuración del microservicio incluye detalles para la conexión a la base de datos MySQL y la configuración para usar Eureka para el descubrimiento de servicios. Esto facilita la integración del microservicio en un entorno de microservicios más amplio y asegura una comunicación eficiente y segura con otros servicios y componentes de la infraestructura.

En resumen, el microservicio `User-Functions` proporciona funcionalidades esenciales para la gestión de usuarios en la aplicación, garantizando una interacción segura y eficiente con los datos de usuario.

## Descripción del Microservicio de Auditoría

### Visión General
El microservicio `Audit-Service` se encarga de la gestión de registros de auditoría en la aplicación. Registra información sobre las acciones realizadas en el sistema, como las solicitudes de API, y almacena estos registros en una base de datos para su posterior consulta y análisis.

### Componentes Clave

#### Modelo de Datos de Auditoría
El modelo de datos define la estructura de los registros de auditoría, incluyendo campos como el autor de la acción, la fecha de creación, el tipo de solicitud y un identificador único. Esto proporciona una representación estructurada y coherente de los registros de auditoría en el sistema.

#### Repositorio de Auditoría
El repositorio de auditoría proporciona métodos para realizar operaciones CRUD en los datos de auditoría, como guardar registros de auditoría en la base de datos. Esta capa facilita la interacción con la base de datos y garantiza la integridad de los registros de auditoría.

#### Servicio de Auditoría
La capa de servicio implementa la lógica de negocio para la gestión de registros de auditoría, como guardar registros de auditoría en la base de datos. Este servicio interactúa con el repositorio de auditoría para realizar operaciones en los datos de auditoría.

#### Controlador de Auditoría
El controlador expone endpoints REST para manejar las solicitudes relacionadas con los registros de auditoría, como crear nuevos registros de auditoría. Este componente recibe las solicitudes HTTP, las delega al servicio correspondiente y devuelve respuestas HTTP apropiadas.

#### Consumidor de Mensajes JSON
El consumidor de mensajes JSON escucha mensajes entrantes desde una cola de RabbitMQ y procesa estos mensajes para guardar registros de auditoría en la base de datos. Esto permite la integración con otros servicios que envían información de auditoría a través de mensajes JSON.

### Configuración de la Aplicación
La configuración del microservicio incluye detalles para la conexión a la base de datos MySQL y la configuración para usar RabbitMQ para la comunicación asíncrona con otros servicios. Esto facilita la integración del microservicio en un entorno de microservicios más amplio y asegura una comunicación eficiente y segura con otros componentes de la infraestructura.

En resumen, el microservicio `Audit-Service` proporciona una infraestructura robusta para la gestión de registros de auditoría en la aplicación, garantizando la trazabilidad y el monitoreo adecuados de las acciones realizadas en el sistema.

## Descripción del API Gateway

### Visión General
El API Gateway es un componente crucial en la arquitectura de microservicios que actúa como punto de entrada único para todas las solicitudes de clientes hacia los diversos microservicios de la aplicación. Proporciona funciones de enrutamiento, balanceo de carga, seguridad y monitoreo, entre otros, para mejorar la escalabilidad, la seguridad y la eficiencia de la aplicación.

### Componentes Clave

#### Aplicación Spring Boot
La aplicación Spring Boot proporciona la estructura principal del API Gateway y permite su ejecución como una aplicación independiente. La anotación `@SpringBootApplication` indica que esta clase es la clase de inicio de Spring Boot, mientras que `@EnableDiscoveryClient` habilita la integración con el servicio de descubrimiento de Eureka para la resolución dinámica de las ubicaciones de los microservicios.

#### Configuración de Rutas
La configuración define las rutas de redireccionamiento para dirigir las solicitudes entrantes a los microservicios correspondientes. Cada ruta especifica un ID único, la URL del microservicio de destino y los predicados para determinar si una solicitud debe ser dirigida a ese microservicio. Esto permite una configuración flexible y escalable de las rutas del API Gateway.

#### Integración con Eureka
La configuración del cliente Eureka establece la conexión con el servidor de descubrimiento de Eureka, que proporciona un registro centralizado de todos los microservicios en el ecosistema. Esto permite que el API Gateway descubra dinámicamente la ubicación de los microservicios registrados y enrute las solicitudes entrantes en consecuencia, lo que simplifica la administración y el escalado de la infraestructura.

### Configuración de la Aplicación
La configuración incluye detalles como el nombre de la aplicación, el puerto del servidor, la zona de tiempo de la base de datos y la URL del servidor de descubrimiento de Eureka. Esto asegura una configuración coherente y compatible con el entorno de despliegue, lo que facilita la administración y la interoperabilidad del API Gateway en el entorno de microservicios.

En resumen, el API Gateway proporciona una capa de entrada centralizada y segura para todas las solicitudes de clientes, simplificando la comunicación entre los clientes y los microservicios y mejorando la escalabilidad y la eficiencia del sistema en su conjunto.

## Descripción del Servidor de Descubrimiento (Discovery Server)

### Visión General
El Servidor de Descubrimiento es un componente esencial en la arquitectura de microservicios que proporciona un registro centralizado de todos los microservicios en el ecosistema. En este caso, se utiliza Eureka Server, una implementación de Spring Cloud Netflix, para realizar esta función. 

### Componentes Clave

#### Aplicación Spring Boot
La aplicación Spring Boot se encarga de ejecutar el Servidor de Descubrimiento como una aplicación independiente. La anotación `@SpringBootApplication` indica que esta clase es la clase de inicio de Spring Boot, mientras que `@EnableEurekaServer` habilita la funcionalidad del servidor de descubrimiento de Eureka.

#### Configuración de Eureka
La configuración de Eureka establece el comportamiento del cliente Eureka dentro del servidor. En este caso, se deshabilita el registro y la recuperación con las propiedades `register-with-eureka` y `fetch-registry` establecidas en `false`, ya que este servidor actúa exclusivamente como un servidor de descubrimiento y no necesita registrarse ni recuperar información de otros servidores de Eureka.

#### Configuración del Puerto del Servidor
La configuración del puerto del servidor se establece en `8761` para indicar el puerto en el que el servidor de descubrimiento estará escuchando las solicitudes de registro y recuperación de los microservicios.

### Configuración de la Aplicación
La configuración incluye el nombre de la aplicación como `discovery-server`, lo que proporciona una identificación única en el entorno de despliegue. Además, se especifican las propiedades de configuración de Eureka y el puerto del servidor para garantizar un funcionamiento adecuado y coherente del Servidor de Descubrimiento.

En resumen, el Servidor de Descubrimiento actúa como un repositorio centralizado de todos los microservicios en el entorno, lo que facilita la administración, la escalabilidad y la interoperabilidad de la arquitectura de microservicios.
