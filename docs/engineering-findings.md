# Hallazgos de ingeniería

Convenciones y riesgos para futuras ediciones, agrupados por categoría. Las reglas son **propuestas** y no están implementadas. Cada una se apoya en código existente y puede validarse con una tarea concreta. Contexto del producto y arquitectura en [project-overview.md](./project-overview.md); afirmaciones verificadas en [verification.md](../verification.md).

## Datos y fechas

| ID | Hallazgo | Evidencia | Riesgo | Regla propuesta |
|---|---|---|---|---|
| D-01 | `mock-data.ts` no se importa en ningún sitio y contiene movimientos de 2024, en contradicción con las fechas dinámicas del backend | [mock-data.ts](../frontend/src/lib/mock-data.ts#L5-L7); sin importaciones en `frontend/src` | Código muerto que induce a error sobre el periodo de los datos | No añadir datos estáticos en `src/lib` sin importarlos. Eliminar o documentar `mock-data.ts`. **Validar**: `grep -rn mock-data frontend/src` solo devuelve la definición |
| D-02 | Los años de los datos dependen de `date.today()` y ningún test fija la fecha | [routes.py](../backend/app/routes.py#L65-L68), [routes.py](../backend/app/routes.py#L97); sin `monkeypatch` ni `freeze` en [backend/tests](../backend/tests/test_routes.py) | Tests o documentación sobre periodos fallan al cambiar de año | Todo test o documentación sobre fechas debe fijar la fecha (por ejemplo, con `monkeypatch`) o no depender de un año concreto. **Validar**: `pytest` con dos fechas simuladas |

## Aleatoriedad y lógica de backend

| ID | Hallazgo | Evidencia | Riesgo | Regla propuesta |
|---|---|---|---|---|
| L-01 | `random.seed(seed)` modifica el RNG global del proceso | [routes.py](../backend/app/routes.py#L95-L96) | Efectos colaterales entre llamadas. Las rutas son síncronas, así que peticiones concurrentes podrían intercalarse (inferencia, no comprobada) | Usar una instancia local `random.Random(seed)` en `generate_mock_movements`. El algoritmo no cambia, así que la salida tampoco. **Validar**: un test que compruebe que `generate_mock_movements` no altera `random.random()` global |
| L-02 | Cada endpoint regenera los 360 movimientos con `seed=42` | [routes.py](../backend/app/routes.py#L255), [L264](../backend/app/routes.py#L264), [L277](../backend/app/routes.py#L277), [L295](../backend/app/routes.py#L295), [L311](../backend/app/routes.py#L311), [L350](../backend/app/routes.py#L350), [L370](../backend/app/routes.py#L370), [L386](../backend/app/routes.py#L386) | Un cambio de generación exige tocar ocho puntos; uno olvidado produce datos inconsistentes entre endpoints | Centralizar la obtención de movimientos en una función o dependencia única. **Validar**: `pytest` comprueba que `/api/metrics` y `/api/metrics/b2b` devuelven los mismos registros B2B |
| L-03 | El filtro por `business_type` se repite en cuatro endpoints | [routes.py](../backend/app/routes.py#L278-L280), [L296-L298](../backend/app/routes.py#L296-L298), [L312-L314](../backend/app/routes.py#L312-L314), [L351-L353](../backend/app/routes.py#L351-L353) | Divergencia de comportamiento al modificar solo uno | Extraer un helper de filtrado por tipo de negocio y usarlo en todos los endpoints. **Validar**: `pytest` sobre `/summary`, `/categories/top`, `/comparison` y `/alerts` con `business_type` |
| L-04 | `/comparison` acepta `end_date` anterior a `start_date` y responde 200 con ceros, sin error. Comprobado con `curl ...start_date=2026-02-01&end_date=2026-01-01` | [routes.py](../backend/app/routes.py#L305-L310), [L321-L323](../backend/app/routes.py#L321-L323) | Resultados silenciosamente incorrectos para el consumidor | Responder 422 cuando `end_date < start_date`. **Validar**: test con `TestClient` que espera 422 |

## Tipos y duplicación entre capas

| ID | Hallazgo | Evidencia | Riesgo | Regla propuesta |
|---|---|---|---|---|
| T-01 | Los literales de categoría, operación y tipo de negocio están duplicados en backend y frontend | [routes.py](../backend/app/routes.py#L11-L14), [financial-types.ts](../frontend/src/lib/financial-types.ts#L1-L3) | Un valor nuevo en un lado rompe el otro sin aviso | Al cambiar un literal, actualizar ambos archivos en el mismo cambio. **Validar**: `grep` de cada literal en ambos archivos |
| T-02 | `computeKPIs` recalcula ingresos, gastos y beneficio en el cliente, mientras el backend ya tiene `calculate_net_value` y lo usa en `/comparison` | [financial-utils.ts](../frontend/src/lib/financial-utils.ts#L21-L32), [routes.py](../backend/app/routes.py#L211-L216), [L319](../backend/app/routes.py#L319) | Dos fuentes de verdad para el mismo cálculo | Antes de cambiar las reglas de beneficio, decidir cuál es la fuente y mantener la otra en paridad. **Validar**: `npm test` (caso de `computeKPIs`) y un test de `pytest` sobre `calculate_net_value` con los mismos datos |

## Tests y calidad

| ID | Hallazgo | Evidencia | Riesgo | Regla propuesta |
|---|---|---|---|---|
| Q-01 | Tests de frontend colocados junto al módulo, con `describe`/`it` | [financial-utils.test.ts](../frontend/src/lib/financial-utils.test.ts#L35-L36) | Tests nuevos fuera de esa convención quedan fuera del patrón | Crear tests de frontend como `*.test.ts` junto al módulo, con `describe`/`it`. **Validar**: `npm test` los detecta |
| Q-02 | No hay CI (`.github` no existe) y el lint está configurado pero no forma parte de ningún flujo automático | [package.json](../frontend/package.json#L9-L13), [eslint.config.js](../frontend/eslint.config.js) | Errores de lint o tests pueden llegar a la rama principal | Ejecutar `npm run lint`, `npm test` y `pytest` antes de abrir un PR. **Validar**: los tres comandos terminan con código 0 |

## Docker y dependencias

| ID | Hallazgo | Evidencia | Riesgo | Regla propuesta |
|---|---|---|---|---|
| K-01 | El frontend instala dependencias con `npm install` aunque existe `package-lock.json` | [frontend/Dockerfile](../frontend/Dockerfile#L5-L6) | El build puede modificar el lockfile y producir versiones distintas | Usar `npm ci` en el Dockerfile. **Validar**: `docker compose build frontend` no altera `package-lock.json` |
| K-02 | Las dependencias del backend no tienen versiones fijas | [requirements.txt](../backend/requirements.txt#L1-L6) | Builds no reproducibles en el tiempo | Fijar versiones al añadir o cambiar dependencias. **Validar**: `pip install -r requirements.txt` en un entorno limpio |

## Seguridad

| ID | Hallazgo | Evidencia | Riesgo | Regla propuesta |
|---|---|---|---|---|
| S-01 | CORS con `allow_origins=["*"]` y `allow_credentials=True`; `debugpy` escucha en `0.0.0.0:5678` sin autenticación | [main.py](../backend/app/main.py#L8-L12), [backend/Dockerfile](../backend/Dockerfile#L12), [docker-compose.yml](../docker-compose.yml#L18-L20) | Exposición en entornos compartidos. La combinación CORS es un riesgo a validar, no comprobado | Restringir orígenes por configuración y no exponer el puerto de depuración fuera de desarrollo. **Validar**: revisar cabeceras con `curl -H "Origin: ..."` |

## Documentación y textos de interfaz

| ID | Hallazgo | Evidencia | Riesgo | Regla propuesta |
|---|---|---|---|---|
| U-01 | El texto del periodo está hardcodeado en dos sitios con formatos distintos (guion y guion largo). El valor por defecto de `DashboardHeader` no se usa porque `App` siempre pasa `period` | [App.tsx](../frontend/src/App.tsx#L49), [dashboard-header.tsx](../frontend/src/components/dashboard/dashboard-header.tsx#L7) | El texto no refleja los datos y cualquier cambio exige editar dos sitios | Derivar el periodo de `min_date` y `max_date` de `/api/metrics/facets` ([routes.py](../backend/app/routes.py#L150-L158)). **Validar**: el encabezado coincide con `facets` |
| U-02 | Las instrucciones de arranque están duplicadas en inglés y español | [README.md](../README.md#L45-L46), [README.es.md](../README.es.md#L46) | Una de las dos versiones queda desactualizada | Actualizar `README.md` y `README.es.md` en el mismo cambio. **Validar**: `grep -n "VITE_API_BASE_URL"` devuelve la misma referencia en ambos |
| U-03 | Textos de interfaz mezclados: etiquetas en inglés y el mensaje de error en español | [kpi-row.tsx](../frontend/src/components/dashboard/kpi-row.tsx#L15), [App.tsx](../frontend/src/App.tsx#L36) | Inconsistencia visible para el usuario | Elegir un idioma para la interfaz y aplicarlo a todos los textos. **Validar**: revisión visual del dashboard |

## Notas

- Hallazgos descartados: genéricos (estilo, nombres de variables, cobertura en general) y una hipótesis de cobertura de endpoints, porque [test_routes.py](../backend/tests/test_routes.py#L12-L173) prueba todos los endpoints.
- Pendientes de comprobar: L-01 (concurrencia real) y S-01 (cabeceras CORS con credenciales). Ninguno está confirmado.
