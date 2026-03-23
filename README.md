# Codex Linear Method Toolkit

A complete set of Claude Code skills and workflow commands for running **long, autonomous development loops** grounded in the **Linear Method**.

---

## Why This Exists

Long autonomous runs don't fail because of bad prompts — they fail because of bad decomposition.

When an AI agent has to navigate vague scope, implicit acceptance criteria, or issues that mix unrelated concerns, it drifts. It fills in blanks, makes silent assumptions, and produces work that technically "runs" but doesn't match what was intended.

The Linear Method fixes this at the structure level:

- **Issues are units of value AND units of behavior** — each one delivers something concrete and keeps the system stable.
- **Milestones are completion-oriented slices** — 6–10 right-sized issues per milestone, each with clear acceptance criteria and explicit sequencing.
- **Prework eliminates black ice** — hidden branching paths and under-specified invariants are resolved before implementation begins.

The result: an agent can run a full milestone end-to-end with minimal steering, because the work is genuinely well-defined before execution starts.

---

## The Pipeline

```
Spec / Architecture
       │
       ▼
  /dev-spec-to-milestone
  (turns a target SPEC into a milestone doc with body of work + sequencing)
       │
       ▼
  /dev-harden-milestone
  (adds verifiable acceptance criteria, scope boundaries, verification methods,
   implementation guidance, and prework prompts per issue)
       │
       ▼
  /dev-milestone-to-issues
  (fractal breakout: milestone → index + parent issue docs + leaf issue docs)
       │
       ▼
  /dev-prework-sweep
  (executes every embedded Prework Prompt, appends findings, commits, removes prompts)
       │
       ▼
  Autonomous Execution
  /dev-linear            ← single issue, worktree-safe
  /dev-loop-parallel     ← full milestone, one worktree + Graphite stack
  /dev-loop-review       ← review pass over entire milestone
  /dev-loop-fix-review   ← fix-review pass over entire milestone
  /dev-orchestrate-one-worker-milestone ← orchestrator wrapper for a worker agent
```

---

## File Structure (32 files)

```
skills/
├── linear-method/
│   ├── SKILL.md                              Entry point: when/how to use, reference map, core invariants
│   ├── references/
│   │   ├── milestones.md                     Milestone structure, sizing, naming
│   │   ├── issues.md                         Issue anatomy, human-first clarity, scope discipline
│   │   ├── sizing-and-estimation.md          Right-sizing issues and milestones, estimation conventions
│   │   ├── projects.md                       Projects, PRDs, and milestone maps
│   │   └── triage.md                         Triage/backlog/deferral intake and entry format
│   └── assets/
│       ├── milestone-template.md             Copy-paste milestone doc structure
│       ├── issue-template.md                 Full local issue doc template with front matter
│       ├── issue-description-checklist.md    Checklist: what to include/avoid in issue descriptions
│       └── project-template.md              Project directional doc template
│
├── linear-issue-quality/
│   └── SKILL.md                             Issue quality reference: principles, right-sizing, smells
│
├── git-worktrees/
│   └── SKILL.md                             Safe worktree create/enter/fix/cleanup workflow
│
├── parallel-development-workflow/
│   └── SKILL.md                             Parallel multi-agent worktree + Graphite stack workflow
│
├── autonomous-development/
│   └── SKILL.md                             Safety contract for orchestrator-owned autonomous runs
│
└── architecture/
    ├── SKILL.md                              Architecture methodology: spec, decision, migration
    ├── references/
    │   ├── spike-to-spec.md                  Spike → pure SPEC workflow with decision ordering
    │   ├── decision-packets.md               Decision packet structure and failure modes
    │   ├── migration-slices.md               Phased migration planning (prepare/cutover/cleanup)
    │   └── cutover-validation.md             Validate cutover milestones against target SPEC
    └── assets/
        ├── decision-packet.md               Template for individual architecture decisions
        └── migration-slice.md              Template for phased migration plans

workflows/
├── dev-spec-to-milestone.md                SPEC → milestone doc with body of work + sequencing
├── dev-harden-milestone.md                 Harden milestone: add AC, scope, verification, guidance
├── dev-milestone-to-issues.md             Fractal breakout: milestone → local issue doc tree
├── dev-prework-sweep.md                   Execute all embedded prework prompts, two-commit discipline
├── dev-linear.md                          Single-issue dev workflow (worktree-safe, disposable)
├── dev-loop-parallel.md                   Full milestone loop: one worktree + Graphite stack
├── dev-loop-review.md                     Milestone review loop: one review branch per task
├── dev-loop-fix-review.md                 Milestone fix-review loop: one fix branch per task
├── dev-review-linear.md                   Single-issue principal-level review
└── dev-orchestrate-one-worker-milestone.md Orchestrator wrapper for a long-running worker agent
```

---

## Setup

These are [Claude Code](https://claude.ai/code) skills and workflow commands (slash commands).

### As skills (agent plugin)

Place the `skills/` directory contents under your plugin's `skills/` folder. Each skill's `SKILL.md` is loaded when the trigger description matches.

### As workflow commands

Place the `workflows/` files under your plugin's `workflows/` folder. They become available as `/dev-spec-to-milestone`, `/dev-linear`, etc.

### Required environment variable

Workflows use `$WORKTREES_ROOT` for git worktree paths. Set this before running:

```bash
export WORKTREES_ROOT="$HOME/dev/worktrees"  # or wherever you keep worktrees
```

---

## Core Concepts

### Issues as units of value AND behavior

A good issue is not a task list and not an epic. It delivers something concrete (value) and keeps the system stable while doing so (behavior). If it ships alone, the system must remain usable.

### Milestone as completion-oriented slice

Milestones are not time-boxes. They are coherent phases: 6–10 right-sized issues that, when complete, leave the system in a stable, forward-only state.

### Prework eliminates implementation-time guessing

Every embedded "Prework Prompt" in an issue doc represents a question that needs answering before the implementer starts. The prework sweep resolves them all — with evidence, not assumptions — so the implementation loop has no black ice.

### Worktrees + Graphite = isolation without friction

Each issue runs in its own disposable git worktree with a Graphite-stacked branch. Agents don't touch each other's work. The orchestrator moves the primary checkout forward between slices so code-intel re-indexes the latest changes.

---

## Key Invariants

- **Agent prefix required**: every worktree/branch must start with `agent-<id>-`
- **No global restacks**: always `gt sync --no-restack`; never bare `gt sync`
- **Worktree patch-path guard**: use absolute paths for all Write/Edit operations
- **Structured JSON output for autonomous commands**: final message is JSON only
- **Semantic preservation during hardening**: never change what's being done, only clarify how

---

## Related

- [Linear Method](https://linear.app/method) — the external methodology this toolkit is based on
- [Graphite](https://graphite.dev) — stacked PR tooling (`gt` CLI) used by the parallel workflows
