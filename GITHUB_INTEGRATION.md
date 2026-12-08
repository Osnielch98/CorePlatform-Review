# Integración con el repositorio privado de GitHub (Osnielch98/CorePlatform)

Estado: **no verificado**. El asistente no tiene acceso a GitHub; este plan se ejecuta en tu laptop.
Regla: nunca usar `git push --force` ni borrar el repositorio remoto.

El ZIP de cada módulo es un repositorio Git completo (`.git` incluido). Historial esperado, de abajo arriba:
`ac1dad8` (Módulo 00) → `4b9e8cc` (Módulo 01) → commit del Módulo 02.

## Paso 1 — Mirar qué hay en GitHub (solo lectura)

```powershell
cd C:\ruta\donde\quieras
git clone https://github.com/Osnielch98/CorePlatform.git CorePlatform-github
cd CorePlatform-github
git log --oneline --all
```
(Si pide acceso, inicia sesión con tu cuenta; es un repositorio privado.)

## Paso 2 — Decidir según el resultado

| Lo que ves en GitHub | Qué hacer |
|---|---|
| Vacío (sin commits) | Caso A |
| Aparecen `ac1dad8` y/o `4b9e8cc` | Caso B |
| Otros commits / archivos distintos | Caso C: **no subir nada**; envíame la salida de `git log --oneline --all` y `git ls-files` |

**Caso A y B** — desde la carpeta del ZIP del Módulo 02 ya extraído (`core-platform`):

```powershell
cd C:\ruta\a\core-platform
git log --oneline            # debe mostrar los 3 commits
git status                   # debe decir "working tree clean"
git remote add origin https://github.com/Osnielch98/CorePlatform.git
git push -u origin main
```
Si `git push` responde "rejected" o "non-fast-forward", **detente** (es el Caso C) y envíame el mensaje.

## Paso 3 — Comprobar

En GitHub (web): deben verse los 3 commits y NO debe existir `.env`. Después, en tu copia de trabajo,
`git status` debe estar limpio y `git log --oneline` mostrar los commits.
