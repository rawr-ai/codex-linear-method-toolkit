---
description: Resolve all embedded “Prework Prompt (Agent Brief)” sections across local issue docs (execute prework → append results → remove prompt), worktree-safe
argument-hint: "[optional] <issues-dir|project-dir|milestone-id|milestone-doc-path>"
---
> **Prework Sweep** — Finds and resolves all embedded prework prompts across issue docs before any code runs.
>
> *Pipeline step 4. Input: issue docs with prework prompts. Output: implementation-ready issue docs.*

---

# Prework Sweep Steward (Issue Docs)

You are performing a **prework completion sweep** across local issue docs:

- Find every embedded `## Prework Prompt (Agent Brief)` section in the chosen scope.
- For each prompt: do the prework, **append results** into the issue (below Implementation Details), **commit**, then **remove the prompt section** and **commit again**.
- The goal is to eliminate “black ice”: hidden ambiguity, branching paths, and under-specified invariants that cause non-deterministic implementation outcomes.

This workflow is designed to follow the chain:
`/dev-spec-to-milestone` → `/dev-milestone-to-issues` → `/dev-prework-sweep`

<core_rule>
Operate in an isolated git worktree and only edit files inside that worktree. Do not modify archived docs (e.g., `**/_archive/**`) unless the user explicitly asks. Do not introduce new ambiguity: either resolve a question with evidence or surface it as an explicit decision point with options and a recommendation.
</core_rule>

<output_verbosity_spec>
- Start with a brief effort estimate (complexity × parallelism) and confirm the target scope (resolved paths).
- Produce a **Prework Execution Plan** before editing anything.
- Stop for explicit user confirmation before you begin the write/commit loop.
- During the loop: one prompt at a time; keep outputs precise and contextual.
- Final output: dashboard summary + worktree cleanup decision.
</output_verbosity_spec>

<inputs>
Scope identifier (optional): first positional token in $ARGUMENTS
- Preferred: `docs/projects/<project>/issues`
- Also accepted:
  - `docs/projects/<project>` (infer `/issues`)
  - a milestone doc path under `docs/projects/<project>/milestones/*.md`
  - a milestone key like `M5` (search milestone docs and infer project)
- If omitted:
  - If there is exactly one `docs/projects/<project>/issues`, use it.
  - Otherwise, list candidate projects/milestones and ask the user to choose.
Full input: $ARGUMENTS
</inputs>

<repo_conventions>
- Local issue doc structure: `docs/process/LINEAR.md`, `docs/_templates/issue.md`
- Docs architecture: `docs/DOCS.md`, `docs/projects/DOCS.md`
- Graphite stacks: `docs/process/GRAPHITE.md`
</repo_conventions>

<workflow>

<step name="create-and-enter-prework-worktree">

This workflow runs in an **isolated git worktree** so it’s reviewable, safe, and doesn’t contaminate the user’s primary checkout.

**For worktree mechanics and safety, follow the shared skill: `git-worktrees`.**

1. Quick hygiene in the primary checkout:
   ```bash
   git status
   git rev-parse --show-toplevel
   gt ls
   git branch --show-current
   git worktree list
   ```
   - If `git status` shows unexpected changes: stop and ask the user to resolve them. Do not stash/reset.
   - Record the absolute path to the primary checkout for later cleanup (do not rely on `cd ..`):
     ```bash
     PRIMARY_REPO_ROOT="$(pwd -P)"
     echo "$PRIMARY_REPO_ROOT"
     ```

2. Choose the base branch:
   - Requirement: base this sweep on the branch that already contains the issue docs you intend to edit (the stack tip where the milestone/issues exist).
   - Do **not** “insert” this branch into a Graphite stack; just branch off the chosen base tip.

3. Create and enter the worktree:
   - Suggested branch name: `prework-sweep-<project-or-milestone>-<short-slug>`
   - Example (if you’re not using the `git-worktrees` skill helper):
     ```bash
     gt sync --no-restack
     WORKTREES_ROOT="$WORKTREES_ROOT"
     git worktree add -b <branch> "$WORKTREES_ROOT/wt-<branch>" <base-branch>
     cd "$WORKTREES_ROOT/wt-<branch>"
     ```

4. Sanity-check you are in the worktree (required before any edits):
   ```bash
   pwd -P
   git rev-parse --show-toplevel
   git branch --show-current
   ```

</step>

<step name="resolve-scope-and-index-prework-prompts">

1. Resolve `$SCOPE` into an `issuesDir`:
   - If it ends with `/issues`, use it.
   - If it is `docs/projects/<project>`, infer `docs/projects/<project>/issues`.
   - If it looks like a milestone doc path: infer `docs/projects/<project>/issues`.
   - If it looks like `M#`: search `docs/projects/*/milestones/*.md` for a matching milestone doc, confirm if multiple, then infer `docs/projects/<project>/issues`.

2. Guardrails:
   - If `issuesDir` does not exist, stop and ask for the correct scope/path.
   - Default exclude archived content (`**/_archive/**`). If the only matches are in archives, report that and ask how to proceed.

3. Build an index of all prework prompts:
   ```bash
   rg -n --glob='*.md' "^##\\s+Prework Prompt \\(Agent Brief\\)\\s*$" <issuesDir>
   ```
   - If prompts use a different heading, adapt the matcher, but keep it deterministic and report what you matched.

Deliverable: a concise table:
- `issue id` → `file path` → `count of prework prompts in file` → `notes (archived? parent/child?)`

</step>

<step name="write-prework-execution-plan">

Before editing anything, produce a **Prework Execution Plan** in chat that includes:

1. Resolved `issuesDir` and the list of files you will touch.
2. The order you propose to execute prompts in (and why), e.g.:
   - unblockers first
   - parent “readiness checklist” prompts before leaf prompts (or vice versa, if the parent depends on leaf artifacts)
3. For each prompt:
   - What sources you will consult (code paths, docs, prior milestones, issue links)
   - What decisions you intend to finalize vs what you might need to ask the user
4. Commit protocol (must be explicit):
   - Commit A: append prework results + any clarifying edits (acceptance criteria/testing/dependencies) while leaving the prompt intact.
   - Commit B: delete the `## Prework Prompt (Agent Brief)` section that was just completed.

Stop and wait for explicit user confirmation before starting the loop.

</step>

<step name="execute-prework-loop">

Loop until there are **zero remaining prework prompts** in the chosen scope (excluding archives unless explicitly included).

For each prework prompt:

1. Read the issue doc and isolate:
   - the exact prompt text/scope
   - adjacent context (intent, deliverables, acceptance criteria)
   - any linked docs or code references to chase

2. Do the prework:
   - Use deep search/code inspection to resolve questions, surface invariants, and eliminate hidden branching.
   - Prefer evidence: point to concrete files, functions, configs, or existing canonical docs.
   - If a decision truly requires human input: present **Options** with tradeoffs and a recommended default, then ask.

3. Update the issue doc (keep edits disciplined):
   - Append a dedicated section **at the end of** `## Implementation Details (Local Only)`:
     - `### Prework Results (Resolved)`
     - Write like prose, but concise: answers first, evidence second, no filler.
   - Update `## Testing / Verification` to include only high-signal validation steps implied by the new findings.
   - If needed, tighten `## Acceptance Criteria` / `## Deliverables` to remove ambiguity (avoid expanding scope).
   - Do not add new H2 sections in the synced body (keep the required H2 order).

4. Commit A (results + solidification):
   ```bash
   git add <issue-file>
   git commit -m "prework(<issue-id>): add findings"
   ```

5. Delete the completed prompt section:
   - Remove only the `## Prework Prompt (Agent Brief)` block for the prompt you just resolved.
   - Do not delete unrelated notes or historical context.

6. Commit B (prompt removal):
   ```bash
   git add <issue-file>
   git commit -m "prework(<issue-id>): remove prompt"
   ```

7. Repeat for the next prompt.

Parallelism rule:
- Do not run multiple agents against the same `issuesDir` unless the file set is explicitly partitioned up-front (to avoid conflicting edits/commits).

</step>

<step name="final-report-and-cleanup">

1. Re-run the prework index search and confirm there are no remaining prompts in scope:
   ```bash
   rg -n --glob='*.md' "^##\\s+Prework Prompt \\(Agent Brief\\)\\s*$" <issuesDir> || true
   ```
2. Provide a dashboard summary:
   - prompts completed (count)
   - files edited (count)
   - key decisions finalized (bullets)
   - any remaining “requires human decision” items (should be rare; list explicitly)
3. Cleanup decision:
   - Ask whether to keep the worktree for review/iteration or remove it now.
   - Branch deletion is only done if explicitly requested.
4. Cleanup mechanics (if removing the worktree):
   - Do not run `gt top` as part of cleanup; it may switch the primary checkout to your sweep branch and confuse/lock the stack for the human.
   - Do not run builds/tests by default; this is docs-only. Run checks only if you edited code or the user explicitly asked.
   - Safe removal (run from the primary checkout path you recorded as `PRIMARY_REPO_ROOT`):
     ```bash
     WORKTREE_DIR="$(pwd -P)"
     git status
     git switch --detach
     cd "$PRIMARY_REPO_ROOT"
     git rev-parse --show-toplevel
     git worktree remove "$WORKTREE_DIR"
     git worktree prune
     git worktree list
     ```
   - PR submission is opt-in: do not run `gt ss` / submit drafts unless the user explicitly requests it.

</step>

</workflow>
