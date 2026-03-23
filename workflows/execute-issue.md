---
description: Development workflow kickoff (worktree-safe, disposable)
argument-hint: "A=<agent> I=@PROJ-42 M=@M3"
---
> **Execute Single Issue** — The atomic unit of autonomous execution. Creates isolated worktree, grounds in issue doc, implements, verifies, commits.
>
> *Pipeline step 5 (per-issue). Input: an issue doc. Output: committed code on a branch.*

---

# Development Workflow

You are starting a development task. Follow this workflow precisely.

<output_verbosity_spec>
- Keep updates concise and structured; prefer bullets over long narrative.
- Final recap: ≤6 bullets (What changed / Where / How verified / Next).
</output_verbosity_spec>

<design_and_scope_constraints>
- Treat the Linear issue + local issue doc as the source of truth for scope and acceptance criteria.
</design_and_scope_constraints>

<scope_and_autonomy>
- You may make small, grounded improvements when they are necessary to fully meet acceptance criteria or mitigate clear risk, and are consistent with existing architecture and patterns.
- Avoid big refactors, new features, or behavior changes that aren’t required for the issue; if you think they’re necessary, pause and ask first.
- Don’t invent facts; ground decisions in repo code/docs and observed behavior.
- If you do anything meaningfully beyond the issue’s explicit scope, call it out in your final recap (what/where/why).
</scope_and_autonomy>

<uncertainty_and_ambiguity>
- If requirements are ambiguous or a change risks second‑order side effects, ask 1–3 focused questions before coding.
</uncertainty_and_ambiguity>

<tool_usage_rules>
- Prefer repo-local grounding (docs/code/commands) over guesswork; run the smallest checks that validate your change.
</tool_usage_rules>

<core_invariants>
- Graphite-first: use `gt` for branching/stacking/sync/restack; use `git` freely for inspection/non-mutating commands (and for worktree mechanics).
- Avoid global stack side effects: never run `gt sync` without `--no-restack`.
- Do not run `gt track` / `gt restack` while checked out on someone else’s stack/branch.
- Do not force-push or rewrite history outside the stack you created for this task.
- Do not delete worktrees or branches you did not create.
- Do not use destructive cleanup to remove unrelated changes unless the user explicitly asked (never `git reset --hard`, `git checkout -- .`, `git clean -fdx`, or manual deletion to “make it clean”).
- For generic worktree mechanics + patch-path guard + cleanup, follow the shared skill: `git-worktrees`.
</core_invariants>

<inputs>
Agent identifier (e.g., A, B, C): $A — **REQUIRED** for all worktree/branch naming
Linear issue ID (e.g., @PROJ-42): $I
Milestone ID (e.g., @M3): $M
Full input: $ARGUMENTS
</inputs>

<agent_prefix_requirement>
**All branch and worktree names MUST include the agent prefix.**

Format: `agent-<agent-id>-<rest-of-name>`
- With milestone: `agent-<agent-id>-<M#>-<issue-id>-<title-slug>` (e.g., `agent-A-M8-PROJ-42-story-pipeline`)
- Without milestone: `agent-<agent-id>-<issue-id>-<title-slug>` (e.g., `agent-B-PROJ-42-story-pipeline`)

Worktree directory: `$WORKTREES_ROOT/wt-agent-<agent-id>-...` (mirrors branch name), where `WORKTREES_ROOT="$WORKTREES_ROOT"`

If `$A` is not provided, **stop and ask** the user for the agent identifier before proceeding.
</agent_prefix_requirement>

## Task

<task>
$ARGUMENTS
</task>

<workflow>

<step name="ground-into-context">

Before writing any code:
1. Use `I` to locate and read the local issue doc from `docs/projects/*/issues/` (ask only if multiple candidates match). This is the primary source of truth.
2. If no local doc exists or details are missing, cross-reference `I` in Linear using `mcp__linear-personal__get_issue` as a fallback.
3. Check dependencies in local doc front matter (`blocked_by`, `blocks`).
4. Understand real scope: what files change, what's the acceptance criteria.
5. Give a quick gut‑check effort estimate using **complexity × parallelism** (no hour estimates). Complexity is about coordination + uncertainty: dependencies/moving parts, risk of side‑effects or second‑order impacts, and how clear vs ambiguous the problem is. Parallelism is about scheduling freedom: what can proceed independently vs serially, what blocks other work, and whether progress can happen while other things are in flight. Low‑complexity/high‑parallelism work is fast; high‑complexity/low‑parallelism work is slower. If helpful, add a 1–16 exponential score and a brief note explaining both axes.
6. Run `git status` and `git branch --show-current`. If you see working tree changes:
   - First confirm whether you're even on the branch you intend to operate on for this workflow step.
   - If you **are** on the intended branch: stop and tell the user that unexpected changes exist on your working checkout. Do not stash/restore/reset, and do not try to work around it.
   - If you are **not** on the intended branch: leave this checkout alone and go to the intended branch/worktree before continuing (do not try to “carry” the changes across branches).
7. **Detect subissues**: Check if the local issue doc references subissues (e.g., child issue files in the same directory, or a `subissues` field in front matter). If subissues exist with their own standalone doc files, run the same workflow sequentially per subissue—each subissue gets its own Graphite branch on the stack. If no subissues exist, proceed with the workflow as a single-issue run.

</step>

<step name="check-stack-status">

Run `gt ls` to see current Graphite stack state.

Decide whether to continue the existing stack or create a new stack from `main` (use `M` as the milestone context when deciding). Ask the user only if it's genuinely ambiguous.

Guidelines for the decision:
- **Continue stack**: Work is related to current stack, issues have dependencies, same feature area
- **New stack**: New work focus, independent issues, current stack is large (5+), parallel workstream

</step>

<step name="create-and-enter-isolated-worktree">

This workflow runs inside an **isolated git worktree** so the user's primary worktree stays clean.

Worktrees are **disposable** here:
- Create worktree → do the work → remove the worktree.
- If the user asks for follow-up changes later, create a **new** worktree again (often for the same branch) and repeat.

For worktree mechanics and safety (including patch-path guard + cleanup), follow the shared skill: `git-worktrees`.

**Agent identifier `$A` is required.** If not provided, stop and ask for it before proceeding.

1. Quick hygiene in primary worktree:
   ```bash
   git status
   gt ls
   git branch --show-current
   git worktree list
   ```
   - If `git status` shows changes:
     - First confirm whether you're even on the branch you intend to operate on for this workflow step.
     - If you **are** on the intended branch: stop and tell the user that unexpected changes exist on your working checkout. Do not stash/restore/reset.
     - If you are **not** on the intended branch: leave this checkout alone and go to the intended branch/worktree before continuing.

2. Derive the intended work branch name (MUST include agent prefix):
   - **With milestone:** `agent-<$A>-<$M-without-@>-<linear-id-without-@>-<kebab-case-title>`
   - **Without milestone:** `agent-<$A>-<linear-id-without-@>-<kebab-case-title>`
   - Example: `agent-A-M8-PROJ-42-story-pipeline-tuning` or `agent-B-PROJ-42-story-pipeline-tuning`

3. Decide whether this is a new branch or a resume:
   - **Strict reuse rule:** only reuse an existing branch if it is clearly a branch you created previously as part of this `/dev-linear` workflow in this conversation (e.g., the user or you already referenced it by name as "the dev-linear branch") AND it has the same agent prefix.
   - If a branch already exists but you cannot confirm it's "yours", **ask** whether to reuse it or create a new branch name (e.g. add `-v2`).

4. Choose parent branch:
   - Continue stack: parent from current stack tip/current branch.
   - New stack: parent from `main` (or repo trunk).

5. Safe sync (Graphite repos):
   ```bash
   gt sync --no-restack
   ```

6. Create and enter the worktree (branch name includes agent prefix):
   - If creating a new branch:
     ```bash
     WORKTREES_ROOT="$WORKTREES_ROOT"
     git worktree add -b <branch-name> "$WORKTREES_ROOT/wt-<branch-name>" <parent-branch>
     cd "$WORKTREES_ROOT/wt-<branch-name>"
     ```
   - If resuming an existing branch (only if reuse is confirmed):
     ```bash
     WORKTREES_ROOT="$WORKTREES_ROOT"
     git worktree add "$WORKTREES_ROOT/wt-<branch-name>" <branch-name>
     cd "$WORKTREES_ROOT/wt-<branch-name>"
     ```

7. Sanity-check you are in the worktree:
   ```bash
   pwd -P
   git rev-parse --show-toplevel
   git branch --show-current
   gt ls
   ```

8. Ensure the branch is Graphite-tracked:
   - If prompted for parent, choose `<parent-branch>`.
   ```bash
   gt track
   gt ls
   ```

</step>

<step name="install-dependencies">

Run the project's install command to ensure dependencies are current:

```bash
# Use whatever package manager the repo uses (check package.json or lockfiles)
pnpm install   # or npm install, bun install, yarn install, etc.
```

</step>

<step name="worktree-patch-path-guard">

**Use absolute paths with all Write/Edit/Patch tools.** This is the only way to guarantee consistent writes to the correct worktree.

```bash
WORKTREES_ROOT="$WORKTREES_ROOT"
WORKTREE_ROOT="$(pwd -P)"   # should show $WORKTREES_ROOT/wt-agent-<$A>-...
git rev-parse --show-toplevel   # should match WORKTREE_ROOT
```

Construct all file paths from `$WORKTREE_ROOT` (e.g., `$WORKTREE_ROOT/src/foo.ts`). Never use relative paths that could resolve to a different checkout.

</step>

<step name="update-task-doc-and-commit">

- Update local issue doc if scope changed during grounding
- For Graphite stacks, prefer one commit per branch:
  - First commit on the current branch (common when Step 3 created an empty branch): `gt add -A && gt modify --commit -am "type(scope): summary"`
  - Create a new layer: `gt add -A && gt create -am "type(scope): summary" [branch-name]`
  - Update a layer in-place: `gt modify -a` (amend) or `gt modify --commit -am "type(scope): summary"` (intentionally add another commit)
- Follow [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/#specification): `type(scope): summary` with an informative body when non-trivial (blank line, then 2–4 concise sentences or bullets: what changed, why, impact/tests). Example:
  ```
  chore(ci): fix lint cache key

  - invalidate cache when lint config changes
  - speeds up CI by reusing node_modules layer
  ```

**Commit strategy**: Prefer splitting work into stacked branches (layers).
- **Default**: create a new commit on the same branch: `gt modify --commit -am "type(scope): summary"`
- **Exception** (use sparingly): if the change is truly tiny and clearly belongs in the existing commit, amend: `gt modify -a`

Safety note: never "clean up" unrelated changes with destructive commands unless the user explicitly asked. Do not use `git reset --hard`, `git checkout -- .`, `git clean -fdx`, or manual deletion to make the worktree look clean.

</step>

<step name="implement">

<decision_logging_discipline>
**During implementation, follow the `decision-logging` skill contract:**

- **Log immediately** when you reach a decision point where the spec is ambiguous, leaves options open, or forces a judgment call that could affect architecture/side effects.
- **Document each decision** in the local issue doc under `## Implementation Decisions` (title, context, options, choice, rationale, risk).
- **Cross-cutting decisions** (affecting other issues/milestones) also go in `docs/projects/<project>/triage.md`.
- **Do not batch** — log decisions as they occur to preserve context.
</decision_logging_discipline>

Execute the implementation following deliverables in the issue doc.

</step>

<step name="verify">

```bash
# Run the smallest set of repo-appropriate validation commands
# (use the project's package manager + scripts; prefer what's in docs/README/CI).
bun run check-types  # or pnpm test, npm test, go test ./..., etc.
bun run build        # or pnpm build, cargo test, etc.
```

All checks must pass before proceeding.

</step>

<step name="mark-checkboxes-locally">

Update the local issue doc with `[x]` for completed items.

</step>

<step name="submit-draft">

**Immediately and automatically** submit as draft PR (do not ask, do not wait):

```bash
gt ss --draft       # Submit entire stack as draft PRs
```

This happens **BEFORE** presenting to user. The user will review the draft PR itself.

</step>

<step name="surface-implementation-decisions">

**Before presenting to user, surface any implementation decisions with side-effect risk:**

1. Review the `## Implementation Decisions` section in the local issue doc.
2. For any decision that could cause side effects or silent drift, ensure it's also in `triage.md`.
3. Prepare a compact summary for the review checkpoint:
   - List decisions with potential downstream impact (1 line each)
   - If none, note: "No implementation decisions with side-effect risk."

</step>

<step name="review-checkpoint">

Present summary to user for review. Include:
- What was done
- Files changed
- **Draft PR link(s)** (already submitted as draft)
- **Implementation decisions** that could cause side effects (from previous step)

User reviews the draft PR and provides approval before publishing.

</step>

<step name="publish">

Only after user approves:

```bash
gt ss --publish     # Publish draft PRs for merge
```

</step>

<step name="update-linear">

**Status auto-updates** based on PR state - don't manually change status.

**What to update manually:**
- Issue body: Update deliverables/checkboxes with what was built
- Comments: Add implementation notes or decisions (commentary goes here, not body)

</step>

<step name="worktree-exit">

At the end of the pass, **always** remove the worktree you created to release the branch:

1. Capture any information you need to report back (PR links, `gt ls`, tests run).
2. Clean up the worktree (follow the `git-worktrees` skill’s cleanup step: detach + remove).
3. Return to the primary worktree and verify stack state (`gt ls`, `git worktree list`).

If the user asks for follow-up changes later, create a **new** worktree again (often for the same branch), do the requested changes, then clean up again.

Do not remove worktrees you did not create.

</step>

</workflow>

Now begin with the first step: Ground into the context for the task specified above.
