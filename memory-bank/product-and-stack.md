# Producto y stack

## Producto

Dashboard de métricas financieras. Muestra cuatro KPIs (Total Income, Total Outcome, Profit, Profit Margin) y dos gráficos mensuales (Income vs. Outcome y Profit Margin %) ([kpi-row.tsx](../frontend/src/components/dashboard/kpi-row.tsx#L15-L39)).

Los datos son **mock**: el backend genera 360 movimientos (12 meses × 30) ([routes.py](../backend/app/routes.py#L94-L104)). No hay base de datos ([docs/project-overview.md](../docs/project-overview.md)).

## Stack

| Capa | Tecnologías | Referencia |
|---|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind, Recharts | [package.json](../frontend/package.json#L15-L22) |
| Backend | FastAPI, Uvicorn, Python 3.13 (imagen) | [requirements.txt](../backend/requirements.txt), [Dockerfile](../backend/Dockerfile#L1) |
| Tests | Vitest (frontend), pytest (backend) | [package.json](../frontend/package.json#L11), [test_routes.py](../backend/tests/test_routes.py) |
| Contenedores | Docker Compose; Node 24 alpine (frontend) | [docker-compose.yml](../docker-compose.yml), [frontend Dockerfile](../frontend/Dockerfile#L1) |
