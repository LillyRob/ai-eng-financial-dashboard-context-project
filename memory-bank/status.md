# Estado actual

## Verificado

- **Arranque en Codespaces**: frontend y backend activos con Docker Compose; `/health` responde 200 y `status: ok`; `/api/metrics` responde directamente y por el proxy de Vite; el dashboard se ve con cuatro KPIs y dos gráficos ([verification.md](../verification.md)).
- **Fechas**: los datos dependen de `date.today()` ([routes.py](../backend/app/routes.py#L96)). El encabezado "2024 — Full Year" es texto fijo ([App.tsx](../frontend/src/App.tsx#L49)).
- **Pruebas ejecutadas en la fase de validación de reglas**:
  - `pytest`: 18 passed (antes 15), 1 warning de deprecación en Starlette/httpx.
  - `npm test -- --run`: 5 passed.
  - `npm run lint`: código 0.
- **Reglas validadas** ([docs/rules-validation.md](../docs/rules-validation.md)):
  - Pasan: B-01, B-02, B-04, F-01, X-01, X-03, I-03 y S-01 (solo cabeceras CORS observadas).
  - Parciales: B-03, B-05, F-02, X-02.
  - Fallos detectados sin corregir: F-03, I-02.
  - No verificadas: I-01, F-04.

## Cambios sin commit

- `backend/app/routes.py`: validación 422 en `/comparison`; sin otros cambios de comportamiento.
- `backend/tests/test_routes.py`: tres tests nuevos.
- `docs/`, `.agents/rules/`, `verification.md` y `memory-bank/`: documentación y reglas.

## Pendiente de comprobar

- Revisión visual del dashboard (F-04).
- I-01: el lockfile no se ha leído por política de contenido y Docker no está activo en esta sesión.
- Paridad de beneficio en rangos filtrados de `/comparison` (X-02).
- Impacto real de CORS en el navegador (S-01).
- Concurrencia real del RNG global (L-01): hipótesis no comprobada.

Las cifras de periodo dependen de la fecha del entorno: el encabezado no cambia, pero los datos sí.
