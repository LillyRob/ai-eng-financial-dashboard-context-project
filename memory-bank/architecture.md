# Arquitectura

Detalle completo de endpoints y servicios en [docs/project-overview.md](../docs/project-overview.md).

```text
Navegador ──► Vite dev server (5173) ──proxy /api──► FastAPI (8000) ──► movimientos mock generados por petición
```

- **Entry points**: backend `app.main:app` ([main.py](../backend/app/main.py#L6)); frontend `src/main.tsx` ([main.tsx](../frontend/src/main.tsx#L6-L10)).
- **Endpoints**: un único router en [routes.py](../backend/app/routes.py). El frontend solo usa `GET /api/metrics` ([App.tsx](../frontend/src/App.tsx#L16)).
- **Servicios**: `backend` (puertos 8000 y 5678 para debugpy) y `frontend` (5173), definidos en [docker-compose.yml](../docker-compose.yml). El frontend depende del backend ([docker-compose.yml](../docker-compose.yml#L11-L12)).
- **Conexión**: Vite reenvía `/api` a `http://backend:8000` ([vite.config.ts](../frontend/vite.config.ts#L11-L15)). `VITE_API_BASE_URL` sustituye el origen si se define ([App.tsx](../frontend/src/App.tsx#L13)).

## Arranque y verificación

```bash
docker compose up --build
```

([README.md](../README.md#L41-L43)). Frontend en `http://localhost:5173`, backend en `http://localhost:8000`, documentación de la API en `/docs`.

Verificaciones de arranque (manuales, de la fase de documentación): `/health` devuelve HTTP 200 con `status: ok`; `/api/metrics` responde directamente y a través del proxy de Vite; el dashboard muestra cuatro KPIs y dos gráficos. Detalle en [verification.md](../verification.md).

## Comandos de validación

- Backend: `python -m pytest -q` desde `backend/`.
- Frontend: `npm test -- --run` y `npm run lint` desde `frontend/`.
