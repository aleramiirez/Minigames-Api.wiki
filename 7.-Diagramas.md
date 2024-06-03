<div align="center">
 <h2>Tecnología</h2>
</div>

> Los diagramas estan realizados con una herramienta llamada `PlantUML`. En esta herramientas eliges un tipo de diagrama introduces el codigo en lenguaje PlantUML y te autogenera el diagrama

<div align="center">
 <h2>Diagrama de Casos de Uso</h2>
</div>

El siguiente diagrama de casos de uso describe la interacción entre un usuario y el sistema de una pantalla de minijuegos. Este diagrama proporciona una visión general de las funcionalidades principales disponibles para el usuario y cómo estas funcionalidades están relacionadas entre sí.

### Descripción de los Elementos del Diagrama

#### 1. Actor:
- **User (Usuario)**: Representa al jugador que interactúa con la API a través del juego.

#### 2. Casos de Uso:
- **Interactuar en el Juego**: El usuario interactúa con el juego, lo que incluye acciones como iniciar sesión, registrarse, buscar un usuario y subir de nivel.
- **Petición a la API Gateway**: Todas las solicitudes del juego son dirigidas inicialmente a la API Gateway.
- **Autenticación**: La API Gateway dirige las solicitudes de autenticación (login y registro) al controlador de autenticación.
- **Búsqueda de Usuario**: La API Gateway dirige las solicitudes de búsqueda de usuario al controlador de usuarios.
- **Subir de Nivel**: La API Gateway dirige las solicitudes de subir de nivel al controlador de usuarios.
- **Registrar Datos de Login y Registro**: El servicio de usuarios se comunica con el servicio de auditoría para registrar los datos de login y registro.

#### 3. Relaciones:
- **User → Game**: El usuario interactúa con el juego.
- **Game → API Gateway**: El juego envía todas las peticiones a la API Gateway.
- **API Gateway → AuthController**: La API Gateway redirige las solicitudes de autenticación al controlador de autenticación.
- **AuthController → UserServiceImpl**: El controlador de autenticación maneja las solicitudes de login y registro, delegando la lógica de negocio al servicio de usuarios.
- **API Gateway → UserController**: La API Gateway redirige las solicitudes de búsqueda de usuario y subir de nivel al controlador de usuarios.
- **UserController → UserServiceImpl**: El controlador de usuarios maneja las solicitudes de búsqueda de usuario y subir de nivel, delegando la lógica de negocio al servicio de usuarios.
- **UserServiceImpl → AuditingServiceImpl**: El servicio de usuarios se comunica con el servicio de auditoría para registrar los datos de login y registro.

### Funcionalidad General
Este diagrama ilustra cómo un usuario interactúa con el sistema a través del juego. El flujo comienza con el usuario enviando solicitudes al juego, que a su vez envía todas las peticiones a la API Gateway. La API Gateway redirige las solicitudes a los controladores apropiados para autenticación, búsqueda de usuarios y subir de nivel. El servicio de usuarios maneja la lógica de negocio y se comunica con el servicio de auditoría para registrar los datos de login y registro, asegurando así un seguimiento adecuado de las actividades del usuario.


<div align="center">
  <img src="https://github.com/aleramiirez/Minigames-Api/assets/121113496/93a4a677-c735-496a-bfef-e0a23152a961" alt="Proyecto" height="300" width="1000"/>
</div>

### Codigo:
``` PlantUML
@startuml

left to right direction
skinparam packageStyle rectangle

actor User as User
actor Game as Game

package "Usuarios" {
  [UserController]
  [UserServiceImpl]
  [UserServiceI]
  [UserRepositoryI]
  [UserDto]
  [UserModel]
}

package "Autenticación" {
  [AuthController]
}

package "Auditoría" {
  [AuditingServiceI]
  [AuditingServiceImpl]
  [AuditorRepositoryI]
}

package "API Gateway" {
  [ApiGatewayApplication]
}

package "Servidor de Descubrimiento" {
  [DiscoveryServerApplication]
}

User --> Game: Interacción en el juego
Game --> [ApiGatewayApplication]: Petición
[ApiGatewayApplication] --> [AuthController]: Autenticación
[AuthController] --> [UserServiceImpl]: Login / Registro
[ApiGatewayApplication] --> [UserController]: Búsqueda de usuario
[UserController] --> [UserServiceImpl]: Buscar usuario
[ApiGatewayApplication] --> [UserController]: Subir de nivel
[UserController] --> [UserServiceImpl]: Subir de nivel

[UserServiceImpl] --> [AuditingServiceImpl]: Datos de login / registro

[DiscoveryServerApplication]

@enduml
```

<div align="center">
 <h2>Diagrama de Clases</h2>
</div>

### Descripción de los Elementos del Diagrama

#### 1. Paquete `com.minijuegos.login_service.persistence`

Este paquete contiene las clases relacionadas con la persistencia de datos en el servicio de inicio de sesión.

- **Clase `AuditingData`**: Representa los datos de auditoría relacionados con las solicitudes de inicio de sesión. Contiene campos como `id`, `createdBy`, `createdDate` y `typeRequest`, junto con métodos para acceder y modificar estos campos.

- **Clase `User`**: Representa los datos de un usuario registrado en el sistema de inicio de sesión. Contiene campos como `user_id`, `username`, `password` y `level`, así como métodos para acceder y modificar estos campos.

- **Clase `UserRequest`**: Esta clase representa los datos de solicitud de usuario utilizados para el inicio de sesión. Contiene campos como `username` y `password`, junto con métodos para acceder y modificar estos campos.

#### 2. Paquete `com.minijuegos.userfunctions.persistence`

Este paquete contiene las clases relacionadas con la persistencia de datos en el servicio de funciones de usuario.

- **Clase `User`**: Representa los datos de un usuario en el servicio de funciones de usuario. Contiene campos como `user_id`, `username`, `password` y `level`, junto con métodos para acceder y modificar estos campos.

- **Clase `AuditingData`**: Similar a la clase del mismo nombre en el servicio de inicio de sesión, representa los datos de auditoría relacionados con las acciones de los usuarios en el servicio de funciones de usuario.

- **Clase `UserDto`**: Esta clase representa un objeto de transferencia de datos (DTO) para los usuarios. Contiene campos como `username` y `level`, junto con métodos para acceder y modificar estos campos.

#### 3. Paquete `com.minijuegos.audit_service.persistence`

Este paquete contiene una única clase relacionada con la persistencia de datos en el servicio de auditoría.

- **Clase `AuditingData`**: Al igual que en los otros paquetes, representa los datos de auditoría relacionados con las acciones de los usuarios. Esta clase se comparte entre los servicios de inicio de sesión y funciones de usuario para registrar eventos importantes como el inicio de sesión y el registro.


<div align="center">
  <img src="https://github.com/aleramiirez/Minigames-Api/assets/121113496/089ff9d9-9006-4164-9305-051160c59ecc" alt="Proyecto" height="400" width="1300"/>
</div>

### Codigo:
``` PlantUML
@startuml

package "com.minijuegos.login_service.persistence" {
    package model {
        class AuditingData {
            - long id
            - String createdBy
            - LocalDateTime createdDate
            - String typeRequest
            + getId()
            + setId(long)
            + getCreatedBy()
            + setCreatedBy(String)
            + getCreatedDate()
            + setCreatedDate(LocalDateTime)
            + getTypeRequest()
            + setTypeRequest(String)
            + toString()
        }
        
        class User {
            - long user_id
            - String username
            - String password
            - int level
            + getUser_id()
            + setUser_id(long)
            + getUsername()
            + setUsername(String)
            + getPassword()
            + setPassword(String)
            + getLevel()
            + setLevel(int)
        }

        class UserRequest {
            - String username
            - String password
            + getUsername()
            + setUsername(String)
            + getPassword()
            + setPassword(String)
        }
    }

    package dto {
        class UserDto {
            - String username
            - int level
            + getUsername()
            + setUsername(String)
            + getLevel()
            + setLevel(int)
        }
    }
}

package "com.minijuegos.userfunctions.persistence" {
    package model {
        class User {
            - long user_id
            - String username
            - String password
            - int level
            + getUser_id()
            + setUser_id(long)
            + getUsername()
            + setUsername(String)
            + getPassword()
            + setPassword(String)
            + getLevel()
            + setLevel(int)
        }

        class AuditingData {
            - long id
            - String createdBy
            - LocalDateTime createdDate
            - String typeRequest
            + getId()
            + setId(long)
            + getCreatedBy()
            + setCreatedBy(String)
            + getCreatedDate()
            + setCreatedDate(LocalDateTime)
            + getTypeRequest()
            + setTypeRequest(String)
            + toString()
        }
    }

    package dto {
        class UserDto {
            - String username
            - int level
            + getUsername()
            + setUsername(String)
            + getLevel()
            + setLevel(int)
        }
    }
}

package "com.minijuegos.audit_service.persistence" {
    package model {
        class AuditingData {
            - long id
            - String createdBy
            - LocalDateTime createdDate
            - String typeRequest
            + getId()
            + setId(long)
            + getCreatedBy()
            + setCreatedBy(String)
            + getCreatedDate()
            + setCreatedDate(LocalDateTime)
            + getTypeRequest()
            + setTypeRequest(String)
            + toString()
        }
    }
}

@enduml

```

<div align="center">
 <h2>Diagrama de Entidad-Relacion</h2>
</div>

### Descripción de los Elementos del Diagrama

#### Entidades:
- **User**: Representa a un usuario registrado en el sistema.
  - *userId*: Identificador único del usuario (int)
  - *username*: Nombre de usuario (varchar)
  - *password*: Contraseña del usuario (varchar)
  - *level*: Nivel de la cuenta del usuario (int)

- **AuditingData**: Registra datos de auditoría relacionados con las acciones de los usuarios.
  - *auditId*: Identificador único del registro de auditoría (int)
  - *createdBy*: Usuario que realizó la acción (varchar)
  - *createdDate*: Fecha y hora en que se realizó la acción (datetime)
  - *typeRequest*: Tipo de acción realizada (varchar)

#### Relaciones:
- La relación entre **User** y **AuditingData** indica que un usuario puede tener múltiples registros de auditoría, pero cada registro de auditoría está asociado a un solo usuario.

<div align="center">
  <img src="https://github.com/aleramiirez/Minigames-Api/assets/121113496/c8518dae-e448-4f53-bfcb-fdb3e517a4b3" alt="Proyecto" height="400" width="400"/>
</div>

### Codigo:
```PantUML
@startuml

entity User {
  + userId: int
  --
  username: varchar
  password: varchar
  level: int
}

entity AuditingData {
  + auditId: int
  --
  createdBy: varchar
  createdDate: datetime
  typeRequest: varchar
}

User --o{ AuditingData

@enduml

```

<div align="center">
 <h2>Diagrama de Componentes</h2>
</div>

### Descripción de los Elementos del Diagrama

### Descripción de Componentes

#### API Gateway:
El API Gateway actúa como punto de entrada para todas las solicitudes de los clientes y facilita la comunicación entre los diferentes servicios.

#### Login Service:
El servicio de inicio de sesión maneja la autenticación de usuarios y gestiona las solicitudes relacionadas con el inicio de sesión y registro. Además, se comunica con el servicio de auditoría para enviar datos de inicio de sesión y registro.

#### User Functions:
El servicio de funciones de usuario proporciona funcionalidades relacionadas con la gestión de usuarios, como la búsqueda de usuarios y la actualización de niveles.

#### Audit Service:
El servicio de auditoría registra eventos de inicio de sesión y registro enviados por el servicio de inicio de sesión.

#### Discovery Server:
El Discovery Server es responsable de la detección y registro de los diferentes servicios disponibles en la arquitectura del sistema. Todos los servicios se registran en el Discovery Server para permitir la detección y comunicación entre ellos.


<div align="center">
  <img src="https://github.com/aleramiirez/Minigames-Api/assets/121113496/e90c8a25-956d-43d9-93d0-a0cdb4ceb233" alt="Proyecto" height="400" width="400"/>
</div>

### Codigo:
```PlantUML
@startuml

package "API Gateway" {
    [API-Gateway]
}

package "Login Service" {
    [Login-Service]
}

package "User Functions" {
    [User-Functions]
}

package "Audit Service" {
    [Audit-Service]
}

package "Discovery Server" {
    [Discovery-Server]
}

[API-Gateway] --> [Discovery-Server] : Registra servicio
[API-Gateway] --> [Login-Service] : Facilita peticiones
[API-Gateway] --> [User-Functions] : Facilita peticiones
[Login-Service] --> [Audit-Service] : Envía datos de login y registro
[User-Functions] --> [Discovery-Server] : Registra servicio
[Login-Service] --> [Discovery-Server] : Registra servicio
[Audit-Service] --> [Discovery-Server] : Registra servicio

@enduml

```
<div align="center">
 <h2>Diagrama de Casos de Prueba</h2>
</div>

### Descripción de los Elementos del Diagrama

#### 1. Iniciar Sesión (Login)
- **Actor Principal**: Usuario
- **Descripción**: Prueba que el usuario pueda iniciar sesión correctamente en el juego.

#### 2. Registrarse (Register)
- **Actor Principal**: Usuario
- **Descripción**: Prueba que el usuario pueda registrarse correctamente en el juego.

#### 3. Buscar Usuario (Search User)
- **Actor Principal**: Usuario
- **Descripción**: Prueba que el usuario pueda buscar otros usuarios dentro del juego.

#### 4. Subir de Nivel (Level Up)
- **Actor Principal**: Usuario
- **Descripción**: Prueba que el usuario pueda subir de nivel dentro del juego.

#### 5. Tirar y Levantar Servicio de Auditoría
- **Actor Principal**: Usuario
- **Descripción**: Prueba la capacidad del sistema para recuperar y procesar los datos de auditoría correctamente después de reiniciar el servicio de auditoría.


<div align="center">
  <img src="https://github.com/aleramiirez/Minigames-Api/assets/121113496/af9cd74f-3853-4fe7-843d-ccb6b639d5f4" alt="Proyecto" height="400" width="400"/>
</div>

### Codigo:
```PlantUML
@startuml
left to right direction

actor Usuario as U #black

package "Casos de Prueba" {
    usecase "Iniciar Sesión (Login)" as UC1
    usecase "Registrarse (Register)" as UC2
    usecase "Buscar Usuario (Search User)" as UC3
    usecase "Subir de Nivel (Level Up)" as UC4
    usecase "Tirar y Levantar Servicio de Auditoría" as UC5
}

U --> UC1 : Realiza
U --> UC2 : Realiza
U --> UC3 : Realiza
U --> UC4 : Realiza
U --> UC5 : Realiza
@enduml
