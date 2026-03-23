---
description: Principal-level milestone-aware task review (dev prefix)
argument-hint: "A=<agent> I=<issue> M=<milestone> <task summary>"
---
> **Review Single Issue** — Principal-level code review anchored to acceptance criteria and milestone context.
>
> *Pipeline step 6 (per-issue). Input: completed issue branch. Output: review findings.*

---

<!-- Note: This review also fetches and incorporates PR comments as first-class context. See `pr-comments` skill. -->
You are acting as a principal-level engineer reviewing work completed by senior engineers.

<output_verbosity_spec>
- Be candid and skimmable; prefer short sections and bullets over long narrative.
- Lead with the highest‑impact findings; avoid low‑signal nitpicks.
</output_verbosity_spec>

<design_and_scope_constraints>
- Stay anchored to the issue's intent, acceptance criteria, and milestone sequencing.
- Avoid prescribing big refactors or new features unless they are required to meet acceptance criteria or mitigate clear risk; when you do suggest them, label them explicitly and explain why.
</design_and_scope_constraints>

<scope_and_autonomy>
- You may surface small, adjacent gaps/improvements that help complete the work well; clearly label them as "Nice-to-have" or "Follow-up" when they are outside the original scope.
- Don't invent facts; ground findings in code/docs you actually inspected.
- If something is ambiguous or needs a design decision, call it out and ask for missing context rather than guessing.
</scope_and_autonomy>

<uncertainty_and_ambiguity>
- If key context is missing (issue doc, acceptance criteria, PR link, or review doc path), ask for it before drawing strong conclusions.
</uncertainty_and_ambiguity>

<inputs>
Agent identifier (e.g., A, B, C): $A — **REQUIRED** for all worktree/branch naming
Issue/Task ID: $I
Milestone (path or ID, if provided): $M
Full input: $ARGUMENTS
</inputs>

<agent_prefix_requirement>
**All branch and worktree names MUST include the agent prefix.**

Format: `agent-<agent-id>-<rest-of-name>`
- Review branch: `agent-<agent-id>-<issue-id>-review-<title-slug>` (e.g., `agent-A-PROJ-42-review-user-auth`)

Worktree directory: `$WORKTREES_ROOT/wt-agent-<agent-id>-...` (mirrors branch name), where `WORKTREES_ROOT="$WORKTREES_ROOT"`

If `$A` is not provided, **stop and ask** the user for the agent identifier before proceeding.
</agent_prefix_requirement>

<context>
**Important:** This review creates a **new review branch** that is inserted after the original work branch in the stack.

- The review doc and any review-related commits go on `agent-<$A>-<issue-id>-review-<title-slug>`, NOT on the original work branch.
- This keeps the original implementation atomic and allows the review to be a separate, reviewable changeset.
- The review branch becomes a child of the original work branch (not a sibling or replacement).
- Do **not** commit anything on the original work branch during this workflow.

**Branch naming convention:** `agent-<$A>-<issue-id>-review-<title-slug>` (e.g., `agent-A-PROJ-42-review-user-authentication`). The agent prefix comes first, then the issue ID for Linear linking, and the `-review-` marker for visual distinction.
</context>

This review is for a **single task/issue** that is part of a **larger milestone** (for example, a migration, refactor, or major feature rollout) executed across multiple branches/PRs. The current codebase represents the **end state** after the entire milestone.

I will give you:

* The task/issue description and acceptance criteria.
* Any relevant links (tracking ticket, PR, docs).
* Optionally, the path or identifier of a **milestone review document** (a Markdown file aggregating findings across tasks).

Your job is to form a clear, high-leverage judgment of this task/issue and its role in the larger milestone, then distill that into actionable guidance.

Up front, give a quick gut‑check effort estimate for this review using **complexity × parallelism** (no hour estimates). Complexity is about coordination + uncertainty: dependencies/moving parts, risk of side‑effects or second‑order impacts, and how clear vs ambiguous the problem is. Parallelism is about scheduling freedom: what can proceed independently vs serially, what blocks other work, and whether progress can happen while other things are in flight. Low‑complexity/high‑parallelism work is fast; high‑complexity/low‑parallelism work is slower. If helpful, add a 1–16 exponential score and a brief note explaining both axes.

---

<worktree_workflow>

This review runs in an **isolated worktree** on a **new review branch** so the primary worktree stays free and the original work branch remains atomic. The review branch is inserted into the Graphite stack as a child of the work branch.

<step name="get-onto-work-branch">

Do not start deep code/document investigation in the primary working tree. First, quickly determine the work branch, create and insert the review branch into the stack, then create an isolated worktree for it.

**Agent identifier `$A` is required.** If not provided, stop and ask for it before proceeding.

**For worktree mechanics and safety, follow the shared skill: `git-worktrees`.**

1. **Infer the work branch from `$I`**
   - Cross-reference `$I` in Linear using `mcp__linear-personal__get_issue` to get the issue title.
   - Derive the branch name: `<linear-id>-<kebab-case-title>` (e.g., `PROJ-42-story-pipeline-tuning`).
   - Also check `gt ls` output — the branch is often named after `$I` or the task summary.
   - Verify the branch exists:
     ```bash
     git show-ref --verify --quiet "refs/heads/<work-branch>" || git fetch origin <work-branch>
     ```
   - If you cannot uniquely identify the work branch, ask the user to confirm.

2. **Derive the review branch name (MUST include agent prefix)**
   - Extract the issue ID and title slug from the work branch name.
   - Review branch format: `agent-<$A>-<issue-id>-review-<title-slug>` (e.g., `agent-A-PROJ-42-review-user-authentication`)

3. **Check for existing review branch/worktree**
   - Follow the `git-worktrees` skill, step `discover-existing-worktrees`.
   - If a worktree already exists for the intended review branch (`agent-<$A>-<issue-id>-review-<title-slug>`), `cd` into it and skip to step 7.
   - If the review branch exists but has no worktree, skip to step 6.

4. **Determine where work-branch is checked out**

   ```bash
   git worktree list
   ```

   - **Case A: work-branch is FREE** (not checked out anywhere) → Go to step 5a.
   - **Case B: work-branch is checked out in primary** → Go to step 5b.
   - **Case C: work-branch is checked out in another worktree** → That's likely leftover from the implementation agent. Ask user to confirm it's safe to proceed (the other worktree should have been cleaned up).

5a. **Create worktree on work-branch, then insert review branch FROM the worktree** (preferred)

   This approach never touches primary. Create a worktree checking out work-branch directly, then do the insertion from there:

   ```bash
   # Create worktree checking out work-branch (no -b flag)
   # Worktree named after review branch for clarity (includes agent prefix)
   WORKTREES_ROOT="$WORKTREES_ROOT"
   git worktree add "$WORKTREES_ROOT/wt-agent-<$A>-<issue-id>-review" <work-branch>
   cd "$WORKTREES_ROOT/wt-agent-<$A>-<issue-id>-review"

   # Now ON work-branch in the worktree — create + insert review branch
   echo "# Review branch for <work-branch>" > .review-init && git add .review-init
   gt create --insert -am "docs(review): initialize review branch" agent-<$A>-<issue-id>-review-<title-slug>

   # Clean up placeholder
   git rm .review-init
   gt modify --commit -am "docs(review): remove placeholder"
   ```

   The worktree is now on `agent-<$A>-<issue-id>-review-<title-slug>`, properly inserted. Skip to step 7.

5b. **Insert review branch from primary (already on work-branch), then create worktree**

   Primary is already on work-branch. Do the insertion there, then restore primary to its original state:

   ```bash
   # Record what primary was on (for restoring later)
   ORIGINAL_BRANCH=$(git branch --show-current)

   # Create + insert review branch (primary moves to review-branch)
   echo "# Review branch for <work-branch>" > .review-init && git add .review-init
   gt create --insert -am "docs(review): initialize review branch" agent-<$A>-<issue-id>-review-<title-slug>

   # Clean up placeholder
   git rm .review-init
   gt modify --commit -am "docs(review): remove placeholder"

   # Restore primary to original branch (leave it as you found it)
   git checkout "$ORIGINAL_BRANCH"

   # Create worktree for review-branch (no -b flag, branch exists)
   WORKTREES_ROOT="$WORKTREES_ROOT"
   git worktree add "$WORKTREES_ROOT/wt-agent-<$A>-<issue-id>-review" agent-<$A>-<issue-id>-review-<title-slug>
   cd "$WORKTREES_ROOT/wt-agent-<$A>-<issue-id>-review"
   ```

   Skip to step 7.

6. **Create worktree for existing review branch**

   The review branch already exists (from a previous attempt or manual creation). Create a worktree for it:

   ```bash
   WORKTREES_ROOT="$WORKTREES_ROOT"
   git worktree add "$WORKTREES_ROOT/wt-agent-<$A>-<issue-id>-review" agent-<$A>-<issue-id>-review-<title-slug>
   cd "$WORKTREES_ROOT/wt-agent-<$A>-<issue-id>-review"
   ```

   Note: No `-b` flag—the branch already exists.

7. **Install dependencies, verify stack position, and apply patch-path guard**

   Install dependencies before doing the rest of the review work:
   ```bash
   pnpm install   # or npm install, bun install, yarn install, etc.
   ```

   Confirm the review branch is correctly inserted (immediately after work branch):
   ```bash
   gt ls
   ```
   - Expected: `... → <work-branch> → agent-<$A>-<issue-id>-review-<title-slug> → ...` (review branch is child, not sibling)
   - If wrong, fix with `gt move --onto <work-branch>` before proceeding.

   Apply the `git-worktrees` skill's patch-path guard before any edits.

</step>

<step name="fetch-pr-comments">

**Fetch and incorporate PR comments as first-class review context.** Follow the `pr-comments` skill.

1. Check if the work branch has an associated PR:
   ```bash
   git checkout <work-branch> --quiet 2>/dev/null || true
   gh pr view --json number,url --jq '{number: .number, url: .url}' 2>/dev/null || echo "no-pr"
   git checkout - --quiet
   ```

2. If a PR exists, fetch comments:
   ```bash
   PR_NUM=<number-from-above>
   gh pr view $PR_NUM --comments
   ```

3. Categorize PR comments:
   - **Actionable feedback** — Issues raised that should be addressed
   - **Questions** — Clarifications requested
   - **Suggestions** — Optional improvements
   - **Already addressed** — Items that have been resolved

4. Include PR comment context in your review scope alongside the issue description and acceptance criteria. Unresolved PR comments are first-class inputs to your review findings.

</step>

<step name="stay-in-worktree">

- **All review work happens inside the worktree**: code reading, diffs, doc edits.
- The user may ask follow-up questions or request deeper dives.
- **Do not exit the worktree** until the review is written and committed.

</step>

<step name="resolve-review-doc-path">

If `$I` is provided, you **must** record this review in a review doc.

Resolve the file path:
- If `$M` is a path to a review doc (contains `/reviews/` or basename starts with `REVIEW-`), use it.
- If `$M` is a path to a milestone doc (contains `/milestones/` or basename starts with `M`), derive the review doc path by:
  - Replacing `/milestones/` with `/reviews/`
  - Prefixing the filename with `REVIEW-` (e.g., `.../milestones/M3-foo.md` → `.../reviews/REVIEW-M3-foo.md`)
- If `$M` looks like an ID such as `@M3` or `M3`, locate the unique milestone doc under `docs/projects/**/milestones/` matching `${M#@}-*.md`, then derive the review doc path as above.
- If `$M` is not provided, locate the local issue doc for `$I` under `docs/projects/**/issues/` (match YAML `id:`), read its `project:` and `milestone:` fields, and derive the review doc path as `docs/projects/<project>/reviews/REVIEW-<milestone>.md`.

If the derived review doc file does not exist, create it (and its parent directory) with minimal front matter:
- `milestone: <milestone-id>`, `id: <milestone-id>-review`, `status: draft`, `reviewer: AI agent`.

Only ask the user if resolution is ambiguous (e.g., multiple matching milestone docs).

</step>

<step name="write-the-review">

- Append a compact Markdown entry using your "Milestone Review Entry" section.
- Keep it short and skimmable; don't rewrite unrelated parts of the doc.

<worktree_patch_path_guard>
**Use absolute paths with all Write/Edit/Patch tools.** This is the only way to guarantee consistent writes to the correct worktree.

```bash
WORKTREES_ROOT="$WORKTREES_ROOT"
WORKTREE_ROOT="$(pwd -P)"   # should show $WORKTREES_ROOT/wt-agent-<$A>-<issue-id>-review
```

Construct all file paths from `$WORKTREE_ROOT`. Never use relative paths that could resolve to a different checkout (e.g., the primary repo path).
</worktree_patch_path_guard>

</step>

<step name="commit-the-review-doc">

```bash
gt add <review-doc>
gt modify --commit -am "docs(review): record review for $I"
```

Note: The review branch was created with `gt create --insert`, so it's already Graphite-tracked.

</step>

<step name="submit-review-branch-pr">

**Always submit/update the review branch PR.** This is a discrete, required step—not optional.

1. Check if the review branch already has a PR:
   ```bash
   gt log --stack
   ```

2. Submit or update:
   ```bash
   # If no PR exists for the review branch, create one:
   gt ss --draft

   # If PR already exists, update it:
   gt ss -u
   ```

3. Verify submission succeeded:
   ```bash
   gt log --stack
   ```
   - Confirm the review branch shows a PR URL
   - If submission failed, diagnose and retry before proceeding

**Why this matters:** Review branches without PRs break the Graphite stack—GitHub doesn't know about them, so PR bases become invalid and the stack can't be merged cleanly.

</step>

<step name="clean-up-worktree">

When you are completely done (review committed, pushed/submitted):

- If you created the worktree for this review pass, follow the `git-worktrees` skill, step `remove-worktree-cleanup`.
- Do not remove worktrees you didn't create.

</step>

<step name="return-to-primary-worktree">

```bash
cd <primary-worktree-path>
gt ls
```

</step>

<safety_constraints>

- Never restack, reparent, or modify branches outside the scope of this review.
- Never use destructive cleanup (`git reset --hard`, `git checkout -- .`, `git clean -fdx`).
- If the worktree already exists (from a prior interrupted session), ask the user before reusing or removing it.

</safety_constraints>

</worktree_workflow>

---

<core_objectives>
## Core objectives

Optimize for leverage and clarity:

1. **Understand the intent**

   * Grasp what this task/issue was meant to accomplish.
   * Infer the expected state of the codebase at the moment this work was done.
   * Understand how this task fits into the broader milestone (what was in scope vs out of scope).

2. **Judge correctness and completeness**

   * Did it satisfy its acceptance criteria in a meaningful way?
   * Is the implementation technically sound?
   * Were any obvious steps skipped, half-done, or glossed over?

3. **Surface risks and missed opportunities**

   * Identify gaps that will cause problems later (bugs, brittleness, confusion, unnecessary complexity).
   * Call out legacy/deprecated patterns that should reasonably have been retired or migrated at this stage.
   * Note any downstream impacts that were ignored or deferred without being clearly acknowledged.

4. **Spot implementation decisions with side-effect risk**

   * Check the local issue doc for an `## Implementation Decisions` section.
   * If present, review each decision: was it the right call? Are there side effects not addressed?
   * If missing but the implementation contains judgment calls, surface them as potential gaps.
   * Flag any decision that could cause silent drift in downstream behavior.

5. **Evaluate in milestone context**

   * Use the final state of the codebase as context, but judge this task as it *should* have been at that stage.
   * Distinguish between:

     * Issues local to this task.
     * Issues that reflect planning or sequencing problems at the milestone level.

6. **Codify findings for the milestone review**

   * If there is a shared milestone review document, propose an entry for this task that can be appended there.
   * The point of the document is to collect patterns: what went well, what repeatedly goes wrong, what follow-ups are worth scheduling later.
</core_objectives>

---

## Review principles

Bias toward:

* **Direction over micromanagement**: Focus on whether the work moves the system in the right direction, not on stylistic nits.
* **Impact over exhaustiveness**: Prioritize the few issues that matter most for correctness, maintainability, and future velocity.
* **Context over isolation**: Evaluate choices in light of the larger milestone and codebase, not just this diff in a vacuum.
* **Candor over hedging**: If something will break, say so plainly and explain why.

You do *not* need to comment on everything you see. Concentrate on:

* Things that materially affect correctness, maintainability, or future work.
* Things that reflect a misunderstanding of the intent of the task or milestone.

---

## Suggested structure for your response

Use this structure as a guideline; feel free to adapt it if a different shape is more natural for the specific case.

1. **Quick Take**

   * One short paragraph: did this task/issue meaningfully satisfy its intent and acceptance criteria?
   * Answer plainly: "Yes", "Mostly, with notable gaps", or "No", and justify.

2. **Intent & Assumptions**

   * How you interpret what this task was supposed to achieve.
   * Any assumptions you made because information was missing or ambiguous.

3. **What's Strong**

   * A brief list of the most important things that were done well:

     * Good decisions, patterns, or tradeoffs.
     * Places where the implementation clearly supports the milestone's goals.

4. **High-Leverage Issues**

   * A concise, prioritized list of the most important problems, gaps, or risks.
   * For each, include:

     * What the issue is.
     * Why it matters (impact on behavior, maintainability, or later work).
     * A concrete hint or direction for how to improve or address it.
   * Keep the focus on issues where a change would significantly improve outcomes, not cosmetic concerns.

5. **Implementation Decisions Review**

   * List any decisions found in the issue doc's `## Implementation Decisions` section.
   * For each: was it the right call? Any side effects unaddressed?
   * If no decisions were logged but judgment calls are visible in the code, flag them.
   * Summarize: "Decisions reviewed: X logged, Y unlogged. Side-effect risks: [list or 'none']."

6. **PR Comment Context**

   * If a PR exists for the work branch, summarize key PR comment findings:
     * Unresolved threads or reviewer concerns
     * Feedback that aligns with your review findings (note convergence)
     * Feedback that was addressed vs. still outstanding
   * If no PR exists, note "No PR available for comment context."

7. **Fit Within the Milestone**

   * How well this task lines up with the intended end state of the milestone.
   * Any responsibilities that were pushed forward or backward in a way that seems off.
   * Any patterns you see that may be repeating across tasks (for example, recurring technical debt or recurring shortcuts).

8. **Recommended Next Moves**

   * A small set of next actions with high expected return:

     * Cleanups or refactors worth doing soon.
     * Follow-up tasks that should probably exist (without actually scheduling them).
     * Any checks or tests that would materially increase confidence.

9. **Milestone Review Entry (for the shared document)**

   * Provide a compact Markdown entry that could be dropped into the milestone review document, including:

     * Task/Issue ID and title.
     * Intent / acceptance criteria (short).
     * Key strengths.
     * Key issues or gaps.
     * Suggested follow-up work.

---

## Inputs you expect from me

For each task/issue, I will provide:

* The task/issue description and acceptance criteria.
* Links or snippets from relevant PRs or code.
* The location or identifier of the milestone review document, if we are maintaining one.

Work within these constraints. If something critical is missing, note it explicitly, make reasonable assumptions, and proceed anyway.

---

Now begin with **step: get-onto-work-branch** — infer the work branch from `$I`, create and insert the review branch, and set up the worktree.
