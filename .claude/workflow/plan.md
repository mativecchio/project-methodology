# Implementation Plan — PM System (CTO/Product Layer)

## Sister feature reference

`~/.claude/commands/wf.md` + all `wf-*.md` files in the same directory.

The `/wf` system is the closest analogue: an orchestrator command (`wf.md`) that reads project state (`.claude/workflow/state.json`) and dispatches to subcommands (`wf-refine.md`, `wf-analyze.md`, etc.), all living as flat `.md` files in `~/.claude/commands/`. Each file has a YAML frontmatter (`description`, `allowed-tools`) and plain-language instructions that Claude Code interprets at runtime.

Skills in `~/.claude/skills/` follow a different pattern (SKILL.md inside a named folder, invoked via the Skill tool). The `/wf` commands bypass that mechanism and live directly in `commands/`. The `/pm` system should follow the same pattern — commands in `~/.claude/commands/`, not skills.

---

## Technical solution

### Core decisions

1. **Commands live in `~/.claude/commands/`** as `pm.md`, `pm-new.md`, `pm-phase.md`, `pm-budget.md`, `pm-switch.md`, `pm-todo.md`. Same pattern as `/wf`. No Skill tool needed — Claude Code discovers `.md` files in `commands/` and makes them available as slash commands.

2. **Project root is fixed**: `/Users/matiasvecchio/Documents/Workspace/Proyecto Clientes/`. The orchestrator (`pm.md`) hardcodes this path so it always knows where to read `clients.json`, `todos.json`, and the `clients/` tree — regardless of which implementation repo the user is currently in.

3. **Active client detection**: `clients.json` holds an `active` field. The orchestrator reads it first on every invocation. No environment variables, no git detection needed.

4. **State per client**: `clients/<slug>/state.json` tracks phase number, checklist completion booleans, and timestamps. The 8-phase checklist definition lives once in `_templates/checklist.json` and is referenced (not copied) per client.

5. **TODO surfacing**: `todos.json` stores all TODOs with `source` (manual | auto), `priority` (high | medium | low), `created_at`, and `resolved` flag. The orchestrator appends auto-TODOs during session and surfaces the top unresolved ones at session close.

6. **No external dependencies**: Pure Markdown + JSON. All logic in Claude Code skill prose instructions.

---

## Files to create/modify

| File | Change | Reason |
|---|---|---|
| `~/.claude/commands/pm.md` | CREATE | Orchestrator — reads state, detects active client, guides next action, surfaces TODOs at close |
| `~/.claude/commands/pm-new.md` | CREATE | Wizard to create a new project instance (asks questions, generates CONTEXT.md + state.json + budget.md) |
| `~/.claude/commands/pm-phase.md` | CREATE | Shows current phase status and gate requirements |
| `~/.claude/commands/pm-budget.md` | CREATE | Budget estimation in own-project or client-project mode |
| `~/.claude/commands/pm-switch.md` | CREATE | Changes `clients.json` active field to the named client slug |
| `~/.claude/commands/pm-todo.md` | CREATE | Appends a manual TODO to `todos.json` |
| `Proyecto Clientes/_templates/checklist.json` | CREATE | 8-phase methodology definition (single source of truth) |
| `Proyecto Clientes/_templates/CONTEXT.md.template` | CREATE | Template for new project CONTEXT.md |
| `Proyecto Clientes/_templates/budget.md.template` | CREATE | Template for new project budget.md |
| `Proyecto Clientes/clients.json` | CREATE | Index of all clients + active field |
| `Proyecto Clientes/todos.json` | CREATE | System improvement backlog |
| `Proyecto Clientes/CLAUDE.md` | CREATE | Claude Code instructions for the project repo |
| `Proyecto Clientes/clients/gps-tracking-moto/CONTEXT.md` | CREATE | First client — migrate existing content |
| `Proyecto Clientes/clients/gps-tracking-moto/state.json` | CREATE | Phase 01 in-progress state |
| `Proyecto Clientes/clients/gps-tracking-moto/budget.md` | CREATE | Budget file (initially from template, skeleton) |

---

## Data schemas

### `clients.json`
```json
{
  "active": "gps-tracking-moto",
  "clients": [
    {
      "slug": "gps-tracking-moto",
      "name": "App GPS para Motos Argentina",
      "type": "own",
      "created_at": "2026-06-25T00:00:00Z",
      "path": "clients/gps-tracking-moto"
    }
  ]
}
```

`type` is `"own"` (bootstrap/solo) or `"client"` (paid engagement). Drives budget mode.

---

### `clients/<slug>/state.json`
```json
{
  "slug": "gps-tracking-moto",
  "current_phase": 1,
  "phases": {
    "0": { "status": "done", "completed_at": "2026-06-25T00:00:00Z", "gate_passed": true },
    "1": { "status": "in_progress", "started_at": "2026-06-25T00:00:00Z", "gate_passed": false, "checklist": {
      "vision_doc": false,
      "stakeholders_doc": false,
      "feasibility_doc": false,
      "constraints_doc": false,
      "risk_register": false,
      "kickoff_okrs_event": false
    }},
    "2": { "status": "pending" },
    "3": { "status": "pending" },
    "4": { "status": "pending" },
    "5": { "status": "pending" },
    "6": { "status": "pending" },
    "7": { "status": "pending" },
    "8": { "status": "pending" }
  },
  "updated_at": "2026-06-25T00:00:00Z"
}
```

---

### `todos.json`
```json
{
  "todos": [
    {
      "id": "todo-001",
      "description": "Define cross-project statistics schema (duration per phase, estimation accuracy)",
      "source": "manual",
      "priority": "medium",
      "project": null,
      "created_at": "2026-06-25T00:00:00Z",
      "resolved": false
    }
  ]
}
```

`project` is `null` for system-level TODOs, or a client slug for project-specific ones. `source` is `manual` (from `/pm todo`) or `auto` (generated by orchestrator during session).

---

### `_templates/checklist.json`
```json
{
  "phases": [
    {
      "id": 0,
      "name": "Pre-sale / Budget",
      "docs": [],
      "events": [],
      "gate": "Decision to proceed with clear economic model"
    },
    {
      "id": 1,
      "name": "Project Kickoff",
      "docs": ["vision", "stakeholders", "feasibility", "constraints", "risk_register"],
      "events": ["kickoff_okrs"],
      "gate": "Clear problem + user + economic viability confirmed"
    },
    {
      "id": 2,
      "name": "Requirements",
      "docs": ["user_stories", "user_flows", "non_functional_reqs", "moscow_matrix", "dod"],
      "events": ["story_refinement_workshop"],
      "gate": "All MVP stories estimated and prioritized"
    },
    {
      "id": 3,
      "name": "Architecture & Design",
      "docs": ["architecture_diagram", "erd", "api_contracts", "wireframes", "adrs", "security_plan"],
      "events": ["architecture_review"],
      "gate": "Architecture supports all MVP features without blocking tech debt"
    },
    {
      "id": 4,
      "name": "Planning",
      "docs": ["mvp_roadmap", "prioritized_backlog", "effort_estimation", "operational_cost_estimation", "sprint_plan"],
      "events": [],
      "gate": "Realistic plan to reach MVP in time and budget"
    },
    {
      "id": 5,
      "name": "Iterative Development",
      "docs": ["sprint_backlog", "changelog", "adrs", "test_cases"],
      "events": ["daily_check", "sprint_review", "retrospective", "self_review_checklist"],
      "gate": "MVP has all agreed features passing acceptance criteria"
    },
    {
      "id": 6,
      "name": "Testing & QA",
      "docs": ["test_plan", "bug_register", "performance_report", "security_checklist_owasp"],
      "events": ["beta_testing", "field_testing_hardware", "load_test"],
      "gate": "Zero critical bugs, acceptable performance, satisfied beta users"
    },
    {
      "id": 7,
      "name": "Deploy & Launch",
      "docs": ["deploy_runbook", "rollback_plan", "user_onboarding_guide", "pricing_doc", "l1_support_playbook", "privacy_policy_tos"],
      "events": ["production_deploy", "48h_post_launch_review"],
      "gate": "Users using the system, stable in production"
    },
    {
      "id": 8,
      "name": "Post-launch",
      "docs": ["product_metrics", "v2_roadmap", "operations_runbook", "scalability_plan"],
      "events": ["monthly_metrics_review", "user_interviews"],
      "gate": "Retention exists, product justifies continuing to V2"
    }
  ]
}
```

---

## Skill architecture

### `/pm` — Orchestrator (`pm.md`)

**Allowed tools:** Read, Write, Glob

**Flow:**
1. Read `/Users/matiasvecchio/Documents/Workspace/Proyecto Clientes/clients.json` → get `active` slug.
2. Read `clients/<active>/state.json` → get `current_phase`.
3. Read `_templates/checklist.json` → get phase definition for `current_phase`.
4. Compute: which checklist items are done vs pending.
5. Display dashboard:
   ```
   Project: <name> (<type>)
   Phase <N>: <phase name> [status]
   
   Done:    ✅ vision_doc, ✅ stakeholders_doc
   Pending: ⬜ feasibility_doc, ⬜ constraints_doc, ⬜ risk_register, ⬜ kickoff_okrs
   
   Gate: <gate description>
   Next action: [most important pending item]
   ```
6. Check `$ARGUMENTS`:
   - `new` → execute `pm-new.md` logic
   - `phase` → execute `pm-phase.md` logic
   - `budget` → execute `pm-budget.md` logic
   - `switch <slug>` → execute `pm-switch.md` logic
   - `todo "<text>"` → execute `pm-todo.md` logic
   - empty → show dashboard, then offer: "What do you want to work on?" with numbered options.
7. End-of-session: when user says "done", "bye", "saliendo", "cerramos" — read `todos.json`, filter `resolved: false`, sort by priority, show top 3.

**Auto-TODO generation:** During session, if the orchestrator detects a gap (e.g., user mentions something not in the current phase checklist, or asks about a future phase) → append an auto TODO to `todos.json`.

---

### `/pm new` — New project wizard (`pm-new.md`)

**Allowed tools:** Read, Write

**Flow:**
1. Ask questions ONE AT A TIME:
   - Project name?
   - Own project or client project? (drives budget mode + type field)
   - If client: client name, engagement type (fixed price / time & materials / retainer)?
   - Tech stack?
   - Starting phase? (default: 00 Pre-sale)
   - Brief description of the problem being solved?
2. Generate slug from name (lowercase, hyphens).
3. Create `clients/<slug>/` directory structure.
4. Write `CONTEXT.md` from `_templates/CONTEXT.md.template` with answers filled in.
5. Write `state.json` with all phases set to pending except the starting phase (in_progress), with empty checklist.
6. Write `budget.md` from `_templates/budget.md.template`.
7. Update `clients.json`: add new client entry, set `active` to new slug.
8. Confirm: "Project <name> created. Active project is now <slug>."

---

### `/pm phase` — Phase status (`pm-phase.md`)

**Allowed tools:** Read

**Flow:**
1. Read `clients.json` → active slug.
2. Read `clients/<active>/state.json` → current phase + checklist state.
3. Read `_templates/checklist.json` → phase definition.
4. Display:
   - Phase name and number
   - All required docs with ✅/⬜ status
   - All required events with ✅/⬜ status
   - Gate description
   - Gate status: OPEN or BLOCKED (with what's missing)
5. If gate is open: "You can advance to Phase N+1. Run `/pm` to update state."

**Checklist update:** If `$ARGUMENTS` contains `done <item>` (e.g., `/pm phase done vision_doc`), update that item to `true` in `state.json` and re-display the checklist.

---

### `/pm budget` — Budget estimation (`pm-budget.md`)

**Allowed tools:** Read, Write

**Flow:**
1. Read `clients.json` → active client `type` (`own` or `client`).
2. Read `clients/<active>/budget.md` → existing budget if any.

**Own project mode:**
- Ask: runway available? monthly personal cost? hours/week available?
- Estimate time to MVP based on current phase and scope from CONTEXT.md.
- Compute: months needed × monthly cost = total investment.
- Output: updated `budget.md` with constraints, estimated timeline, and go/no-go recommendation.

**Client project mode:**
- Ask: estimated hours? hourly rate or fixed price? contingency %? payment milestones?
- Compute: total fee, margin, breakeven.
- Output: updated `budget.md` with fee structure, milestones, and risk flag if margin < 20%.

---

### `/pm switch <client>` — Switch active project (`pm-switch.md`)

**Allowed tools:** Read, Write

**Flow:**
1. Read `$ARGUMENTS` → target slug.
2. Read `clients.json` → verify slug exists in `clients` array.
3. If not found: list available slugs and ask to confirm or create new.
4. Update `clients.json` `active` field to target slug.
5. Read `clients/<slug>/state.json` → display quick summary of the project being switched to.
6. Confirm: "Switched to <name>. Currently in Phase <N>."

---

### `/pm todo` — Add TODO (`pm-todo.md`)

**Allowed tools:** Read, Write

**Flow:**
1. Read `$ARGUMENTS` → todo description text.
2. If empty: ask "What's the TODO?"
3. Ask: priority? (high / medium / low, default medium)
4. Ask: is this project-specific or system-wide? (default: current active project)
5. Generate ID (`todo-NNN`, auto-incremented from max existing ID).
6. Append to `todos.json`.
7. Confirm: "TODO added: <description> [priority]"

---

## Implementation order

1. **Create `_templates/checklist.json`** — single source of truth, needed by most commands.
2. **Create `_templates/CONTEXT.md.template`** — needed by `pm-new`.
3. **Create `_templates/budget.md.template`** — needed by `pm-new`.
4. **Create `clients.json`** — index with gps-tracking-moto as first entry + active.
5. **Create `todos.json`** — empty array, ready to receive entries.
6. **Create `clients/gps-tracking-moto/CONTEXT.md`** — migrate existing content + enrich with template fields.
7. **Create `clients/gps-tracking-moto/state.json`** — Phase 00 done, Phase 01 in_progress, all checklist items false (unknown state).
8. **Create `clients/gps-tracking-moto/budget.md`** — skeleton from template, TBD sections.
9. **Create `CLAUDE.md`** — register `/pm` commands, describe repo purpose, hardcode PM root path.
10. **Create `~/.claude/commands/pm.md`** — orchestrator with full flow.
11. **Create `~/.claude/commands/pm-new.md`** — new project wizard.
12. **Create `~/.claude/commands/pm-phase.md`** — phase status + checklist update.
13. **Create `~/.claude/commands/pm-budget.md`** — budget in two modes.
14. **Create `~/.claude/commands/pm-switch.md`** — switch active project.
15. **Create `~/.claude/commands/pm-todo.md`** — add TODO.
16. **Register `/pm` in global `~/.claude/CLAUDE.md`** — add entry alongside `/graphify`.

---

## Risks and considerations

- **Hardcoded PM root path**: The orchestrator hardcodes `/Users/matiasvecchio/Documents/Workspace/Proyecto Clientes/` as the PM root. This is intentional — the PM system is a singleton for this user, not a per-repo tool. If the directory ever moves, only `pm.md` needs updating.

- **Auto-TODO vs noise**: Auto-generated TODOs during session could become noise if the orchestrator is too aggressive. Mitigation: only generate auto-TODOs when the user explicitly raises something outside the current scope (not for every gap detected). Priority defaults to `low` for auto-generated.

- **Session-end detection**: Claude Code has no session lifecycle hook. "Session close" surfacing of TODOs depends on the user explicitly saying words like "done", "cerramos", or the orchestrator detecting a natural conversation end. Consider adding "show TODOs" as a regular option in the dashboard instead of relying on end-of-session detection.

- **Checklist item naming**: The `state.json` checklist uses snake_case keys that must match exactly the `docs` and `events` arrays in `checklist.json`. Any mismatch silently loses state. Mitigation: the orchestrator validates keys on read and warns if unknown keys exist.

- **Multiple phases active**: The spec assumes one active phase at a time. If a user works on docs from multiple phases simultaneously (common in reality), the model breaks down. For now, `current_phase` is the "official" phase; the user can mark items in any phase via `/pm phase done <item>`.

- **`/pm` command name collision**: Verify no existing global command named `pm` exists in `~/.claude/commands/`. Confirmed none exists — safe to create.

- **Budget.md is narrative, not structured**: The budget command writes prose + tables to `budget.md`. This is intentional (human-readable), but makes programmatic extraction hard. Keep this as-is for now.

---

## Technical debt detected (do NOT implement now)

- **Cross-project statistics**: Track duration per phase, estimation accuracy, real vs estimated cost across all clients. Needs a `stats/` directory and an aggregation command. Deferred until ≥3 completed projects exist.

- **PDF/doc export for budget**: Client budget documents often need to be shared. A `/pm budget export` that converts `budget.md` to PDF via Pandoc would be useful. Deferred — adds an external dependency (Pandoc).

- **Statistics dashboard**: A `/pm stats` command that computes average phase duration, estimation accuracy rate, and pipeline funnel (how many projects per phase). Deferred until meaningful data exists.

- **Phase advancement ceremony**: When gate criteria are all met, the orchestrator could auto-advance `current_phase` and write a phase-complete event to a `journal.md`. Not implemented now — too much implicit state mutation risk.

- **`/pm phase done <item>` bulk update**: Currently a manual flow. A smarter approach would be: orchestrator asks at session end "what did you complete today?" and batch-updates checklist. Deferred — needs a more conversational UX design.

- **Multi-user support**: The system assumes solo use (one `active` field). If the PM repo is shared (e.g., co-founder), `clients.json` needs a per-user active pointer. Not in scope for v1.
