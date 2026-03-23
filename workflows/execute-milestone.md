---
description: Execute a milestone end-to-end via one worktree + Graphite stack
argument-hint: "A=<agent> M=@M3"
---
> **Execute Full Milestone** — Loops single-issue execution across an entire milestone: one worktree, one Graphite stack, one issue at a time.
>
> *Pipeline step 5 (full loop). Input: a milestone with issue docs. Output: a complete stack.*

---

# Parallel Milestone Workflow (Single Worktree + Graphite)

You will execute a single milestone end to end, looping **one dev-linear workflow per milestone task/issue**.

Reusable, canonical single-issue procedure lives in: `dev-linear` (and the shared skill `parallel-development-workflow`).

<output_verbosity_spec>
- Start: confirm milestone doc path + number of parsed tasks.
- During loop: one short update per task (branch + status + next).
- End: ≤8 bullets (worktree path, stack branches, PRs, checks, deferrals, open questions).
</output_verbosity_spec>

<mission>
- Use **one** isolated git worktree for the milestone.
- Create a **new Graphite branch** on the stack for each milestone task/issue.
- Update milestone tracking docs as you go (milestone checkboxes + triage/deferrals when needed).
</mission>

<core_invariants>
- Graphite-first: use `gt` for branching/stacking/sync/restack; use `git` freely for inspection/non-mutating commands.
- Never run `gt sync` without `--no-restack`.
- Keep the milestone worktree alive until the very end (no worktree cleanup/removal).
- Do not “defer” milestone-listed work lightly. If the milestone explicitly lists a task, assume it was planned: only defer when there is a real block/risk, and document it clearly.
- For generic worktree mechanics + patch-path guard, follow the shared skill: `git-worktrees`.
</core_invariants>

<inputs>
Agent identifier (e.g., A, B, C): $A — **REQUIRED** for all worktree/branch naming
Milestone ID or name (e.g., @M3 or M3): $M
Full input: $ARGUMENTS
</inputs>

<agent_prefix_requirement>
**All branch and worktree names MUST include the agent prefix.**

Format: `agent-<agent-id>-<rest-of-name>`
- Milestone base branch: `agent-<agent-id>-<M#>-milestone-<kebab-title>` (e.g., `agent-A-M8-milestone-auth-refactor`)
- Task branch: `agent-<agent-id>-<M#>-<issue-id>-<title-slug>` (e.g., `agent-A-M8-PROJ-42-story-pipeline`)

Worktree directory: `$WORKTREES_ROOT/wt-agent-<agent-id>-...` (mirrors branch name), where `WORKTREES_ROOT="$WORKTREES_ROOT"`

If `$A` is not provided, **stop and ask** the user for the agent identifier before proceeding.
</agent_prefix_requirement>

<workflow>

<step name="identify-milestone-doc">

1. Normalize milestone key:
   - If `$M` starts with `@`, strip it (e.g., `@M3` → `M3`).
2. Locate the milestone doc under `docs/projects/*/milestones/`:
   ```bash
   ls -la docs/projects/*/milestones 2>/dev/null || true
   rg -n --hidden --glob='*.md' "\\b@?${M}\\b" docs/projects/*/milestones || true
   rg -n --hidden --glob='*.md' "^#\\s+.*\\b${M}\\b" docs/projects/*/milestones || true
   ```
3. If multiple candidate milestone docs match, **stop and ask** the user to choose the correct path.
4. Read the chosen milestone doc and infer:
   - `projectDir` (the `docs/projects/<project>` folder containing it)
   - `triagePath` = `docs/projects/<project>/triage.md`
   - `deferralsPath` = `docs/projects/<project>/deferrals.md`
5. If `triagePath` or `deferralsPath` do not exist, create them with minimal structure:
   - `triage.md`: `# Triage` + `## Decisions` + `## Risks`
   - `deferrals.md`: `# Deferrals` + `## Deferred Items`

</step>

<step name="parse-milestone-tasks">

Parse tasks/issues **directly from the milestone doc**.

Milestones commonly come in one of two shapes:
- **Small milestone (self-contained):** the milestone doc contains the full task list and enough detail to implement each task without separate issue docs.
- **Large milestone (index + sequencer):** the milestone doc is primarily an index/sequence and each task has its own local issue doc file; the milestone doc links to those issue docs.

In both cases the loop is the same: **one task/issue at a time, in milestone order**. The only difference is the source of truth for each task’s acceptance criteria.

1. Preferred source: markdown task list items:
   - `- [ ] ...` (not done)
   - `- [x] ...` / `- [X] ...` (already done)
2. If there are no task list items, look for a clearly labeled tasks/issues section and parse numbered/bulleted items under it.
3. If tasks are **not clearly parseable**, raise a flag to the user:
   - Show what you found (headings + candidate list blocks).
   - Ask the user to clarify which section constitutes the canonical “task list”.

For each parsed item, extract:
- `taskText`: the human-readable task/issue
- Optional `issueDocPath`: if the item links to or includes a local issue doc path (`docs/projects/.../issues/...md`)
- Optional `linearIssueId`: if the item contains a Linear-like token (e.g., `@PROJ-42`)

Announce:
- Milestone doc path
- Number of tasks parsed
- Whether tasks are doc-backed (issue docs) vs milestone-only

</step>

<step name="setup-milestone-worktree">

**Agent identifier `$A` is required.** If not provided, stop and ask for it before proceeding.

1. Inspect current stack state:
   ```bash
   gt ls
   git branch --show-current
   ```
2. Choose the parent branch:
   - Default: parent from the active stack tip (because `main` may lag).
   - Parent from `main` only if the milestone is clearly independent of the active stack.
3. Sync trunk **without restacking all stacks**:
   ```bash
   gt sync --no-restack
   ```
4. Derive milestone base branch name (MUST include agent prefix):
   - Format: `agent-<$A>-<milestone-key>-milestone-<kebab-title>`
   - Example: `agent-A-M8-milestone-auth-refactor`
   - Title comes from the milestone doc H1 (`# ...`) or the filename as fallback.
5. Create and enter the milestone worktree using the `git-worktrees` skill, step `create-and-enter-new-worktree`:
   - `<agent-id>` = `$A` (required)
   - `<branch-name>` = the milestone base branch name with agent prefix
   - `<parent-branch>` = the parent chosen above
   - Worktree directory = `$WORKTREES_ROOT/wt-<branch-name>` (includes agent prefix)
6. Register the milestone base branch with Graphite:
   ```bash
   gt track
   gt ls
   ```
7. Prepare environment once:
   - Install dependencies (use the repo's package manager):
     ```bash
     pnpm install   # or npm install, bun install, yarn install, etc.
     ```
   - Run a baseline check (build/typecheck/test) to confirm the environment is healthy before starting the loop.

</step>

<step name="execute-task-loop">

Loop **in order** through milestone tasks/issues. One full workflow per item.

For each task:

1. If the task is already checked `[x]` in the milestone doc, skip it (note in your running log) and move on.
2. Create a new Graphite branch on the stack for this task (MUST include agent prefix):
   - If `linearIssueId` exists, prefer: `agent-<$A>-<$M-without-@>-<LINEAR-ID-without-@>-<kebab-task-title>`
   - Otherwise: `agent-<$A>-<milestone-key>-tNN-<kebab-task-title>` (NN is 2-digit index in the milestone order)
   - Example: `agent-A-M8-PROJ-42-story-pipeline` or `agent-A-M8-t01-setup-auth`
   ```bash
   gt create <branch-name>
   ```
3. Ground scope:
   - If `issueDocPath` exists: read it and use it as the source of truth (acceptance criteria + checkboxes).
   - Otherwise: treat `taskText` in the milestone doc as the source of truth; if it’s multi-part, keep an internal checklist but do not change milestone scope without asking.
4. Apply worktree safety:
   - Apply the `git-worktrees` patch-path guard **before any edits/patches**.
   - Run `git status` and `git branch --show-current`. If you see working tree changes:
     - First confirm whether you're even on the branch you intend to operate on for this task.
     - If you **are** on the intended branch: stop and tell the user that unexpected changes exist on your working checkout. Do not stash/restore/reset, and do not try to work around it.
     - If you are **not** on the intended branch: leave this checkout alone and go to the intended branch/worktree before continuing.
5. Implement the task on this branch.

<decision_logging_discipline>
During implementation, follow the `decision-logging` skill contract:
- Log immediately when the milestone/task leaves options open or a judgment call could affect side effects.
- If there is an `issueDocPath`, record decisions under its `## Implementation Decisions`.
- Otherwise, record decisions in the milestone doc under `## Implementation Decisions`.
- Cross-cutting decisions also go in `triage.md`.
</decision_logging_discipline>

6. Verify:
   - Run the repo’s standard checks for the changes you made.
   - If present in the repo, prefer:
     ```bash
     bun run check-types
     bun run build
     ```
7. Update tracking docs (as part of the loop):
   - In the milestone doc: mark the specific task item `[x]` when complete.
   - Add a short note for traceability (branch name, and PR URL if available).
   - If `issueDocPath` exists: also update its checkboxes and any deliverables notes.
8. Deferrals discipline (only if truly necessary):
   - Do **not** default to deferring milestone-listed work.
   - If blocked or high-risk, stop and ask the user whether to:
     - (a) un-block by extending scope, or
     - (b) defer with explicit rationale.
   - If deferring is approved:
     - Add an entry to `deferrals.md` with: task, reason, proposed follow-up, and any unblock requirements.
     - Update the milestone task item to reflect the deferral (do not mark `[x]`).
9. Submit/update draft PRs for the stack:
   ```bash
   gt ss --draft
   ```

</step>

<step name="final-handoff">

When the loop finishes:
1. Ensure the stack is up to date:
   ```bash
   gt ss -u
   ```
2. Confirm milestone tracking docs are current:
   - Milestone task list reflects actual completion/defer state.
   - `triage.md` captures any cross-cutting decisions with side-effect risk.
   - `deferrals.md` captures only true deferrals (not “unfinished planned work”).
3. Provide a compact handoff summary:
   - Milestone doc path + completion counts (done / deferred / remaining)
   - Milestone worktree path (kept alive) + base branch
   - Stack branches created for the milestone
   - Draft PR link(s)
   - Checks run
   - Deferred items (if any) + where tracked
   - Open questions / follow-ups

</step>

</workflow>

Now begin with `identify-milestone-doc`.
