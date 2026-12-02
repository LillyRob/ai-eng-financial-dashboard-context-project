# Reglas de infraestructura y calidad

Alcance: Docker, dependencias y validación antes de un PR. Hallazgos de origen en [engineering-findings.md](../../docs/engineering-findings.md). Resultados de validación en [rules-validation.md](../../docs/rules-validation.md).

## I-01 Instalación reproducible del frontend en Docker

- **Estado**: confirmado en el Dockerfile. Validación: **no verificada**. El lockfile está bloqueado por la política de contenido de la organización y no se ha leído.
- **Evidencia**: [frontend/Dockerfile](../../frontend/Dockerfile#L5-L6) ejecuta `npm install` aunque existe `package-lock.json`.
- **Justificación**: `npm install` puede resolver versiones distintas de las del lockfile en cada build. Dentro de la imagen no modifica el repositorio del host, así que el argumento es la reproducibilidad, no la edición de un archivo versionado.
- **Instrucciones**:
  1. Usar `npm ci` en el Dockerfile del frontend, que instala exactamente lo que dice el lockfile.
  2. Comprobar que el build sigue funcionando tras el cambio.
- **Validación**: `docker compose build frontend` debe completarse. Pendiente: Docker no está activo en esta sesión y no se puede comprobar el lockfile.

## I-02 Versiones fijas en dependencias del backend

- **Estado**: **fallo detectado**. Ninguna dependencia tiene versión. No se ha corregido (fuera de alcance). El impacto en la reproducibilidad es inferido.
- **Evidencia**: [requirements.txt](../../backend/requirements.txt#L1-L6) lista `fastapi`, `uvicorn[standard]`, `debugpy`, `pytest`, `pytest-cov` y `httpx` sin versión.
- **Justificación**: sin versión fijada, un build posterior puede resolver otras versiones.
- **Instrucciones**:
  1. Al añadir o cambiar una dependencia, fijar su versión en `requirements.txt`.
  2. No actualizar versiones existentes sin motivo.
- **Validación**: `grep "==" backend/requirements.txt` debe devolver todas las dependencias. Hoy no devuelve ninguna: **fallo**.

## I-03 Validación antes de abrir un PR

- **Estado**: confirmado (no existe `.github`, por tanto no hay CI en el repositorio). Validación: **pasa** en la línea base de esta sesión (ver [rules-validation.md](../../docs/rules-validation.md)).
- **Evidencia**: [package.json](../../frontend/package.json#L9-L13) define `lint` (`eslint .`) y `test` (`vitest run`); [eslint.config.js](../../frontend/eslint.config.js) configura el lint.
- **Justificación**: sin CI, los errores de lint o tests solo se detectan si el autor los ejecuta.
- **Instrucciones**:
  1. Ejecutar `npm run lint`, `npm test` y `pytest` antes de abrir un PR.
  2. Indicar en el PR qué comandos se han ejecutado y cuál ha sido su resultado.
- **Validación**: los tres comandos terminan con código 0.
