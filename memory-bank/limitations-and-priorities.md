# Limitaciones y prioridades

## Limitaciones conocidas

| ID | Limitación | Evidencia | Estado |
|---|---|---|---|
| F-03 | El encabezado muestra un año fijo que no coincide con los datos de la API | [App.tsx](../frontend/src/App.tsx#L49); [routes.py](../backend/app/routes.py#L150-L163) | Fallo verificado |
| I-02 | Dependencias del backend sin versión fijada | [requirements.txt](../backend/requirements.txt#L1-L6) | Fallo verificado |
| S-01 | CORS refleja cualquier origen con credenciales; `debugpy` escucha en `0.0.0.0:5678` y el puerto se publica | [main.py](../backend/app/main.py#L8-L13); [docker-compose.yml](../docker-compose.yml#L18-L20) | Cabeceras observadas; impacto no verificado |
| I-01 | El frontend instala con `npm install` en vez de `npm ci` | [frontend Dockerfile](../frontend/Dockerfile#L6) | No verificado |
| B-05 | Datos y tests dependen de `date.today()`; no hay forma de fijar la fecha en tests | [routes.py](../backend/app/routes.py#L96) | Parcial |
| — | Datos mock, sin base de datos ni persistencia | [routes.py](../backend/app/routes.py#L94-L104) | Diseño actual |

## Prioridades

Ordenadas por impacto visible y coste de corrección. Son propuestas, no un roadmap.

1. **F-03: periodo del encabezado derivado de `/api/metrics/facets`.** Es lo único que el usuario ve y contradice a los datos. El cambio es pequeño (frontend) y está verificado.
2. **S-01: restringir CORS por configuración y no publicar 5678 fuera de desarrollo.** Riesgo de exposición ya observado en cabeceras; hay que confirmar primero el comportamiento en navegador antes de cambiar CORS.
3. **I-02 e I-01: fijar versiones y usar `npm ci`.** Afectan a la reproducibilidad de los builds. I-01 necesita acceso al lockfile para verificarse.
4. **B-03 y X-02: cubrir con tests los filtros y la paridad de beneficio.** Son las lagunas de cobertura que más pueden romper datos entre endpoints o capas.
5. **B-05: inyectar `today` en la generación.** Permite tests deterministas de fechas; es refactorización, por lo que va después de las anteriores.
6. **F-04 y F-01: idioma de la interfaz y código muerto en `mock-data.ts`.** Bajo impacto; F-04 requiere decisión del equipo sobre el idioma.

No hay CI: no existe un directorio `.github` en el repositorio. Las validaciones dependen de ejecutarlas manualmente antes de un PR ([infrastructure.md](../.agents/rules/infrastructure.md)).
