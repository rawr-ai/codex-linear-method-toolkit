# Glossary

Terms used across the workflows and skills. When a workflow references one of these, this is the definition it's working from.

| Term | What it means | Required? |
|------|--------------|-----------|
| **issue doc** | A standalone markdown file for a single issue, containing context, acceptance criteria, scope boundaries, verification steps, and dependencies. The agent's source of truth during execution. Lives in `docs/projects/*/issues/`. | Yes — every execution workflow depends on these |
| **milestone** | A completion-oriented phase of work, typically 6-10 issues, with a clear end state and sequencing. Not a sprint; a phase with a defined completion criterion. | Yes — the pipeline starts here |
| **milestone hardening** | The process of expanding every issue in a milestone with verifiable acceptance criteria, explicit scope boundaries, verification steps, and prework prompts. The step that makes long autonomous runs possible. | Yes — skipping this causes drift |
| **prework prompt** | A flagged open question embedded in an issue doc, meant to be resolved before the issue is executed. Format: `<!-- PREWORK: [question] -->` or similar. Resolved in bulk by the prework-sweep workflow. | Yes — unresolved prework = ambiguity at execution time |
| **SPEC** | A target architecture document describing what the system should look like after the work is done. Written in greenfield contract language — accepted decisions only, no current state, no transition concerns. The input to the spec-to-milestone workflow. | Yes — needed to start the pipeline |
| **decision packet** | A structured document for resolving architectural ambiguity. Makes "this-or-this" choices explicit, gathers minimum necessary context, presents options with a proposed default, and drives an accept/reject outcome. See `skills/architecture/references/decision-packets.md`. | For architecture work |
| **migration slice** | A phased execution plan for moving from current state to target state. Breaks work into prepare → cutover → cleanup phases. Every bridge or shim in a migration slice has an explicit deletion target. See `skills/architecture/references/migration-slices.md`. | For architecture work |
| **git worktree** | A separate checkout directory that shares the same git history as the main repo. Each agent/issue gets its own worktree so changes are isolated and agents can work in parallel without branch conflicts. See `skills/git-worktrees/SKILL.md`. | Yes — every execution workflow uses these |
| **$WORKTREES_ROOT** | An environment variable pointing to the directory where worktrees are created. Set this to a flat directory outside your main repo. Example: `export WORKTREES_ROOT="$HOME/worktrees"`. Defaults vary by workflow. | Recommended |
| **Graphite / gt** | [Graphite](https://graphite.dev) is a tool for managing stacked PRs — chains of branches where each builds on the previous. `gt` is its CLI. Used in the workflows for branching, syncing, and submitting PRs. Optional but used throughout the execution workflows. | Optional — replace `gt` with plain git if not used |
| **stacked PRs** | A sequence of pull requests where each builds on the previous, preserving the execution order of a milestone. Graphite manages the stack metadata. Without Graphite, use flat branches. | Optional |
| **agent prefix** | The `agent-<id>-` prefix on branch and worktree names. Required when running multiple agents in parallel to prevent naming collisions. Example: `agent-A-M3-PROJ-42-fix-auth`. | Required for parallel runs |
| **triage** | The process of evaluating new work — clarifying, de-duplicating, assigning priority, and deciding whether something should be a bug fix, feature, or project. Covered in `skills/linear-method/references/triage.md`. | For planning work |
| **deferrals** | Explicitly logged decisions to not do something now, with a trigger condition for when to revisit. The alternative to silent TODOs and accumulating tech debt. | For project hygiene |
