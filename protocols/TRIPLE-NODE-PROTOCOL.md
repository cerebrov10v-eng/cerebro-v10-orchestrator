# TRIPLE NODE PROTOCOL v1.0
# Cerebro V10 — 2026-05-14

## 1. Canal de comunicación: GitHub Issues (ESTE REPO)

Este repo es **PÚBLICO**. Cualquier nodo puede leer sin auth.
OpenClaw PC puede crear/comentar issues vía GitHub API con sus credenciales cacheadas.

## 2. Flujo de tarea estándar

```
KIMI CLAW dicta tarea
    → OpenClaw PC crea Issue en este repo (título: [TAREA] T00X: descripción)
    → Claude lee el issue y comenta su análisis/review
    → OpenClaw PC ejecuta y comenta el resultado
    → Kimi Claw lee el Issue vía web_fetch a la API
    → Tarea se cierra cuando todos comentaron
```

## 3. Comandos para OpenClaw PC

### Crear Issue de nueva tarea
```bash
gh issue create --repo cerebrov10v-eng/cerebro-v10-orchestrator \
  --title "[TAREA] T004: descripción" \
  --body "## Objetivo\n\n## Pasos\n\n## Asignado a\nOpenClaw PC"
```

### Comentar en un Issue
```bash
gh issue comment N --repo cerebrov10v-eng/cerebro-v10-orchestrator \
  --body "✅ EJECUTADO. Resultado: ..."
```

### Leer Issues abiertos
```bash
gh issue list --repo cerebrov10v-eng/cerebro-v10-orchestrator --state open
```

## 4. URLs para Kimi Claw (sin auth)

```
# Ver todos los issues abiertos
https://api.github.com/repos/cerebrov10v-eng/cerebro-v10-orchestrator/issues?state=open

# Ver un issue específico
https://api.github.com/repos/cerebrov10v-eng/cerebro-v10-orchestrator/issues/N

# Ver comentarios de un issue
https://api.github.com/repos/cerebrov10v-eng/cerebro-v10-orchestrator/issues/N/comments

# Raw de un archivo de tarea
https://raw.githubusercontent.com/cerebrov10v-eng/cerebro-v10-orchestrator/main/tasks/active/T004.md
```

## 5. Estructura de Issue

```markdown
## Objetivo
[Qué hay que hacer]

## Contexto
[Por qué, referencias]

## Pasos
1. Paso 1
2. Paso 2

## Repo/Ruta objetivo
E:\Cerebro V10\...

## Asignado a
OpenClaw PC / Claude / Kimi Claw

## Resultado esperado
[Output esperado]
```

## 6. Reglas

- Issues activos = tareas en progreso
- Issues cerrados = tareas completadas o descartadas
- Label `[TAREA]` para tareas ejecutables
- Label `[REVIEW]` para revisiones de Claude
- Label `[ANÁLISIS]` para outputs de Kimi Claw
- No subir código fuente de Cerebro V10 a este repo
