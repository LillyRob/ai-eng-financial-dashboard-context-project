# Reglas de seguridad

Alcance: configuración de CORS y de depuración. Hallazgo de origen en [engineering-findings.md](../../docs/engineering-findings.md). Resultados de validación en [rules-validation.md](../../docs/rules-validation.md).

## S-01 Configuración de CORS y depuración

- **Estado**: hechos de configuración confirmados. Riesgo **sin confirmar** en el navegador. Validación: **observada con `curl`** (cabeceras), **impacto en el navegador no verificado**.
- **Evidencia**: [main.py](../../backend/app/main.py#L8-L13) configura `allow_origins=["*"]` y `allow_credentials=True`; [backend/Dockerfile](../../backend/Dockerfile#L12) inicia `debugpy` en `0.0.0.0:5678`; [docker-compose.yml](../../docker-compose.yml#L18-L20) publica el puerto 5678.
- **Observación**: con uvicorn local en el puerto 8000 y `Origin: https://ejemplo.com`, la respuesta incluye `access-control-allow-origin: https://ejemplo.com` y `access-control-allow-credentials: true`, tanto en la petición simple como en el preflight. El servidor refleja el origen recibido.
- **Justificación**: el puerto de depuración sin autenticación y la reflexión de cualquier origen con credenciales son una superficie de exposición si el entorno es compartido. No está demostrado que causen un fallo concreto en un navegador.
- **Instrucciones**:
  1. No cambiar la configuración de CORS sin confirmar antes el comportamiento real con `curl -H "Origin: ..."`.
  2. Si se restringen orígenes, leerlos de configuración y no codificarlos.
  3. No publicar el puerto 5678 fuera de un entorno de desarrollo.
- **Validación**: `curl -i -H "Origin: https://ejemplo.com" http://localhost:8000/health` y revisar `Access-Control-Allow-Origin` y `Access-Control-Allow-Credentials`. Ejecutado en esta sesión con resultado observado.
