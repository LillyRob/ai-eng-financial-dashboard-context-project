# Financial Metrics Dashboard: visión general

## Producto

Dashboard de métricas financieras. Muestra cuatro KPIs (Total Income, Total Outcome, Profit, Profit Margin) y dos gráficos mensuales (Income vs. Outcome y Profit Margin %) ([kpi-row.tsx](../frontend/src/components/dashboard/kpi-row.tsx#L15-L39), [income-outcome-chart.tsx](../frontend/src/components/dashboard/income-outcome-chart.tsx#L69), [profit-percent-chart.tsx](../frontend/src/components/dashboard/profit-percent-chart.tsx#L70)).

Los datos son **mock**: el backend genera 360 movimientos (12 meses × 30) a partir de una semilla fija ([routes.py](../backend/app/routes.py#L94-L104)). No hay base de datos. Las fechas dependen de la fecha actual del servidor: los meses anteriores al mes actual caen en el año actual y el resto en el anterior ([routes.py](../backend/app/routes.py#L65-L68)). El encabezado dice "2024 — Full Year", pero es un texto fijo que no refleja los datos ([App.tsx](../frontend/src/App.tsx#L49)).

## Arquitectura

```text
Navegador ──► Vite dev server (5173) ──proxy /api──► FastAPI (8000) ──► datos mock generados por petición
```

- **Backend**: FastAPI con un único router ([main.py](../backend/app/main.py#L6-L14)). Dependencias en [requirements.txt](../backend/requirements.txt).
- **Frontend**: React 19 + TypeScript + Vite, Tailwind y Recharts ([package.json](../frontend/package.json#L15-L22)). Los cálculos de KPIs y series mensuales están en [financial-utils.ts](../frontend/src/lib/financial-utils.ts).

## Entry points

| Parte | Entry point | Referencia |
|---|---|---|
| Backend | `app.main:app` | [main.py](../backend/app/main.py#L6) |
| Frontend | `src/main.tsx` → `App` | [main.tsx](../frontend/src/main.tsx#L6-L10) |
| Tests backend | `backend/tests/test_routes.py` | [test_routes.py](../backend/tests/test_routes.py) |
| Tests frontend | `src/lib/financial-utils.test.ts` | [financial-utils.test.ts](../frontend/src/lib/financial-utils.test.ts) |

## Endpoints del backend

Definidos en [routes.py](../backend/app/routes.py). Todos se sirven bajo el mismo host y puerto (8000):

| Método y ruta | Línea | Uso |
|---|---|---|
| `GET /health` | [L243](../backend/app/routes.py#L243) | Estado del servicio |
| `GET /api/metrics` | [L248](../backend/app/routes.py#L248) | Movimientos filtrables. **Único endpoint que usa el frontend** ([App.tsx](../frontend/src/App.tsx#L16)) |
| `GET /api/metrics/facets` | [L262](../backend/app/routes.py#L262) | Valores disponibles para filtros y rango de fechas |
| `GET /api/metrics/summary` | [L268](../backend/app/routes.py#L268) | Ingresos, egresos y neto agrupados por día, semana o mes |
| `GET /api/metrics/categories/top` | [L287](../backend/app/routes.py#L287) | Categorías con mayor importe por tipo de operación |
| `GET /api/metrics/comparison` | [L305](../backend/app/routes.py#L305) | Neto de un periodo frente al periodo anterior (requiere `start_date` y `end_date`) |
| `GET /api/metrics/alerts` | [L342](../backend/app/routes.py#L342) | Periodos con aumento de egresos por encima de un umbral |
| `GET /api/metrics/b2b` | [L362](../backend/app/routes.py#L362) | Movimientos B2B |
| `GET /api/metrics/b2c` | [L378](../backend/app/routes.py#L378) | Movimientos B2C |

FastAPI sirve la documentación en `/docs` por defecto, ya que la app no la desactiva ([main.py](../backend/app/main.py#L6)).

## Servicios y conexión

Definidos en [docker-compose.yml](../docker-compose.yml):

| Servicio | Imagen (Dockerfile) | Puertos | Comando |
|---|---|---|---|
| `backend` | `python:3.13-slim` ([Dockerfile](../backend/Dockerfile#L1)) | 8000, 5678 (debugpy) | `uvicorn app.main:app --reload` bajo `debugpy` ([Dockerfile](../backend/Dockerfile#L12)) |
| `frontend` | `node:24-alpine` ([Dockerfile](../frontend/Dockerfile#L1)) | 5173 | `npm run dev` ([Dockerfile](../frontend/Dockerfile#L12)) |

- `frontend` depende de `backend` ([docker-compose.yml](../docker-compose.yml#L11-L12)).
- El navegador llama a `/api/metrics` en el mismo origen. Vite reenvía `/api` a `http://backend:8000` ([vite.config.ts](../frontend/vite.config.ts#L11-L15)). Por eso no hacen falta variables de entorno por defecto.
- `VITE_API_BASE_URL` sustituye el origen de la API si está definida ([App.tsx](../frontend/src/App.tsx#L13)).

## Ejecución

```bash
docker compose up --build
```

([README.md](../README.md#L41-L43))

- Frontend: http://localhost:5173
- Backend: http://localhost:8000 (documentación en `/docs`)

Tests (definidos, no ejecutados en esta fase):

- Backend: `pytest` desde `backend/` (dependencias en [requirements.txt](../backend/requirements.txt)).
- Frontend: `npm test` desde `frontend/` ([package.json](../frontend/package.json#L11)).

Para la verificación de cada afirmación, ver [verification.md](../verification.md).
