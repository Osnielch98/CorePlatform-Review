# DEPENDENCIES — Inventario global de Core Platform

Fuente de verdad: este archivo documenta; `requirements.txt` (producción) y
`requirements-dev.txt` (desarrollo/pruebas, incluye el anterior) instalan.
Detalle por módulo: `reports/MODULE_XX_DEPENDENCIES.txt`.

**Estado de verificación:** los rangos son compatibles pero los pins exactos están
**pendientes de verificación** (no se pudo instalar en el entorno de desarrollo del asistente).
Tras la primera instalación en la laptop, registrar aquí el resultado de `pip freeze`.

## Requisitos del sistema

| Herramienta | Versión | Desde |
|---|---|---|
| Python | >= 3.11 | Módulo 00 |
| Git | cualquiera reciente | Módulo 00 |
| Docker Desktop (Docker Engine + Compose v2) | reciente; sin versión mínima verificada | Módulo 02 |
| PostgreSQL 16 | imagen Docker `postgres:16` (serie 16; versión menor no fijada) | Módulo 02 |

## Producción (`requirements.txt`)

| Paquete | Rango | Tipo | Módulo | Motivo |
|---|---|---|---|---|
| pydantic | >=2.13,<3.0 | directa | 01 | Validación de la configuración |
| pydantic-settings | >=2.7,<3.0 | directa | 01 | Carga de entorno/.env |
| psycopg[binary] | >=3.2,<4.0 | directa | 02 | Driver PostgreSQL (comprobación de conectividad; lo reutilizará el Módulo 03). Rango PENDIENTE DE VERIFICAR en la laptop |

## Desarrollo y pruebas (`requirements-dev.txt`)

| Paquete | Rango | Tipo | Módulo | Motivo |
|---|---|---|---|---|
| pytest | >=9.1,<10.0 | desarrollo | 01 | Suite de pruebas |

## Transitivas relevantes (resueltas por pip)

pydantic-core, annotated-types, typing-extensions, typing-inspection, python-dotenv, psycopg-binary (extra `binary`).

## Instalación

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
```

## Historial

- Módulo 00: sin dependencias.
- Módulo 01: pydantic, pydantic-settings, pytest.
- Módulo 02: psycopg[binary]; imagen Docker postgres:16.
