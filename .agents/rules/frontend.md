# Reglas de frontend

Alcance: [frontend/src](../../frontend/src/). Hallazgos de origen en [engineering-findings.md](../../docs/engineering-findings.md). Resultados de validación en [rules-validation.md](../../docs/rules-validation.md).

## F-01 Sin datos estáticos sin uso

- **Estado**: confirmado. Validación: **pasa** (`grep` sin importaciones de `mock-data` en `frontend/src`). La definición sigue existiendo.
- **Evidencia**: [mock-data.ts](../../frontend/src/lib/mock-data.ts#L5-L7) contiene movimientos de 2024 sin uso.
- **Justificación**: datos de 2024 sin uso inducen a error sobre el periodo que muestra la aplicación.
- **Instrucciones**:
  1. No añadir datos de ejemplo en `frontend/src/lib` sin importarlos desde el código que los usa.
  2. Si se necesitan datos de prueba, colocarlos junto al test que los usa.
- **Validación**: `grep -rn mock-data frontend/src` solo debe devolver la definición o ninguna coincidencia tras la limpieza.

## F-02 Tests de frontend junto al módulo

- **Estado**: convención observada, no impuesta técnicamente. Validación: **parcial**. No se ha creado un test nuevo para comprobar la regla.
- **Evidencia**: [financial-utils.test.ts](../../frontend/src/lib/financial-utils.test.ts#L35-L36) usa `describe`/`it` junto a `financial-utils.ts`. La configuración de Vitest no restringe la ubicación de los tests.
- **Justificación**: mantener un único patrón facilita encontrar los tests.
- **Instrucciones**:
  1. Crear tests como `*.test.ts` o `*.test.tsx` junto al módulo que prueban.
  2. Usar `describe` y `it` de `vitest`.
- **Validación**: `npm test` (`vitest run`) ejecuta el test colocado. Detectar un test nuevo requiere crearlo, lo que no se ha hecho.

## F-03 Periodo derivado de los datos

- **Estado**: **fallo detectado**. El encabezado es fijo y no coincide con los datos de la API. No se ha corregido en esta fase (fuera de alcance).
- **Evidencia**: [App.tsx](../../frontend/src/App.tsx#L49) pasa `period="2024 - Full Year"` fijo. El valor por defecto de [dashboard-header.tsx](../../frontend/src/components/dashboard/dashboard-header.tsx#L7) usa otro formato y no se utiliza desde `App`. `/api/metrics/facets` calcula `min_date` y `max_date` en [routes.py](../../backend/app/routes.py#L150-L163).
- **Justificación**: el encabezado muestra un año que no coincide con los datos devueltos por la API. Verificado manualmente y con `TestClient`: el encabezado dice 2024 y los datos caen en otro periodo que depende de `date.today()`.
- **Instrucciones**:
  1. Obtener el periodo de `min_date` y `max_date` de `/api/metrics/facets`.
  2. Pasar ese periodo a `DashboardHeader` y eliminar el texto fijo de `App.tsx`.
- **Validación**: el texto del encabezado debe coincidir con `min_date` y `max_date` de la respuesta de `facets`. Hoy no coincide: **fallo**.

## F-04 Idioma único de la interfaz

- **Estado**: confirmado en el código; el idioma deseado no está definido por el proyecto. Validación: **no verificada visualmente** (no se ha hecho revisión visual en esta fase).
- **Evidencia**: [kpi-row.tsx](../../frontend/src/components/dashboard/kpi-row.tsx#L15) muestra "Total Income" y [kpi-row.tsx](../../frontend/src/components/dashboard/kpi-row.tsx#L23) "Total Outcome"; [App.tsx](../../frontend/src/App.tsx#L37) muestra un mensaje de error en español.
- **Justificación**: textos en dos idiomas en la misma pantalla son inconsistentes.
- **Instrucciones**:
  1. Confirmar con el equipo el idioma de la interfaz antes de cambiar textos.
  2. Aplicar ese idioma a todas las etiquetas y mensajes en el mismo cambio.
- **Validación**: revisión visual del dashboard y búsqueda de textos en el otro idioma. Pendiente.
