# Idea — a work tracker built for AI-assisted development

Estado: idea (sin fase) · Fecha: 2026-12-03 · Origen: sesión de PadelVision

Cuando se retome: `/pm new` en modo proyecto propio, fase 00, con este archivo como entrada.

## La idea, en palabras del usuario

Algo visual para ver el avance y lo que falta, a partir de specs, slices, proyectos y personas
trabajando. Básicamente Jira, pero capaz de mostrar de manera práctica muchas tareas, historias,
épicas y bloqueantes, y pensado para el trabajo con IA: ahora se hacen muchas cosas a la vez.

## Por qué Jira no alcanza (hipótesis, sin validar)

- Supone que una persona trabaja una tarea a la vez. Con IA, una persona lleva varias sesiones en
  paralelo (un ticket por sesión, varios repos, worktrees), y el cuello de botella pasa a ser
  revisar y decidir, no escribir código.
- Hay que actualizarlo a mano. Con IA, el estado ya queda escrito en archivos mientras se trabaja.
- Muestra listas. Lo que hace falta ver es el grafo: qué bloquea a qué, entre repos y entre sesiones.

## Lo que ya existe y podría ser la fuente de datos

El flujo actual ya produce casi todo lo que un tablero así mostraría, así que el tracker podría
**leer** en lugar de pedir que se cargue:

| Dato | Dónde está hoy |
|---|---|
| Épicas / features multi-repo | `specs/NNN-feature/spec.md` (Spec Kit) |
| Slices por repo y su estado de entrega | `plan.md` → *Delivery tracking* |
| Tareas | `tasks.md` |
| Etapa de cada ticket (refine → … → mr-review) | `.claude/workflow/<ticket>/state.json` de cada repo |
| Bloqueos entre sesiones/tickets | `wf-session.sh waiting` / `waits` |
| Qué pasó y cuándo | `~/.claude/workflow/events.jsonl`, notas de `wf-daily` |
| MRs y su estado | GitHub/GitLab |
| Pendientes y prioridad | `docs/backlog/*.md` (`### ID — título`) |
| Propuestas antes del backlog | `docs/discovery/` (`/wf-discover`) |
| Fase y presupuesto del proyecto | PM System (`clients/<slug>/state.json`) |

## Preguntas para cuando se retome

- ¿Para quién? ¿Solo para mí, para equipos chicos que trabajan con IA, o como producto vendible?
- ¿Lee solo archivos y git (local), o necesita un servidor (para equipos)?
- ¿Reemplaza al tracker o se monta encima de Jira/GitHub Issues?
- ¿Cuál es la vista principal: grafo de dependencias, carriles por sesión, o tablero por etapa?
- Hay que mirar qué existe: Linear, GitHub Projects, los tableros de agentes de las herramientas de IA.

## Primer paso chico posible

Una página que lea specs, `state.json` y backlogs de PadelVision y los muestre en una sola vista.
Sirve para validar la idea antes de pensar en producto.
