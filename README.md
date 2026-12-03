# Semana 4 — Despliegue de Tienda SENA

Proyecto de las prácticas Docker Compose y despliegue. La aplicación personalizada presenta productos del Huila, usa MySQL con volumen persistente y expone Adminer para administración.

## Carpetas

- [`tienda-sena/`](./tienda-sena/): código fuente, Compose local y documentación.
- [`servidor-tienda/`](./servidor-tienda/): Compose de servidor basado en imágenes Docker Hub.
- [`.github/workflows/docker-publish.yml`](./.github/workflows/docker-publish.yml): publicación automatizada de las imágenes.
- [`Informe_Practicas_Docker_Semana4.docx`](./Informe_Practicas_Docker_Semana4.docx) y [`Informe_Practicas_Docker_Semana4.pdf`](./Informe_Practicas_Docker_Semana4.pdf): informes de entrega.
- [`evidencias/`](./evidencias/): capturas reales de la tienda funcionando y de Adminer.

## Ejecución local

Desde `tienda-sena/`, crea `.env` a partir de `.env.example`, establece `DB_PASSWORD` y ejecuta:

```powershell
docker compose up -d --build
```

Web: http://localhost:8080 · API: http://localhost:3000/api/health · Adminer: http://localhost:8081.

Consulta [`tienda-sena/README.md`](./tienda-sena/README.md) para el despliegue, las versiones y los pasos de reversión. No publiques archivos `.env` ni credenciales.