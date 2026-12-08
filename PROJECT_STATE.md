# PROJECT_STATE — Core Platform

Última actualización: 2026-12-08 (cierre del Módulo 02)
Referencia principal para reanudar el trabajo en una ventana nueva.

## 1. Estado actual

- Módulos cerrados: **00** (COMPLETADO CON OBSERVACIONES), **01** (COMPLETADO: el usuario ejecutó la suite
  en Windows 10, Python 3.13.17: 46 passed), **02** (NO COMPLETADO: implementado; pruebas pytest y de Docker
  pendientes de ejecutar en la laptop del usuario, ver `reports/MODULE_02_REPORT.txt` sección 20).
- Módulo en desarrollo: ninguno.
- **Próximo módulo: 03 — SQLAlchemy, base de datos y Alembic**, una vez validado el Módulo 02.
- Integración con GitHub (`Osnielch98/CorePlatform`, privado): NO verificada; plan en `docs/GITHUB_INTEGRATION.md`.
- Commit del Módulo 02: `git log -1` (hash en el mensaje de cierre).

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
| 01 | Configuración central y secretos | COMPLETADO (46 passed en laptop del usuario) |
| 02 | Docker, PostgreSQL y conectividad | NO COMPLETADO (pendiente de validar en laptop) |
| 03 | SQLAlchemy, base de datos y Alembic | Pendiente (siguiente tras validar M02) |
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
│   ├── app/{__init__.py, core/{__init__,config,exceptions,db_check}.py, api, models, schemas,
│   │        services, repositories, security}   # las carpetas vacías conservan .gitkeep
│   ├── migrations/  tests/{conftest,test_config,test_docker_config,test_db_connection}.py
├── docker/postgres/init/01-create-test-database.sh
├── frontend/{assets,css,js,pages}
├── docs/{PROJECT_STATE,ARCHITECTURE,SECURITY,TESTING,INSTALLATION,GITHUB_INTEGRATION}.md
├── reports/{MODULE_00_REPORT, MODULE_01_REPORT, MODULE_01_DEPENDENCIES, MODULE_02_REPORT, MODULE_02_DEPENDENCIES}.txt
├── scripts/{generate_secret_key,check_db_connection}.py
├── docker-compose.yml  .env.example  .gitignore  .gitattributes  README.md  DEPENDENCIES.md  pytest.ini
├── requirements.txt  requirements-dev.txt
```

No existen aún: `backend/app/main.py` (primer módulo con HTTP), motor/sesiones SQLAlchemy (M03).

## 6. Decisiones técnicas vigentes

`docs/ARCHITECTURE.md` sección 4 (D-001 a D-018). Contrato del Módulo 01: sección 5 —
`get_settings()`, `build_settings(env_file)`, `Settings`, `ConfigurationError`. Los módulos
siguientes añaden variables a `Settings` y a `.env.example` (una prueba exige que coincidan).

## 7. Problemas pendientes

1. Ejecutar en la laptop las pruebas del Módulo 02 (pytest + Docker, `docs/TESTING.md` D1-D10) y comunicar resultados.
2. Registrar `pip freeze` (pydantic, pydantic-settings, psycopg, pytest) en `DEPENDENCIES.md`; el rango de
   `psycopg[binary]` con Python 3.13 está sin verificar.
3. Integración con GitHub sin verificar (`docs/GITHUB_INTEGRATION.md`).
4. Imagen `postgres:16` sin fijar a versión menor/digest; sin TLS ni rol de mínimos privilegios (módulos posteriores).
5. El entorno del asistente no tiene Docker, pytest ni red: todo lo que dependa de ellos lo valida el usuario.

## 8. Resumen de continuidad

- Core Platform: monolito modular FastAPI + PostgreSQL + frontend HTML/CSS/JS.
- Hecho: M00 estructura; M01 configuración (Settings, validada por el usuario); M02 `docker-compose.yml`
  (postgres:16, 127.0.0.1, volumen, healthcheck TCP, sin credenciales), script de BD de pruebas `<POSTGRES_DB>_test`,
  `check_connection()`/`scripts/check_db_connection.py`, psycopg[binary], 15 funciones de prueba nuevas.
- Contrato M02: `app.core.db_check.check_connection(settings)`, `DatabaseConnectionError`; el motor/URL son del M03 (D-017).
- Protocolo: yo entrego ZIP+informes; el usuario ejecuta en Windows 10 lo que no puedo probar y comunica; si falla, corrijo.
- Siguiente: M03 — SQLAlchemy 2.x (motor, sesiones, Base con convenciones de nombres), Alembic, migración inicial,
  sin modelos de negocio. Reutilizar `Settings.postgres_*` y `psycopg`.
