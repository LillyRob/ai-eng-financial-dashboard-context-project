# Verificación de afirmaciones

Estados: **Verificado** (confirmado en código o ejecución), **Verificado manualmente** (comprobado por el usuario en Codespaces), **Corregido** (la afirmación inicial era incorrecta), **No verificado**.

## Afirmaciones

| # | Afirmación | Evidencia | Estado |
|---|---|---|---|
| 1 | Backend entry point `app.main:app` | [main.py](backend/app/main.py#L6-L14) | Verificado |
| 2 | Frontend entry point `src/main.tsx` → `App` | [main.tsx](frontend/src/main.tsx#L6-L10) | Verificado |
| 3 | Servicios `frontend` (5173) y `backend` (8000, 5678) | [docker-compose.yml](docker-compose.yml#L6-L20) | Verificado |
| 4 | Ambos servicios activos con Docker Compose | Comprobación manual del usuario | Verificado manualmente |
| 5 | `GET /health` devuelve HTTP 200 y `{"status":"ok"}` | [routes.py](backend/app/routes.py#L243-L245); comprobación manual | Verificado manualmente |
| 6 | `/api/metrics` responde directamente en el backend | `curl localhost:8000/api/metrics`: 360 registros | Verificado |
| 7 | `/api/metrics` responde a través del proxy de Vite | `curl localhost:5173/api/metrics`: HTTP 200. Proxy en [vite.config.ts](frontend/vite.config.ts#L11-L15) | Verificado |
| 8 | Dashboard con cuatro KPIs y dos gráficos | [kpi-row.tsx](frontend/src/components/dashboard/kpi-row.tsx#L15-L39); comprobación visual del usuario | Verificado manualmente |
| 9 | El periodo es "2024 - Full Year" | El texto está fijo en [App.tsx](frontend/src/App.tsx#L49), pero los datos no son de 2024 | **Corregido**: el encabezado es texto estático y no refleja los datos |
| 10 | Los datos corresponden a 2024 | Los datos dependen de `date.today()` ([routes.py](backend/app/routes.py#L65-L68)). Con fecha 2026-12-02, la API devuelve 330 movimientos de 2026 y 30 de 2025 (diciembre). Los gráficos muestran 2026 (comprobación manual) | **Corregido**: la generación es relativa a la fecha actual, no a 2024 |
| 11 | Datos mock de 360 movimientos (12 meses × 30) | [routes.py](backend/app/routes.py#L99-L102); `assert len(movements) == 360` en [test_routes.py](backend/tests/test_routes.py#L15). `curl` a la API: 360 | Verificado (el test no se ha ejecutado; el recuento se confirmó con la API) |
| 12 | Uso de semilla fija (`seed=42`) | `random.seed(seed)` en [routes.py](backend/app/routes.py#L95-L96) y todas las rutas llaman con `seed=42` (p. ej. [routes.py](backend/app/routes.py#L255)) | Verificado en código |
| 13 | Reproducibilidad de los datos | Dos llamadas consecutivas a `/api/metrics` devolvieron el mismo md5 (`f3252c46…`) el mismo día. Las fechas dependen de la fecha actual ([routes.py](backend/app/routes.py#L65-L68)), así que la salida cambia de un día a otro o al cambiar de mes/año. Con la misma fecha, el resultado es reproducible. Solo se ha comprobado en una sola fecha y en llamadas secuenciales | Verificado para llamadas secuenciales el mismo día. **No verificado** en concurrencia: el RNG es global (`random`) y las rutas son funciones síncronas, por lo que llamadas simultáneas podrían intercalar consumos del RNG. Es una inferencia del código |
| 14 | Sin base de datos | El backend no importa ningún cliente de BD ([main.py](backend/app/main.py#L1-L4), [routes.py](backend/app/routes.py#L1-L9)); no hay conexión, modelo persistente ni archivo de datos. Los movimientos se generan en memoria en cada petición ([routes.py](backend/app/routes.py#L94-L104)). Compose solo define `frontend` y `backend` ([docker-compose.yml](docker-compose.yml#L2-L22)). Búsqueda de `sqlite|sqlalchemy|postgres|mysql|mongo|redis|create_engine|database|open(` en `backend/app`, `backend/Dockerfile` y `docker-compose.yml`: sin coincidencias. Las dependencias tampoco incluyen drivers ([requirements.txt](backend/requirements.txt#L1-L6)) | Verificado en implementación |
| 15 | El frontend solo usa `/api/metrics` | `grep "api/"` en `frontend/src` solo encuentra [App.tsx](frontend/src/App.tsx#L16) | Verificado |
| 16 | Endpoints secundarios: rutas completas bajo `/api/metrics` | Definidos en [routes.py](backend/app/routes.py#L262) (`/facets`), [L268](backend/app/routes.py#L268) (`/summary`), [L287](backend/app/routes.py#L287) (`/categories/top`), [L305](backend/app/routes.py#L305) (`/comparison`), [L342](backend/app/routes.py#L342) (`/alerts`), [L362](backend/app/routes.py#L362) (`/b2b`), [L378](backend/app/routes.py#L378) (`/b2c`). `curl` a cada ruta: HTTP 200. `/comparison` probado con `start_date` y `end_date` | Verificado |
| 17 | CORS abierto (`allow_origins=["*"]`) | [main.py](backend/app/main.py#L7-L13) | Verificado |
| 18 | Documentación en `http://localhost:8000/docs` | FastAPI la activa por defecto y no se desactiva en [main.py](backend/app/main.py#L6). `curl localhost:8000/docs`: HTTP 200 | Verificado |
| 19 | `VITE_API_BASE_URL` es opcional | [App.tsx](frontend/src/App.tsx#L13) usa `?? ""` | Verificado |
| 20 | Copiar `frontend/.env.example` a `.env` | Mencionado en [README.md](README.md#L45-L46). El archivo está excluido por la política de contenido de la organización | No verificado |
| 21 | El proxy `/api` solo funciona dentro de Compose | Inferencia a partir del host `backend` en [vite.config.ts](frontend/vite.config.ts#L13). No se ha probado `npm run dev` fuera de Compose | No verificado |
| 22 | `pytest` en `backend/` y `npm test` en `frontend/` | Scripts en [package.json](frontend/package.json#L11). `conftest.py` ajusta `sys.path` ([conftest.py](backend/tests/conftest.py#L5-L7)) | No ejecutado: sin resultado de tests |
| 23 | `.agents/rules`, `.agents/skills` y `memory-bank` | Comprobado con `ls`: no existen | Verificado (ausentes) |
| 24 | Imágenes `python:3.13-slim` y `node:24-alpine` | [backend/Dockerfile](backend/Dockerfile#L1), [frontend/Dockerfile](frontend/Dockerfile#L1) | Verificado |

## Correcciones al análisis inicial (plan.md)

- **Periodo**: el análisis inicial decía "2024 (año completo)". Es incorrecto: el encabezado es fijo y los datos siguen la fecha actual (filas 9-10).
- **Referencias de línea de `App.tsx`**: el plan citaba líneas incorrectas. Valores correctos: encabezado 49 (no 59), `VITE_API_BASE_URL` 13 (no 23), `computeKPIs`/`computeMonthlyData` 32-33 (no 21 ni 42-43). `fetch` está en la línea 16, correcta.
- **Determinismo**: el análisis inicial hablaba de datos "deterministas" sin matices. Ver fila 13.
- **Proxy**: el plan decía que `npm run dev` fuera de Compose "probablemente rompe `/api`". Sigue sin verificarse (fila 21).

## Pendiente

- Ejecutar `pytest` y `npm test` para confirmar los tests (fila 22).
- Confirmar el comportamiento de `/api` fuera de Compose (fila 21).
- Revisar `frontend/.env.example` si la política de contenido lo permite (fila 20).
- Probar reproducibilidad con peticiones concurrentes y en otra fecha (fila 13).
