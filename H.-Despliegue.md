# Azure

## - Creación de recursos

1. **Servidor MySQL**
2. **Maquina Virtual**
3. **Registro de contenedores** (Si se suben las imágenes de Docker a un repositorio Azure)
4. **Cluster** (Si se va a utilizar Kubernetes para el despliegue)

## - Configuración de recursos

 - **Servidor MySql:** entra en `redes` y activa `Reglas del fireware` y modifícalas según tus preferencias, introduce almenos la IP de la maquina virtual.
 - **Maquina Virtual:** En `Redes/Configuración de red` crea `ACL del puerto/Regla de puerto de entrada` y añade reglas por cada puerto que vas a usar en tu proyecto.
 - **Registro de contenedores:** Dirígete a `Configuración/Clave de acceso` y permite la opción `Usuario administrador` y usa las credenciales proporcionadas si necesitas acceder al al registro.
 - **Cluster:** Pulsa `Conectar` y sigue los pasos que pone en el menú que se desplegará con los comandos necesarios.

## - Desplegar con Kubernetes

1. Crea una carpeta `manifest` en la raíz del proyecto dentro de la maquina virtual.
2. Dentro de ella crea dos archivos:
 - deployment.yaml: este archivo servirá para desplegar tus servicios. Aquí tienes un ejemplo, [deployment.yaml](https://github.com/anavarroo/GestionGenericaP/blob/main/manifests/deployment.yaml).
 - service.yaml: este archivo servira para hacer públicos tus servicios y que se pueda acceder a ellos. Aquí tienes un ejemplo, [service.yaml](https://github.com/anavarroo/GestionGenericaP/blob/main/manifests/service.yaml).
3. Entra en el Putty y realiza los siguientes comandos:
 - `kubectl create ns (nombre del espacio)`: para crear un namespace
 - `kubectl apply -f deployment.yaml -n (nombre del espacio)`: para levantar los despliegues
 - `kubectl apply -f service.yaml -n (nombre del espacio)`: para levantar el servicio que hace publico los despliegues

 **Otros comandos utiles:**
 - `kubectl get namespace`: para ver los namespace disponibles
 - `kubectl get deployments -n (nombre del espacio)`: para mostrar los despliegues
 - `kubectl get services -n (nombre del espacio)`: para mostrar los servicios
 - `kubectl delete deployment -n (nombre del espacio)`: para eliminar el despliegue
 - `kubectl delete service -n (nombre del espacio)`: para eliminar el servicio
 - `kubectl describe service (tag dado al service.yaml) -n (nombre del espacio)`: para mostrar información de los servicios
 - `kubectl get pod - n (nombre del espacio)`: muestra la información de un pod
 - `kubectl logs -n (nombre del espacio) (nombre del pod) (nombre del servicio)`: muestra los logs del servicio
