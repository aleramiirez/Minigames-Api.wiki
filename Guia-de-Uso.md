## Postman

> Para probar la funcionalidad de la API usaremos una herramienta llamada postman que hará peticiones a los distintos endpoints definidos en los `controllers` de la API. Todas las peticiones se harán el local, para probarlo desplegado cambia la palabra `localhost` por la IP que le corresponda.

1. Primero probaremos si funciona el login y el registro de la api para ello añade pincha en `add request` y pon los siguientes endpoints:
   - Registro: Introduce `http://localhost:8080/auth/register`, luego dirigete a `body`, dentro de este a `raw` y pon los datos necesarios para registrar al usuario, por ejemplo: 
``` JSON 
{
    "username":"Salva",
    "password":"abcd1234"
} 

```
La petición te debería devolver algo como: 

   - Login: Introduce `http://localhost:8080/auth/login`, luego dirigete a `body`, dentro de este a `raw` y pon los datos necesarios para registrar al usuario, por ejemplo: 
``` JSON 
{
    "username":"Salva",
    "password":"abcd1234"
} 

```
La petición te debería devolver algo como:

2. Ahora probaremos las funciones de usuarios:
   - Buscar Usuario: Introduce `http://localhost:8080/api/v1/users/getUser/`, al final de la ruta añadele el nombre de usuario que quieras buscar, por ejemplo, `http://localhost:8080/api/v1/users/getUser/salva`. La petición te deberia devolver algo como: 

   - Subir de nivel: Introduce `http://localhost:8080/api/v1/users/levelUp`. La petición te deberia devolver algo como: 