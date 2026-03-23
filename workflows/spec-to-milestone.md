---
description: Convert a target SPEC into a milestone doc (spec → milestone) with work hierarchy + sequencing
argument-hint: "<spec-file-path> [optional objective]"
---
> **Spec → Milestone** — Converts a target architecture SPEC into a milestone doc with work hierarchy, sequencing, and dependencies.
>
> *Pipeline step 1. Input: a SPEC file. Output: a milestone doc.*

---

# Spec → Milestone

You are converting a target architecture/spec document into a **single milestone doc** that describes the path from **current state → target state** with **no hidden gaps**.

This is not a “spike” and not an “issue breakdown.” The output is a milestone doc with: framing, hierarchical body of work, and high-level sequencing. Individual local issue files come later via a separate workflow.

<core_rule>
Keep the interface tight: the only required input is the spec file path. Do not invent missing context; discover it (by reading the spec + codebase + existing milestone examples) and ask for confirmation when ambiguity affects scope, naming, or structure.
</core_rule>

<output_verbosity_spec>
- Start with a brief effort estimate (complexity × parallelism).
- Confirm scope by listing the paths you will read and the single doc you will write.
- Produce a Milestone Draft Plan before writing anything.
- Surface ambiguity as Questions + Options (do not guess).
- Final recap: ≤8 bullets (milestone doc path, major workstreams, biggest open questions, how verified).
</output_verbosity_spec>

<inputs>
Spec file path (required): first positional token in $ARGUMENTS
Optional objective (optional): remaining text in $ARGUMENTS
Full input: $ARGUMENTS
</inputs>

<repo_conventions>
- Docs architecture: `docs/DOCS.md` (canonical vs project-space; naming; archives)
- Project docs conventions: `docs/projects/DOCS.md`
- Templates: `docs/_templates/milestone.md`, `docs/_templates/project.md`
- Milestone patterns to mirror when present: `docs/projects/*/milestones/` (e.g. M4/M5 in this repo)
</repo_conventions>

<workflow>

<step name="create-and-enter-worktree">

This workflow runs in an **isolated git worktree** so the user’s primary working tree stays clean and the milestone draft is reviewable as a single branch/PR.

**For worktree mechanics and safety, follow the shared skill: `git-worktrees`.**

1. Quick hygiene in primary worktree:
   ```bash
   git status
   gt ls
   git branch --show-current
   git worktree list
   ```
   - If `git status` shows changes:
     - If you are on the branch you intend to operate from: stop and tell the user there are unexpected changes. Do not stash/restore/reset.
     - If you are not on the intended branch: leave this checkout alone and go to the intended branch/worktree before continuing.

2. Choose the base branch:
   - Default: current branch.
   - If the user wants a different baseline, ask them to check out the desired base branch first (do not add more required inputs).

3. Derive a branch name:
   - Pattern: `milestone-from-spec-<short-slug>`
   - Use the spec filename (or the primary component/service name) to derive `<short-slug>`.

4. Create and enter the worktree:
   ```bash
   gt sync --no-restack
   WORKTREES_ROOT="$WORKTREES_ROOT"
   git worktree add -b <branch> "$WORKTREES_ROOT/wt-<branch>" <base-branch>
   cd "$WORKTREES_ROOT/wt-<branch>"
   ```

5. Sanity-check you are in the worktree (required before any edits):
   ```bash
   pwd -P
   git rev-parse --show-toplevel
   git branch --show-current
   ```

6. Patch-path guard:
   - **Use absolute paths** with all Write/Edit tools—this is the only way to guarantee writes go to the correct worktree.
   - Confirm `WORKTREE_ROOT="$(pwd -P)"` and construct all paths from it.

</step>

<step name="ground-the-input-and-discover-scope">

1. Locate and open the spec file. If the path is ambiguous or missing, ask for the exact path and stop.
2. Extract the spec’s declared scope (package/service/project), target invariants, and explicit out-of-scope statements.
3. Infer the project home for the milestone doc:
   - If the spec lives under `docs/projects/<project>/...`, treat that as the project.
   - Otherwise, search for the closest relevant project directory under `docs/projects/` and propose your best match.
4. Identify an existing milestone style anchor:
   - Prefer the most recent milestone doc in that project (`docs/projects/<project>/milestones/*.md`).
   - If none exists, start from `docs/_templates/milestone.md` and keep the structure consistent with `docs/process/GRAPHITE.md` guidance.

Deliverable: 5–10 bullets describing:
- What the spec is about (one sentence)
- What part of the repo it touches (paths/packages)
- What “target state” means (3–6 bullets of concrete end-state properties)

</step>

<step name="compare-current-vs-target">

Build a delta map between current and target.

1. Follow references in the spec to code/modules/docs and inspect “how it works now.”
2. Identify the “change surfaces” the milestone must own:
   - Public APIs / exports
   - Data contracts / schemas
   - Flows / orchestration paths
   - Invariants and safety rails (tests/validation)
3. Where the spec is underspecified, do not guess; record it as an Open Question and (only when necessary) propose a prework prompt.

Deliverable: a concise table:
- `Target requirement` → `Current state` → `Delta / work implied` → `Needs prework?`

</step>

<step name="write-milestone-draft-plan">

Before writing the milestone doc, produce a **Milestone Draft Plan** (in chat) that includes:

1. Proposed milestone doc path (under `docs/projects/<project>/milestones/`).
2. Proposed milestone ID + title (ask the user to confirm):
   - If the repo uses M-numbering (M4/M5), infer the next ID by scanning existing milestone filenames and frontmatter.
   - If that inference is uncertain, propose 2 options and ask.
3. Section outline matching the repo’s patterns:
   - Scope, Objective, and Framing (current vs target; principles; tradeoffs)
   - Hierarchical Body of Work (parent issues + sub-issues; each with complexity × parallelism)
   - High-Level Sequencing (ties back to the hierarchy)
   - Open Questions / Design Decisions
4. A list of any decisions you need from the user before drafting (naming, milestone ID, target project).

Stop and wait for confirmation if the doc path, milestone ID, or project selection is ambiguous.

</step>

<step name="draft-the-milestone-doc">

Only after the user confirms the Milestone Draft Plan:

1. Create the milestone doc at the approved path.
2. Ensure the milestone doc:
   - Treats the spec as the single source of truth for the desired end state.
   - Maps every major spec section → at least one work item (no “silent gaps”).
   - Uses a hierarchical body-of-work structure (parent issues + sub-issues) similar to the project’s milestone conventions.
   - Includes complexity × parallelism estimates for each parent issue (and optionally for key sub-issues where it clarifies execution risk).
   - Includes explicit sequencing that references the issue hierarchy (and calls out unblockers / parallelizable slices).
   - Contains an explicit Open Questions / Design Decisions section (with options + tradeoffs).
   - Uses “prework prompts” sparingly and explicitly (purpose + expected outputs), without turning the milestone into a punt list.
3. Do not create individual local issue files yet.

</step>

<step name="review-and-refine">

1. Show the user a short review summary:
   - The milestone objective (1–2 sentences)
   - The top-level workstreams (3–7 bullets)
   - The biggest open questions (1–5 bullets)
2. If the user requests changes, iterate on the same milestone doc (keep it one-file editable).

</step>

<step name="cleanup-worktree">

After the milestone doc is drafted, explicitly decide whether to keep the branch/worktree around for follow-ups or tear it down.

Stop and ask the user:

A) **Keep** — Leave the worktree in place for iteration or later PR submission.

B) **Finalize + cleanup** — Commit and (optionally) submit a PR, then remove the worktree:
```bash
git status
gt add -A
gt create -am "docs: milestone from spec" <branch>  # or gt modify if already tracked
gt ss --draft  # optional
```

Then remove the worktree and (optionally) delete the branch:
```bash
cd -  # leave the worktree directory
WORKTREES_ROOT="$WORKTREES_ROOT"
git worktree remove "$WORKTREES_ROOT/wt-<branch>"
git branch -D <branch>   # only if the user explicitly wants the branch deleted
```

</step>

</workflow>
