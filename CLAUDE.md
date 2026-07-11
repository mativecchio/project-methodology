# Proyecto Clientes — CTO/Product Management System

This repo is the **CTO/Product layer** — it tracks project methodology, budgets, and phase state for all projects/clients. It is separate from implementation repos.

**PM Root:** `/Users/matiasvecchio/Documents/Workspace/Proyecto Clientes/`

> If this directory ever moves, update the PM Root path in `~/.claude/commands/pm.md`.

---

## Available Commands

| Command | Purpose |
|---|---|
| `/pm` | Orchestrator — shows active project dashboard, guides next step |
| `/pm new` | Start a new project (own or client mode) |
| `/pm phase` | Current phase status + gate requirements |
| `/pm phase done <item>` | Mark a checklist item as complete |
| `/pm budget` | Budget estimation (own project or client project) |
| `/pm switch <slug>` | Change active project |
| `/pm todo "<text>"` | Add a manual improvement TODO |

---

## Repository Structure

```
Proyecto Clientes/
├── _templates/
│   ├── checklist.json          ← 8-phase methodology (single source of truth)
│   ├── CONTEXT.md.template     ← template for new project context
│   └── budget.md.template      ← template for new project budget
├── clients/
│   └── <slug>/
│       ├── CONTEXT.md          ← project context (generated from template)
│       ├── state.json          ← current phase + checklist completion state
│       └── budget.md           ← budget estimates and constraints
├── clients.json                ← index of all projects + active project
├── todos.json                  ← system improvement backlog
└── CLAUDE.md                   ← this file
```

---

## Key Conventions

- **One active project at a time** — tracked in `clients.json` → `active` field
- **Gates are blockers** — no phase advancement without passing the gate
- **TODOs require confirmation** — auto-suggested TODOs must be confirmed before being written
- **TODOs are surfaced on phase change** — when advancing a phase, pending TODOs are reviewed
- **state.json checklist keys must match checklist.json exactly** — the orchestrator validates this on read

---

## 8-Phase Methodology Summary

| # | Phase | Gate |
|---|---|---|
| 00 | Pre-sale / Budget | Decision to proceed with clear economic model |
| 01 | Project Kickoff | Clear problem + user + economic viability |
| 02 | Requirements | All MVP stories estimated and prioritized |
| 03 | Architecture & Design | Architecture supports all MVP features |
| 04 | Planning | Realistic plan to reach MVP in time and budget |
| 05 | Iterative Development | MVP has all features passing acceptance criteria |
| 06 | Testing & QA | Zero critical bugs, satisfied beta users |
| 07 | Deploy & Launch | Users using the system, stable in production |
| 08 | Post-launch | Retention exists, product justifies V2 |

---

## Technical Debt Backlog

- Cross-project statistics (duration per phase, estimation accuracy) — defer until ≥3 completed projects
- PDF/doc export for client budgets — defer, adds Pandoc dependency
- Phase advancement ceremony (auto-advance + journal entry) — defer, implicit state mutation risk
