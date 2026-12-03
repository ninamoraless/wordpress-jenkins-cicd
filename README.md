# WordPress CI/CD · Jenkins + Docker

Despliegue automatizado de WordPress y MySQL con un pipeline declarativo de Jenkins.

**Tecnologías:** Jenkins · Docker Compose · WordPress · MySQL 8 · Git

## Pipeline
`Checkout` → `Preparar variables` → `Detener ambiente` → `Desplegar ambiente` → `Verificar despliegue`

## Puntos clave
- `jenkins-docker/Dockerfile` crea una imagen de Jenkins con Docker CLI y Compose.
- WordPress espera al *healthcheck* de MySQL antes de iniciar.
- Las credenciales no están en el repositorio: Jenkins las toma de su almacén de credenciales.

## Cómo ejecutarlo
**Local**
```bash
cp .env.example .env              # completar con valores propios
docker compose up -d
```

**Con Jenkins**
1. Usa un Jenkins con acceso a Docker y los plugins Pipeline, Git, Credentials Binding y Timestamper.
2. Crea una credencial de tipo *Secret file* con ID `wordpress-env` y sube tu `.env`.
3. Crea un pipeline desde SCM que apunte a este repositorio y ejecútalo.

WordPress queda disponible en http://localhost:8000.
