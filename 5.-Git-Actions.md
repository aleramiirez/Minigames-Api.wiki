# GitHub Actions Workflow: Push Docker Images to Hub

Este archivo define un workflow de GitHub Actions para construir y subir imágenes Docker a Docker Hub cuando hay un push o pull request en la rama `main`.

## Disparadores

El workflow se activa en los siguientes eventos:
- `push` a la rama `main`.
- `pull_request` en la rama `main`.

## Jobs

### build

Este job se ejecuta en un contenedor de Ubuntu (`ubuntu-latest`) y consta de varios pasos:

1. **Check out the repository**: 
   - Utiliza la acción `actions/checkout@v4` para clonar el repositorio en el runner.

2. **Set up JDK 17**:
   - Configura el JDK 17 utilizando `actions/setup-java@v3` con la distribución `temurin`. También habilita la caché para Maven.

3. **Build with Maven**:
   - Ejecuta el comando `mvn --batch-mode package` para compilar el proyecto utilizando Maven.

4. **Log in to Docker Hub**:
   - Utiliza `docker/login-action@v2` para autenticar en Docker Hub con las credenciales almacenadas en los secretos del repositorio (`DOCKER_USERNAME` y `DOCKER_PASSWORD`).

5. **Build and push Docker images for login-service**:
   - Navega al directorio `login-service`, construye la imagen Docker y la sube a Docker Hub bajo el tag `aleramiirez/minigames:login-service`.

6. **Build and push Docker images for discovery-server**:
   - Navega al directorio `discovery-server`, construye la imagen Docker y la sube a Docker Hub bajo el tag `aleramiirez/minigames:discovery-server`.

7. **Build and push Docker images for audit-service**:
   - Navega al directorio `audit-service`, construye la imagen Docker y la sube a Docker Hub bajo el tag `aleramiirez/minigames:audit-service`.

8. **Build and push Docker images for user-functions**:
   - Navega al directorio `user-functions`, construye la imagen Docker y la sube a Docker Hub bajo el tag `aleramiirez/minigames:user-functions`.

9. **Build and push Docker images for api-gateway**:
   - Navega al directorio `api-gateway`, construye la imagen Docker y la sube a Docker Hub bajo el tag `aleramiirez/minigames:api-gateway`.

Este workflow asegura que cada cambio en la rama `main` se construya y se despliegue automáticamente, manteniendo las imágenes Docker actualizadas en Docker Hub.
