# Project Methodology — CTO/Product Management System

The **CTO/Product layer** for managing software projects across multiple clients and own products. It tracks methodology, budgets, and phase state — separate from the actual implementation repos.

Driven through `/pm` slash commands in Claude Code.

## What it does

- Runs every project through a consistent **8-phase methodology**, each phase gated by explicit exit criteria.
- Keeps **one active project** at a time with its phase progress in `state.json`.
- Estimates **budgets** in two modes: own-project (bootstrap constraints) or client-project (hours, margin, risk).
- Maintains a **system improvement backlog** (`todos.json`).

## Commands

| Command | Purpose |
|---|---|
| `/pm` | Orchestrator — active project dashboard, guides next step |
| `/pm new` | Create a new project (own or client mode) |
| `/pm phase` | Current phase status + gate requirements |
| `/pm phase done <item>` | Mark a checklist item as complete |
| `/pm budget` | Budget estimation |
| `/pm switch <slug>` | Change active project |
| `/pm todo "<text>"` | Add a manual improvement TODO |

## Structure

```
.
├── _templates/              Templates for new projects
│   ├── checklist.json       8-phase methodology (single source of truth)
│   ├── CONTEXT.md.template
│   └── budget.md.template
├── clients/
│   └── <slug>/
│       ├── CONTEXT.md       Project context
│       ├── state.json       Current phase + checklist state
│       └── budget.md        Budget estimates and constraints
├── clients.json             Index of all projects + active project
├── todos.json               System improvement backlog
└── CLAUDE.md                Instructions for Claude Code
```

## The 8 phases

| # | Phase | Gate |
|---|---|---|
| 00 | Pre-sale / Budget | Decision to proceed with a clear economic model |
| 01 | Project Kickoff | Clear problem + user + economic viability |
| 02 | Requirements | All MVP stories estimated and prioritized |
| 03 | Architecture & Design | Architecture supports all MVP features |
| 04 | Planning | Realistic plan to reach MVP in time and budget |
| 05 | Iterative Development | MVP features passing acceptance criteria |
| 06 | Testing & QA | Zero critical bugs, satisfied beta users |
| 07 | Deploy & Launch | Users on the system, stable in production |
| 08 | Post-launch | Retention exists, product justifies V2 |

## Conventions

- Gates are **blockers** — no phase advancement without passing the gate.
- Auto-suggested TODOs require **confirmation** before being written.
- `state.json` checklist keys must match `checklist.json` exactly.
