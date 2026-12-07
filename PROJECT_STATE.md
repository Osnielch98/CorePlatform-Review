# PROJECT_STATE — Core Platform

Última actualización: 2026-12-07 (cierre del Módulo 01)
Referencia principal para reanudar el trabajo en una ventana nueva.

## 1. Estado actual

- Módulos cerrados: **00** (COMPLETADO CON OBSERVACIONES), **01** (NO COMPLETADO: implementado,
  pruebas pytest NO ejecutadas por falta de pydantic/pytest y de red en el entorno del asistente).
- Módulo en desarrollo: ninguno.
- **Próximo módulo: 02 — DOCKER, POSTGRESQL Y CONECTIVIDAD**, pero antes el usuario debe ejecutar
  `pytest` en su laptop (ver `reports/MODULE_01_REPORT.txt`, sección 20). Si falla algo, corregir
  el Módulo 01 primero; si pasa, el Módulo 01 pasa a COMPLETADO.
- Commit del Módulo 01: `git log -1` (hash en el mensaje de cierre).

## 2. Procedimiento de trabajo (resumen)

- Un solo módulo por ventana. Al terminar: pruebas, `reports/MODULE_XX_REPORT.txt`,
  `reports/MODULE_XX_DEPENDENCIES.txt`, `DEPENDENCIES.md`, este archivo, commit, ZIP y DETENERSE.
- El usuario abre ventana nueva y escribe «Continuamos con el próximo módulo».
- Leer: plan maestro, `CORE_PLATFORM_INSTRUCCIONES_PERMANENTES_DEPENDENCIAS_Y_ENTREGABLES.txt`,
  este archivo y el último informe. No simular pruebas; no detenerse por dependencias ausentes.

## 3. Módulos

| Módulo | Nombre | Estado |
|---|---|---|
| 00 | Inspección y estructura inicial | COMPLETADO CON OBSERVACIONES |
| 01 | Configuración central y secretos | NO COMPLETADO (pruebas pendientes de ejecutar en laptop) |
| 02 | Docker, PostgreSQL y conectividad | Pendiente (siguiente) |
| 03 | SQLAlchemy, base de datos y Alembic | Pendiente |
| 04–08 | Identidad y autenticación | Pendiente |
| 09–13 | Organizaciones, membresías y autorización | Pendiente |
| 14–17 | Aislamiento, administración, auditoría, preferencias | Pendiente |
| 18–21 | Interfaz web | Pendiente |
| 22–23 | Archivos y notificaciones | Pendiente |
| 24–25 | Integración, auditoría de seguridad, documentación final | Pendiente |

## 4. Entorno del asistente (varía entre sesiones)

- Módulo 00: Python 3.13.18; pydantic 2.13.5, pytest 9.1.1, uvicorn 0.54.0; Docker CLI sin daemon;
  PostgreSQL 16.15 local parado; pip/npm sin red.
- Módulo 01: Python 3.12.3; SIN pydantic/pydantic-settings/pytest; pip bloqueado (sin red).
- Consecuencia: las pruebas deben ejecutarse en la laptop. Docker daemon no disponible: el Módulo 02
  podrá escribir `docker-compose.yml` pero no ejecutarlo aquí.

## 5. Estructura vigente

```
core-platform/
├── backend/
│   ├── app/{__init__.py, core/{__init__,config,exceptions}.py, api, models, schemas,
│   │        services, repositories, security}   # las carpetas vacías conservan .gitkeep
│   ├── migrations/  tests/{conftest.py,test_config.py}
├── frontend/{assets,css,js,pages}
├── docs/{PROJECT_STATE,ARCHITECTURE,SECURITY,TESTING,INSTALLATION}.md
├── reports/{MODULE_00_REPORT, MODULE_01_REPORT, MODULE_01_DEPENDENCIES}.txt
├── scripts/generate_secret_key.py
├── .env.example  .gitignore  README.md  DEPENDENCIES.md  pytest.ini
├── requirements.txt  requirements-dev.txt
```

No existen aún: `docker-compose.yml` (M02), `backend/app/main.py` (primer módulo con HTTP).

## 6. Decisiones técnicas vigentes

`docs/ARCHITECTURE.md` sección 4 (D-001 a D-018). Contrato del Módulo 01: sección 5 —
`get_settings()`, `build_settings(env_file)`, `Settings`, `ConfigurationError`. Los módulos
siguientes añaden variables a `Settings` y a `.env.example` (una prueba exige que coincidan).

## 7. Problemas pendientes

1. Ejecutar `pytest` en la laptop y registrar `pip freeze` en `DEPENDENCIES.md` (pins exactos).
2. Supuestos de API de pydantic-settings por verificar (informe M01, sección 16).
3. Docker daemon no disponible en el entorno del asistente (afecta al Módulo 02).
4. Git del entorno sin identidad propia: el commit del M01 reutiliza la identidad del commit del M00.

## 8. Resumen de continuidad

- Core Platform: monolito modular FastAPI + PostgreSQL + frontend HTML/CSS/JS.
- Hecho: M00 (estructura) y M01 (configuración con pydantic-settings, validación segura, secretos
  enmascarados, reglas por entorno, 28 funciones de prueba escritas, no ejecutadas).
- Siguiente: M02 — Docker Compose para PostgreSQL (volumen, healthcheck, sin credenciales
  embebidas, no exponer a redes externas; variables `POSTGRES_*` ya existen en `Settings`).
