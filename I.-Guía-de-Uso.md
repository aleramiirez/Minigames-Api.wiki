## Postman

> Postman es una herramienta fundamental para probar la funcionalidad de la API. Con ella, podemos realizar peticiones a los distintos endpoints definidos en los controllers de la API y verificar su correcto funcionamiento.

### 1. Procedimiento

- **URL base**: `http://localhost:8080` (para probar en local). Reemplazar por la IP correspondiente si se prueba en un entorno desplegado.

### 2. Pruebas de autenticación:

- **Registro de Usuarios:**

   - Endpoint: `http://localhost:8080/auth/register`
   - Método: `POST`
   - Body: `JSON`
   - Ejemplo de datos:
``` JSON 
{
    "username":"Salva",
    "password":"abcd1234"
} 

```
   - Respuesta esperada: `JSON` con información del usuario registrado.
- **Inicio de Sesión:**

   - Endpoint: `http://localhost:8080/auth/login`
   - Método: `POST`
   - Body: `JSON`
   - Ejemplo de datos:
``` JSON 
{
    "username":"Salva",
    "password":"abcd1234"
} 

```
   - Respuesta esperada: `JSON` con información del usuario logeado.

### 3. Pruebas de funciones de usuario:

- **Buscar Usuario:**

   - Endpoint: `http://localhost:8080/api/v1/users/getUser/ + nombre de usuario` (ej: `http://localhost:8080/api/v1/users/getUser/salva`)
   - Método: `GET`
   - Respuesta esperada: `JSON` con información del usuario buscado.

- **Subir de Nivel:**

   - Endpoint: `http://localhost:8080/api/v1/users/levelUp`
   - Método: `PUT`
   - Respuesta esperada: `JSON` con información sobre la actualización del nivel del usuario.

 ### Notas

- Adaptar los endpoints y datos de ejemplo según la estructura y requerimientos específicos de la API.
- Utilizar Postman para explorar y probar las diferentes funcionalidades de la API de forma interactiva.

### Recursos Adicionales

- [Documentación de Postman](https://learning.postman.com/docs/introduction/overview/)