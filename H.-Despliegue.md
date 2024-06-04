# Azure

## - Creación de recursos

1. **Servidor MySQL**
2. **Maquina Virtual**
3. **Registro de contenedores** (Si se suben las imágenes de Docker a un repositorio Azure)

## - Configuración de recursos

 - **Servidor MySql:** entra en `redes` y activa `Reglas del fireware` y modifícalas según tus preferencias, introduce almenos la IP de la maquina virtual.
 - **Maquina Virtual:** En `Redes/Configuración de red` crea `ACL del puerto/Regla de puerto de entrada` y añade reglas por cada puerto que vas a usar en tu proyecto.
 - **Registro de contenedores:** Dirígete a `Configuración/Clave de acceso` y permite la opción `Usuario administrador` y usa las credenciales proporcionadas si necesitas acceder al al registro.

## - Desplegar con Docker Compose

1. Introduce el archivo `docker-compose` en la maquina virtual (puedes eliminar los .jar introducidos en los pasos anteriores)
2. Si las imágenes de tu `docker-compose` son imágenes construidas en local, haz un build antes de ejecutarlas, si las descargas de docker-hub no hay que hacer el build.
3. Para ejecutar el proyecto introduce `docker-compose -f docker-compose.yml up`
