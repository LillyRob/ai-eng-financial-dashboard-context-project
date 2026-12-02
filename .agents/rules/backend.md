# Reglas de backend

Alcance: [backend/app](../../backend/app/) y [backend/tests](../../backend/tests/). Hallazgos de origen en [engineering-findings.md](../../docs/engineering-findings.md).

## B-01 Generador con instancia local de RNG

- **Estado**: hecho confirmado en el código; el riesgo de concurrencia es **sin confirmar**.
- **Evidencia**: en HEAD, `generate_mock_movements` llamaba a `random.seed(seed)` sobre el RNG global y `_build_movement` usaba `random.random()`. Tras la validación, [routes.py L95](../../backend/app/routes.py#L95) crea `rng = random.Random(seed)` y [routes.py L71](../../backend/app/routes.py#L71) recibe `rng`.
- **Justificación**: el estado global del módulo `random` se comparte entre llamadas del proceso. Una instancia local evita efectos colaterales. Con la misma semilla, `random.Random(seed)` produce la misma secuencia que `random.seed(seed)`, por lo que los datos no cambian.
- **Instrucciones**:
  1. En `generate_mock_movements`, crear `rng = random.Random(seed)` cuando haya semilla.
  2. Pasar `rng` a las funciones auxiliares que generan movimientos en lugar de llamar a `random.random()`.
  3. No cambiar el orden ni el número de llamadas al RNG.
- **Validación**: [test_routes.py L53](../../backend/tests/test_routes.py#L53) comprueba que la secuencia global no cambia. La salida coincide con la de HEAD (360 movimientos idénticos). Detalle en [rules-validation.md](../../docs/rules-validation.md).

## B-02 Única fuente de movimientos

- **Estado**: confirmado.
- **Evidencia**: en HEAD, ocho endpoints llamaban a `generate_mock_movements(seed=42)`. Tras la validación, la única llamada está en [load_movements](../../backend/app/routes.py#L106-L110), usada por los endpoints en [L261](../../backend/app/routes.py#L261), [L270](../../backend/app/routes.py#L270), [L283](../../backend/app/routes.py#L283), [L298](../../backend/app/routes.py#L298), [L314](../../backend/app/routes.py#L314), [L350](../../backend/app/routes.py#L350), [L366](../../backend/app/routes.py#L366) y [L380](../../backend/app/routes.py#L380).
- **Justificación**: cada endpoint regenera el conjunto. Un cambio parcial produce datos distintos entre endpoints.
- **Instrucciones**:
  1. Añadir una función o dependencia única que devuelva los movimientos generados.
  2. Usarla en todos los endpoints de `routes.py`. No llamar a `generate_mock_movements` directamente desde los endpoints.
- **Validación**: [test_routes.py L63](../../backend/tests/test_routes.py#L63) compara `/api/metrics/b2b` con el filtro B2B de `/api/metrics`. Pasa.

## B-03 Filtro de tipo de negocio compartido

- **Estado**: confirmado.
- **Evidencia**: en HEAD, cuatro bloques repetían el mismo filtro. Tras la validación, el filtro está solo en [load_movements](../../backend/app/routes.py#L106-L110).
- **Justificación**: un cambio en uno de los filtros no se propaga a los demás.
- **Instrucciones**:
  1. Crear un helper que filtre movimientos por `business_type`.
  2. Sustituir las cuatro repeticiones por una llamada al helper.
- **Validación**: parcial. La suite existente cubre `business_type` en [test_routes.py L163](../../backend/tests/test_routes.py#L163) (`/summary`) y pasa. `/categories/top`, `/comparison` y `/alerts` no tienen un test específico de `business_type`; ese punto no está verificado.

## B-04 Rechazar rangos de fechas invertidos

- **Estado**: confirmado con `curl` en fases anteriores (HTTP 200 con ceros para `start_date=2026-02-01&end_date=2026-01-01`).
- **Evidencia**: en HEAD, `/comparison` no validaba el rango. Tras la validación, [routes.py L311-L313](../../backend/app/routes.py#L311-L313) responde 422.
- **Justificación**: el endpoint devuelve resultados falsos sin error.
- **Instrucciones**:
  1. En `/api/metrics/comparison`, si `end_date < start_date`, lanzar `HTTPException` con código 422.
  2. No cambiar el comportamiento con rangos válidos.
- **Validación**: [test_routes.py L73](../../backend/tests/test_routes.py#L73) espera 422 para fechas invertidas. El caso válido (200) lo cubre [test_routes.py L187](../../backend/tests/test_routes.py#L187).

## B-05 Tests de fechas con fecha fijada

- **Estado**: confirmado (no hay `monkeypatch` ni `freeze` en los tests).
- **Evidencia**: [routes.py L96](../../backend/app/routes.py#L96) llama a `date.today()`; [routes.py L65-L68](../../backend/app/routes.py#L65-L68) recibe `today` como parámetro. El test de comparación usa fechas fijas de 2025 en [test_routes.py L187-L201](../../backend/tests/test_routes.py#L187-L201). El test de [test_routes.py L37-L50](../../backend/tests/test_routes.py#L37-L50) usa una fecha obtenida de la respuesta, no fija.
- **Justificación**: los años de los datos cambian con la fecha del sistema, así que los tests que dependen de un año concreto pueden fallar.
- **Instrucciones**:
  1. Cualquier test que dependa de la fecha debe pasar la fecha explícitamente (por ejemplo, un parámetro `today` en `generate_mock_movements`) en lugar de parchear `date`.
  2. Si un test no necesita un año concreto, usar fechas relativas.
- **Validación**: parcial. Con `routes.date` simulado, los años cambian como se esperaba (2025-06-01 → 2024-2025; 2026-06-01 → 2025-2026). Parchear `routes.date` con `monkeypatch` hace fallar la creación de endpoints en FastAPI, así que la fecha simulada no puede inyectarse así en `pytest`. Ver [rules-validation.md](../../docs/rules-validation.md).
