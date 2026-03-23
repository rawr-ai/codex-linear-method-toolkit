---
description: Fix a milestone's reviews end-to-end (one fix branch per task)
argument-hint: "A=<agent> M=@M3"
---
> **Fix Review Findings** — Addresses review findings in separate fix branches, keeping original implementation atomic.
>
> *Pipeline step 7. Input: review findings. Output: fix commits.*

---

<!-- Note: This fix-review also fetches and incorporates PR comments as first-class context. See `pr-comments` skill. -->
# Milestone Fix-Review Workflow (Loop)

You will run a single, sequential **fix-review pass** over a milestone: **one fix-review workflow per milestone task/issue** based on the shared milestone review doc.

Canonical single-issue fix workflow lives in: `dev-fix-review` (this command applies the same concepts in a loop).

<output_verbosity_spec>
- Start: confirm milestone doc + review doc path + number of parsed tasks.
- During loop: one short update per task (fix branch, what fixed, PR status, blockers).
- End: ≤8 bullets (published vs blocked, remaining follow-ups, deferrals, triage risks).
</output_verbosity_spec>

<core_rule>
Do not treat milestone-listed tasks as “defer by default”. If the milestone explicitly planned a piece of work, think twice before deferring it; only defer with a concrete rationale and an explicit user decision when ambiguity exists.
</core_rule>

<inputs>
Agent identifier (e.g., A, B, C): $A — **REQUIRED** for all worktree/branch naming
Milestone ID or name (e.g., @M3 or M3): $M
Full input: $ARGUMENTS
</inputs>

<agent_prefix_requirement>
**All branch and worktree names MUST include the agent prefix.**

Format: `agent-<agent-id>-<rest-of-name>`
- Fix branch: `agent-<agent-id>-<issue-id>-fix-<title-slug>` (e.g., `agent-A-PROJ-42-fix-pipeline`)

Worktree directory: `$WORKTREES_ROOT/wt-agent-<agent-id>-...` (mirrors branch name), where `WORKTREES_ROOT="$WORKTREES_ROOT"`

If `$A` is not provided, **stop and ask** the user for the agent identifier before proceeding.
</agent_prefix_requirement>

<workflow>

<step name="identify-milestone-and-review-docs">

1. Normalize milestone key:
   - If `$M` starts with `@`, strip it (e.g., `@M3` → `M3`).
2. Locate the milestone doc under `docs/projects/*/milestones/` (ask only if multiple matches):
   ```bash
   ls -la docs/projects/*/milestones 2>/dev/null || true
   rg -n --hidden --glob='*.md' "\\b@?${M}\\b" docs/projects/*/milestones || true
   rg -n --hidden --glob='*.md' "^#\\s+.*\\b${M}\\b" docs/projects/*/milestones || true
   ```
3. Derive `projectDir` from the chosen milestone doc path.
4. Derive the shared milestone review doc path:
   - Replace `/milestones/` with `/reviews/`
   - Prefix filename with `REVIEW-`
5. Ensure `triage.md` and `deferrals.md` exist under `docs/projects/<project>/` (create minimal structure if missing).
6. Read the review doc. If it does not exist, **stop and ask**:
   - “No milestone review doc exists yet; run `/dev-loop-review` first (or provide review content).”

</step>

<step name="parse-milestone-tasks">

Parse tasks/issues directly from the milestone doc (same rule as `dev-loop-parallel` / `dev-loop-review`).

Milestones commonly come in one of two shapes:
- **Small milestone (self-contained):** the milestone doc contains the full task list and enough detail to fix-review each task without separate issue docs.
- **Large milestone (index + sequencer):** the milestone doc is primarily an index/sequence and each task has its own local issue doc file; the milestone doc links to those issue docs.

In both cases the loop is the same: **one task/issue at a time, in milestone order**. The only difference is the primary source of truth for task intent/acceptance criteria:
- If an `issueDocPath` exists, the issue doc is authoritative.
- Otherwise, the milestone’s `taskText` is authoritative.

- Prefer markdown checkboxes (`- [ ]`, `- [x]`)
- Otherwise parse a clearly labeled tasks/issues section
- If not parseable, stop and ask the user to clarify the canonical task list

For each task, extract optional:
- `issueDocPath` (`docs/projects/.../issues/...md`)
- `linearIssueId` (`@PROJ-42`)
- `workBranchHint` (e.g. `branch: ...`)

</step>

<step name="map-tasks-to-work-branches">

1. Snapshot current stack + PRs:
   ```bash
   gt ls
   gt log
   ```
2. Determine `workBranch` for each task using the same precedence as `dev-loop-review`:
   1) Explicit `workBranchHint`
   2) Unique match by `linearIssueId` prefix (`<ID-without-@>-`)
   3) Fallback: `<milestone-key>-tNN-...`
3. If ambiguous, stop and ask for confirmation (do not guess).

</step>

<step name="fix-review-loop">

Loop tasks sequentially.

For each task:

1. Locate the corresponding review entry in the shared milestone review doc:
   - Prefer the parseable header produced by `dev-loop-review`:
     - `## REVIEW <workBranch>`
   - If no entry exists for this task, skip with a note (the task may not have been reviewed yet).
2. Decide whether fix-review is warranted:
   - If the review entry has no actionable “Fix Now (Recommended)” items, you can skip fixes and only record “No fix-now items” in the milestone doc.
3. Create/enter a fix branch inserted after the most relevant parent (MUST include agent prefix):
   - If a review branch exists for this work branch, insert the fix branch after the review branch (preferred chain):
     - `... → <workBranch> → <reviewBranch> → <fixBranch> → ...`
   - Otherwise insert the fix branch directly after the work branch.
   - Fix branch naming: `agent-<$A>-<issue-id>-fix-<title-slug>`
     - Example: `agent-A-PROJ-42-fix-pipeline`
   - Use the same safe mechanics as `dev-fix-review`:
     - Isolated worktree (`$WORKTREES_ROOT/wt-agent-<$A>-...`)
     - Dependency installation immediately after entering the worktree
     - `git-worktrees` patch-path guard before edits
4. Fetch PR comments (follow `pr-comments` skill):
   - Check if the work branch has an associated PR: `gh pr view --json number,url`
   - If PR exists, fetch and categorize comments: `gh pr view $PR_NUM --comments`
   - Treat unresolved PR comments as additional fix inputs alongside the review doc entry
5. Enumerate and classify review points based on the entry **and PR comments**:
   - **Fix now** — implement now
   - **Already tracked** — point to the existing tracking item
   - **Defer / backlog** — only when truly necessary; don't defer planned milestone work lightly
   - **Disagree** / **Unsure** — capture as "Needs discussion"; do not implement speculative behavior
6. Implement "Fix now" items on the fix branch (code/tests/docs), run appropriate checks, and commit with Graphite.
7. Update docs as part of the loop:
   - Update the shared milestone review doc entry with a short "Fix status" note (fixed / deferred / needs discussion).
   - Update the local issue doc (if `issueDocPath` exists) to reflect fixes/decisions.
   - If deferring is unavoidable, add an entry to `deferrals.md` with: what, why, unblock conditions, follow-up suggestion.
   - Capture cross-cutting risks/decisions in `triage.md`.
8. Submit/update the fix branch PR (required) and publish only if safe:
   - Follow `dev-fix-review` gates:
     - If blockers exist (needs-discussion, validation failures, scope drift, stack health issues), do not publish; surface clearly.
     - Otherwise publish the fix PR to close the review loop.
9. Update the milestone doc task for traceability:
   - Add a short note with `fixBranch` and PR URL.
   - Do not mark tasks `[x]` unless implementation is truly complete.
10. Clean up the fix worktree if you created it (follow `git-worktrees`); do not remove worktrees you didn't create.

</step>

<step name="final-handoff">

Summarize:
- Counts: fixed/published, fixed-but-blocked, skipped (no review), skipped (no fix-now items)
- Fix branches created + PR URLs + publish status
- Deferrals added (if any) and where tracked
- Cross-cutting risks/decisions captured in `triage.md`
- Open questions needing human decisions

</step>

</workflow>

Now begin with `identify-milestone-and-review-docs`.
