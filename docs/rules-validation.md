# Validación de reglas

Registro de la validación de las reglas de [.agents/rules](../.agents/rules/). Descubrimiento: [AGENTS.md](../AGENTS.md) indica `./.agents/rules` como ubicación de las reglas de trabajo, y cada archivo declara su alcance en la cabecera "Alcance:".

Comandos ejecutados en esta fase: `python -m pytest -q` (backend) → 18 passed, 1 warning (deprecación de httpx en el `TestClient` de Starlette); `npm test -- --run` (frontend) → 5 passed; `npm run lint` → código 0. Antes de los cambios, pytest tenía 15 tests. La línea base del frontend no cambió.

Estados: **pasa**, **fallo** (detectado y no corregido), **parcial**, **no verificada**.

## Backend

| Regla | Tarea | Evidencia de aplicación | Resultado | Refinamiento |
|---|---|---|---|---|
| B-01 | Generar movimientos con RNG local | [routes.py](../backend/app/routes.py#L95) `rng = random.Random(seed)`; [test_routes.py](../backend/tests/test_routes.py#L53) comprueba el estado global de `random`. Salida `seed=42` comparada con HEAD vía `git archive`: idéntica, 360 movimientos | **pasa** | El riesgo de concurrencia sigue sin confirmar; no se ha probado |
| B-02 | Fuente única de movimientos | Única llamada a `generate_mock_movements` en [load_movements](../backend/app/routes.py#L106-L110); [test_routes.py](../backend/tests/test_routes.py#L63) compara B2B con el filtro de `/api/metrics` | **pasa** | Sin cambios |
| B-03 | Helper único de filtro por `business_type` | Filtro único en [load_movements](../backend/app/routes.py#L106-L110). Test existente en [test_routes.py](../backend/tests/test_routes.py#L163) solo cubre `/summary` | **parcial** | `/categories/top`, `/comparison` y `/alerts` no tienen test de `business_type` |
| B-04 | Rechazar rango invertido | [routes.py](../backend/app/routes.py#L311-L313) responde 422; [test_routes.py](../backend/tests/test_routes.py#L73) lo comprueba; el caso válido sigue en [test_routes.py](../backend/tests/test_routes.py#L187) | **pasa** | Sin cambios |
| B-05 | Tests de fechas con fecha fijada | Comprobación directa con `routes.date` simulado: 2025-06-01 → datos 2024-2025; 2026-06-01 → datos 2025-2026. Parchear `routes.date` con `monkeypatch` rompe la creación de endpoints de FastAPI | **parcial** | La regla propone pasar `today` explícitamente en lugar de parchear. Esa refactorización no se ha hecho (fuera de alcance) |

## Frontend

| Regla | Tarea | Evidencia de aplicación | Resultado | Refinamiento |
|---|---|---|---|---|
| F-01 | Buscar importaciones de `mock-data` | `grep -rn mock-data frontend/src` sin importaciones; la definición sigue en [mock-data.ts](../frontend/src/lib/mock-data.ts#L5-L7) | **pasa** | Eliminar o documentar el archivo queda como decisión pendiente |
| F-02 | Crear test colocado y ejecutar `npm test` | Vitest ejecuta el test existente colocado en [financial-utils.test.ts](../frontend/src/lib/financial-utils.test.ts#L35-L36). No se creó un test nuevo | **parcial** | Es una convención, no un mecanismo técnico: la configuración de Vitest acepta tests en cualquier ubicación |
| F-03 | Comparar encabezado con `facets` | Encabezado: [App.tsx](../frontend/src/App.tsx#L49) `"2024 - Full Year"`. `/api/metrics/facets` devuelve `min_date` 2025-12-02 y `max_date` 2026-11-27 (fecha del entorno) | **fallo** | Detectado, no corregido. Pendiente implementar `period` desde `facets` |
| F-04 | Revisión visual del idioma | Etiquetas en inglés en [kpi-row.tsx](../frontend/src/components/dashboard/kpi-row.tsx#L15) y mensaje en español en [App.tsx](../frontend/src/App.tsx#L37) | **no verificada** | Revisión visual no realizada. Falta que el equipo defina el idioma |

## Entre capas

| Regla | Tarea | Evidencia de aplicación | Resultado | Refinamiento |
|---|---|---|---|---|
| X-01 | `grep` de literales en ambos lados | Los literales de [routes.py](../backend/app/routes.py#L11-L14) aparecen en [financial-types.ts](../frontend/src/lib/financial-types.ts#L1-L3) | **pasa** | Sin cambios |
| X-02 | Comparar beneficio `computeKPIs` con `calculate_net_value` | Test temporal con datos `seed=42` exportados: JS 496014.6100000014, Python 496014.61. Test temporal eliminado tras la comprobación | **parcial** | Solo conjunto completo. Comparar con tolerancia, no con igualdad exacta. Rangos de `/comparison` no comprobados |
| X-03 | Comparar menciones de `VITE_API_BASE_URL` | [README.md](../README.md#L45-L46) y [README.es.md](../README.es.md#L46) | **pasa** | Sin cambios |

## Infraestructura

| Regla | Tarea | Evidencia de aplicación | Resultado | Refinamiento |
|---|---|---|---|---|
| I-01 | `docker compose build frontend` y comprobar el lockfile | [frontend/Dockerfile](../frontend/Dockerfile#L6) usa `npm install`. El lockfile está excluido por la política de contenido y no se ha leído. Docker no está activo | **no verificada** | Reformulada como reproducibilidad, no como edición del host. Requiere permiso para leer el lockfile y Docker |
| I-02 | `grep "==" backend/requirements.txt` | Sin resultados en [requirements.txt](../backend/requirements.txt#L1-L6) | **fallo** | Detectado, no corregido. Fijar versiones es un cambio de dependencias (fuera de alcance) |
| I-03 | `npm run lint`, `npm test`, `pytest` | Lint código 0; vitest 5/5; pytest 18/18 | **pasa** | Sin CI en el repositorio (no existe `.github`) |

## Seguridad

| Regla | Tarea | Evidencia de aplicación | Resultado | Refinamiento |
|---|---|---|---|---|
| S-01 | `curl -H "Origin: https://ejemplo.com"` contra uvicorn local | Cabeceras observadas: `access-control-allow-origin: https://ejemplo.com` y `access-control-allow-credentials: true`, en petición simple y preflight. Configuración en [main.py](../backend/app/main.py#L8-L13) | **pasa** (cabeceras) | El impacto en el navegador no está verificado. Uvicorn se detuvo tras la comprobación |

## Pendientes

- F-03 y I-02 son fallos detectados. No se han corregido porque están fuera de alcance.
- I-01 y F-04 no están verificadas.
- B-03 y B-05 son parciales.
- Ningún test nuevo se ha incorporado al repositorio para F-02 o X-02.
