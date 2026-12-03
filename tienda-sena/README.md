# Tienda SENA — Sabores del Huila

Aplicación personalizada para la formación **Despliegue de Aplicaciones y Servicios en Contenedores Docker** (SENA · CIES). Presenta productos tradicionales huilenses y guarda el catálogo en MySQL.

## Servicios

| Servicio | Tecnología | Acceso |
|---|---|---|
| `web` | React, Vite y Nginx | http://localhost:8080 (desarrollo) |
| `api` | Node.js 20, Express y MySQL | http://localhost:3000/api/health |
| `db` | MySQL 8.4 con volumen persistente | Solo red interna de Docker |
| `adminer` | Adminer | http://localhost:8081 |

## Inicio local

1. Copia `.env.example` a `.env` y establece una contraseña segura en `DB_PASSWORD`.
2. Desde esta carpeta, ejecuta:

   ```powershell
   docker compose up -d --build
   docker compose ps
   ```

3. Abre http://localhost:8080. Adminer está en http://localhost:8081; conéctate usando servidor `db`, usuario `root`, la contraseña de `.env` y base de datos `tienda`.

Los productos de ejemplo faltantes se agregan al iniciar la API; los productos existentes no se eliminan. La base de datos se conserva en el volumen `datos`. No uses `docker compose down -v` si quieres preservar los datos.

## API

- `GET /api/health`: estado, versión, tienda y almacenamiento.
- `GET /api/productos`: catálogo.
- `POST /api/productos`: agrega un producto con `{ "nombre": "...", "precio": 1000 }`.

## Despliegue con imágenes

El Compose de servidor está en `../servidor-tienda/compose.yaml`. Su `.env.example` permite probar la Práctica 2 con `api-tienda:2.1` y `web-tienda:2.0` publicados bajo `stiben2009`. Si todavía no tienes un `.env` en esa carpeta, copia el ejemplo como `.env`; si ya existe, consérvalo y completa `DOCKERHUB_USER`, `DB_PASSWORD` y las versiones publicadas. Después ejecuta:

```powershell
docker compose pull
docker compose up -d
```

La aplicación web usa Nginx como proxy para `/api`, por lo que no necesita conocer la IP pública del servidor. Mantén MySQL accesible solo dentro de la red de Docker.

Para publicar imágenes de la Práctica 3, configura en GitHub los secretos `DOCKERHUB_USERNAME` y `DOCKERHUB_TOKEN`, crea y publica una etiqueta Git `v3.0.0`, y la acción `.github/workflows/docker-publish.yml` construirá y publicará las etiquetas `3.0.0`, `3.0` y `latest` para la API y la web en Docker Hub. La versión se toma de `backend/package.json`.

Para actualizar o volver atrás en el servidor, cambia `API_VERSION` y `WEB_VERSION` en su `.env` a etiquetas que ya existan en Docker Hub y ejecuta `docker compose pull` seguido de `docker compose up -d`. No publiques credenciales ni el archivo `.env`.
