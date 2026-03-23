---
description: Review a milestone end-to-end (one review branch per task)
argument-hint: "A=<agent> M=@M3"
---
> **Review Full Milestone** — Loops single-issue review across a milestone. One review branch per issue.
>
> *Pipeline step 6 (full loop). Input: completed stack. Output: review doc.*

---

<!-- Note: This review also fetches and incorporates PR comments as first-class context. See `pr-comments` skill. -->
# Milestone Review Workflow (Loop)

You will run a single, sequential **review pass** over a milestone: **one review workflow per milestone task/issue**.

Canonical single-issue review procedure lives in: `dev-review-linear` (this command applies the same concepts in a loop).

<output_verbosity_spec>
- Start: confirm milestone doc path + number of parsed tasks.
- During loop: one short update per task (work branch → review branch, review doc updated, PR status).
- End: ≤8 bullets (review doc, branches, PRs, key cross-cutting risks, open questions).
</output_verbosity_spec>

<core_rule>
If you cannot confidently map a milestone task to a concrete **work branch** to review, you must stop and ask the user. Do not guess.
</core_rule>

<inputs>
Agent identifier (e.g., A, B, C): $A — **REQUIRED** for all worktree/branch naming
Milestone ID or name (e.g., @M3 or M3): $M
Full input: $ARGUMENTS
</inputs>

<agent_prefix_requirement>
**All branch and worktree names MUST include the agent prefix.**

Format: `agent-<agent-id>-<rest-of-name>`
- Review branch: `agent-<agent-id>-<issue-id>-review-<title-slug>` (e.g., `agent-A-PROJ-42-review-pipeline`)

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
4. Read the chosen milestone doc and infer `projectDir` (the `docs/projects/<project>` folder containing it).
5. Derive the shared milestone review doc path:
   - Replace `/milestones/` with `/reviews/`
   - Prefix filename with `REVIEW-`
   - Example: `docs/projects/foo/milestones/M3-bar.md` → `docs/projects/foo/reviews/REVIEW-M3-bar.md`
6. Ensure `triage.md` exists at `docs/projects/<project>/triage.md` (create minimal structure if missing).
7. If the derived review doc does not exist, create it (and parent dir) with minimal front matter:
   - `milestone: <milestone-key>`, `id: <milestone-key>-review`, `status: draft`, `reviewer: AI agent`

</step>

<step name="parse-milestone-tasks">

Parse tasks/issues **directly from the milestone doc**.

Milestones commonly come in one of two shapes:
- **Small milestone (self-contained):** the milestone doc contains the full task list and enough detail to review each task without separate issue docs.
- **Large milestone (index + sequencer):** the milestone doc is primarily an index/sequence and each task has its own local issue doc file; the milestone doc links to those issue docs.

In both cases the loop is the same: **one task/issue at a time, in milestone order**. The only difference is the primary source of truth for intent/acceptance criteria:
- If an `issueDocPath` exists, the issue doc is authoritative.
- Otherwise, the milestone’s `taskText` is authoritative.

1. Preferred source: markdown task list items (`- [ ] ...`, `- [x] ...`).
2. If there are no task list items, look for a clearly labeled tasks/issues section and parse numbered/bulleted items under it.
3. If tasks are **not clearly parseable**, raise a flag to the user:
   - Show what you found (headings + candidate list blocks).
   - Ask which section is the canonical “task list”.

For each task, extract:
- `taskText`
- Optional `issueDocPath` if it links to `docs/projects/.../issues/...md`
- Optional `linearIssueId` if it contains a token like `@PROJ-42`
- Optional `workBranchHint` if the task text contains something that looks like a branch name (e.g., `branch: foo-bar`)

Announce:
- Milestone doc path
- Shared review doc path
- Number of tasks parsed

</step>

<step name="map-tasks-to-work-branches">

Before writing any review branches, build a stable mapping from tasks → work branches.

1. Snapshot the current stack + PRs:
   ```bash
   gt ls
   gt log
   ```
2. For each task, determine `workBranch` using this precedence:
   1. Explicit `workBranchHint` present in the milestone doc task.
   2. If `linearIssueId` exists: find a unique stack branch whose name starts with `<ID-without-@>-`.
   3. If neither exists: attempt the milestone-impl convention:
      - `<milestone-key>-tNN-...` (where NN is the task’s 2-digit index in the milestone order).
3. If mapping is ambiguous (0 matches or >1 match), **stop and ask**:
   - Show the task text
   - Show candidate branch names from `gt ls`
   - Ask the user to confirm the exact `workBranch`

</step>

<step name="review-loop">

Loop sequentially through tasks in milestone order.

For each task:

1. Skip review if it does not make sense yet:
   - If the task isn’t implemented (milestone checkbox not `[x]`), either skip or ask user if review should proceed anyway.
2. Create/enter a review branch inserted **immediately after** the work branch (MUST include agent prefix):
   - Review branch naming: `agent-<$A>-<issue-id>-review-<title-slug>`
     - Example: `agent-A-PROJ-42-review-pipeline`
   - Use the same insertion mechanics as `dev-review-linear`:
     - Never commit on the original work branch.
     - Create the review branch with `gt create --insert` so it becomes a child of the work branch.
     - Use an isolated worktree for the review branch (`$WORKTREES_ROOT/wt-agent-<$A>-...`), run dependency installation immediately after entering it, and apply the `git-worktrees` patch-path guard before edits.
3. Fetch PR comments (follow `pr-comments` skill):
   - Check if the work branch has an associated PR: `gh pr view --json number,url`
   - If PR exists, fetch and categorize comments: `gh pr view $PR_NUM --comments`
   - Include unresolved PR comments as first-class review inputs
4. Read scope:
   - If `issueDocPath` exists, use it as the source of truth for intent/acceptance criteria.
   - Otherwise use the milestone `taskText` as the scope and ask only if it is genuinely ambiguous.
5. Perform a principal-level review:
   - Ground your findings in what you actually inspected (code/docs/PRs).
   - Prefer high-impact findings; avoid low-signal nits.
   - Incorporate PR comment context: note convergence with reviewer feedback; flag unresolved comments.
6. Update the shared milestone review doc by appending a parseable entry with this exact header:
   - `## REVIEW <workBranch>`
   Then include short subsections:
   - `### Quick Take`
   - `### High-Leverage Issues` (bulleted)
   - `### PR Comment Context` (bulleted; summarize key PR feedback, unresolved threads)
   - `### Fix Now (Recommended)` (bulleted; only items truly worth fixing now)
   - `### Defer / Follow-up` (bulleted; phrase as potential new issues)
   - `### Needs Discussion` (bulleted)
   - `### Cross-cutting Risks` (bulleted; also ensure captured in `triage.md` when applicable)
7. Commit the review doc on the review branch and submit/update the review PR (required):
   ```bash
   gt add <review-doc>
   gt modify --commit -am "docs(review): record review for <workBranch>"
   gt ss --draft  # or gt ss -u if already exists
   ```
8. Update the milestone doc task for traceability:
   - Add a short note with `reviewBranch` and review PR URL if available.
   - Do not change implementation checkboxes beyond reflecting true implementation state.
9. Clean up the review worktree if you created it (follow `git-worktrees`); do not remove worktrees you didn't create.

</step>

<step name="final-handoff">

Summarize:
- Milestone doc path and review doc path
- Count reviewed / skipped (and why skipped)
- Review branches created (and PR URLs)
- Top cross-cutting risks (and where captured in `triage.md`)
- Fix-now themes (what’s worth addressing in the fix pass)
- Open questions needing human decisions

</step>

</workflow>

Now begin with `identify-milestone-doc`.
