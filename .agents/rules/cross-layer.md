# Reglas entre capas y documentación

Alcance: cambios que afectan a backend y frontend a la vez, y a la documentación de arranque. Hallazgos de origen en [engineering-findings.md](../../docs/engineering-findings.md). Resultados de validación en [rules-validation.md](../../docs/rules-validation.md).

## X-01 Literales de dominio sincronizados

- **Estado**: confirmado. Validación: **pasa** (los cinco literales de categoría, los dos de operación y los dos de tipo de negocio aparecen en ambos archivos).
- **Evidencia**: [routes.py](../../backend/app/routes.py#L11-L14) define `OperationType`, `Category` y `BusinessType`; [financial-types.ts](../../frontend/src/lib/financial-types.ts#L1-L3) repite los mismos valores.
- **Justificación**: un valor añadido solo en un lado rompe la comunicación entre capas sin aviso.
- **Instrucciones**:
  1. Cambiar un literal de categoría, operación o tipo de negocio en ambos archivos en el mismo cambio.
  2. No añadir un valor nuevo solo en el frontend o solo en el backend.
- **Validación**: `grep` de cada valor en `routes.py` y `financial-types.ts` debe devolver una coincidencia en cada archivo.

## X-02 Fórmula de beneficio con paridad

- **Estado**: confirmado en el código (dos implementaciones). Validación: **parcial**. Paridad comprobada solo para el conjunto completo con `seed=42` (diferencia numérica de 0 tras redondeo). Rangos filtrados en `/comparison` no comprobados.
- **Evidencia**: [financial-utils.ts](../../frontend/src/lib/financial-utils.ts#L21-L33) calcula el beneficio en el cliente; [routes.py](../../backend/app/routes.py#L217-L221) define `calculate_net_value`, usado en [L319](../../backend/app/routes.py#L319) y [L327](../../backend/app/routes.py#L327).
- **Justificación**: dos implementaciones del mismo cálculo pueden devolver valores distintos. El riesgo de divergencia futura es inferido.
- **Instrucciones**:
  1. Cambiar la regla de beneficio en `calculate_net_value` y en `computeKPIs` en el mismo cambio.
  2. Añadir un caso con los mismos datos en `pytest` y en `vitest`, comparando con tolerancia (los flotantes de JavaScript no son idénticos bit a bit: `496014.6100000014` frente a `496014.61`).
- **Validación**: comparar el beneficio de `computeKPIs` con `calculate_net_value` sobre el mismo conjunto de movimientos. Ejecutado una vez con un test temporal que se eliminó tras la comprobación; no se ha añadido al repositorio.

## X-03 Documentación de arranque sincronizada

- **Estado**: confirmado. Validación: **pasa** (`VITE_API_BASE_URL` aparece en ambos READMEs).
- **Evidencia**: [README.md](../../README.md#L45-L46) y [README.es.md](../../README.es.md#L46) explican cómo configurar `VITE_API_BASE_URL`.
- **Justificación**: una de las dos versiones puede quedar desactualizada.
- **Instrucciones**:
  1. Actualizar `README.md` y `README.es.md` en el mismo cambio cuando cambie el arranque.
- **Validación**: `grep -n "VITE_API_BASE_URL" README.md README.es.md` debe devolver referencias equivalentes en ambos archivos.
