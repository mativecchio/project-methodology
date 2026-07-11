# Brainstorm — Project Management System (CTO/Product Layer)

**Date:** 2026-06-25  
**Status:** Converged — ready for implementation

---

## Problem

Managing a structured 8-phase software methodology across multiple projects is hard without a guide. Budgeting (own projects vs client projects) and generating good implementation contexts are also pain points. The CTO/Product layer should be separate from implementation repos.

---

## Solution

A reusable project management system that lives in `Proyecto Clientes/` as the CTO/Product repo. It guides the user step-by-step through the 8-phase methodology, handles budgeting, and generates `CONTEXT.md` + initial structure for implementation repos.

---

## Structure

```
Proyecto Clientes/
├── _templates/
│   ├── CONTEXT.md.template
│   ├── checklist.json          ← 8-phase methodology in JSON
│   └── budget.md.template
├── clients/
│   ├── gps-tracking-moto/      ← first instance
│   │   ├── CONTEXT.md
│   │   ├── state.json          ← current phase + checklist state
│   │   └── budget.md
│   └── <other-client>/
├── clients.json                ← index of all projects + active project
├── todos.json                  ← system improvement backlog
└── CLAUDE.md                   ← Claude Code instructions
```

Implementation repos live separately:
```
~/Workspace/gps-tracking-moto/  ← separate implementation repo
```

---

## Skills (Claude Code interface)

| Command | Purpose |
|---|---|
| `/pm` | Orchestrator — detects active client, reads state, guides next step |
| `/pm new` | Start a new project (own or client mode) |
| `/pm phase` | Current phase status + what's needed to pass the gate |
| `/pm budget` | Budget estimation (own project or client project mode) |
| `/pm switch <client>` | Change active project |
| `/pm todo` | Add a manual improvement TODO to the system |

---

## Orchestrator behavior (`/pm`)

1. Detects active client from `clients.json`
2. Reads `state.json` → tells you exactly what to do next
3. End of session: surfaces the most relevant TODOs based on what was done

---

## TODO system

- **Manual:** user adds via `/pm todo "description"`
- **Auto-generated:** orchestrator creates them during session based on gaps/decisions
- **Suggested:** at session close, system prioritizes and presents the most important ones

---

## Budget modes

- **Own project:** bootstrap constraints (time, personal cost, runway)
- **Client project:** hours, margin, risk, deliverables

---

## Open questions / TODOs

- [ ] Define what data to capture for cross-project statistics (duration per phase, estimation accuracy, real vs estimated cost)
- [ ] Decide if client budget needs PDF/doc export
- [ ] Design statistics dashboard (when N projects exist)

---

## First instance

`gps-tracking-moto` — B2C GPS tracking app for motorcycles in Argentina. Currently in Phase 01 (Project Kickoff). See existing `CONTEXT.md` in the project folder.
