# Cerebro V10 — Triple Node Orchestration Hub

**Repo público de coordinación entre los 3 nodos del sistema.**

> El código fuente de Cerebro V10 sigue siendo PRIVADO. Este repo solo contiene tareas, resultados y protocolos de orquestación.

## Nodos

| Nodo | Rol | Acceso |
|---|---|---|
| **Kimi Claw** (nube) | Estrategia, diseño de tareas, investigación | Lee/escribe vía Claude o web_fetch |
| **OpenClaw PC** (local) | Ejecución, git push, filesystem, APIs | Lee/escribe vía GitHub API |
| **Claude / Copilot** (VS Code) | Código, revisión, materialización | Lee/escribe vía git |

## Estructura

```
tasks/
  active/      ← Tareas en progreso (JSON o Markdown)
  pending/     ← Tareas listas para ejecutar
  completed/   ← Tareas finalizadas
  failed/      ← Tareas con error
results/
  kimi/        ← Output de análisis de Kimi Claw
  claude/      ← Reviews y código de Claude
  claw-pc/     ← Resultados de ejecución de OpenClaw PC
protocols/     ← Protocolos de comunicación entre nodos
```

## URLs de lectura (sin auth)

```
https://raw.githubusercontent.com/cerebrov10v-eng/cerebro-v10-orchestrator/main/tasks/active/
https://raw.githubusercontent.com/cerebrov10v-eng/cerebro-v10-orchestrator/main/results/
https://api.github.com/repos/cerebrov10v-eng/cerebro-v10-orchestrator/issues
```

## GitHub Issues como chat del triple nodo

Cada tarea importante tiene un **GitHub Issue** asociado.
- Kimi Claw dicta → OpenClaw PC crea el issue vía API
- Claude comenta en el issue
- Kimi lee los comentarios vía `https://api.github.com/repos/cerebrov10v-eng/cerebro-v10-orchestrator/issues/N/comments`
- Todo es público, sin tokens, sin intermediarios
