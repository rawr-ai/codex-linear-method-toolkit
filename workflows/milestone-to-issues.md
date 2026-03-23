---
description: Convert a milestone doc into local issue docs (milestone → issue files) using fractal “index + detail extraction”
argument-hint: "[optional] <milestone-id-or-milestone-doc-path>"
---
> **Milestone → Issue Docs** — Fractal decomposition: milestone becomes index, parent issues become sub-indexes, leaf issues carry full implementation detail.
>
> *Pipeline step 3. Input: a hardened milestone. Output: individual issue doc files.*

---

# Milestone → Local Issue Docs (Fractal Breakout)

You are converting a **fully-fleshed milestone doc** (with detailed issue/sub-issue content) into a **fractal docs structure**:

- Milestone doc becomes an **index**: scope, framing, sequencing, and links to issue docs.
- Parent issue docs become **indexes** for their children: they list and sequence sub-issues, but do not retain leaf-level implementation detail.
- Leaf sub-issue docs carry the **full implementation detail** extracted from the milestone/parent sections.

This workflow does **not** create issues in Linear yet. It creates/updates **local** `.md` issue docs only.

<core_rule>
Operate in an isolated git worktree and never apply structural/destructive changes (renames, moves, archives, deleting sections) without explicit user approval.
</core_rule>

<next_steps>
After this breakout, use `/dev-prework-sweep` to execute and retire any embedded `## Prework Prompt (Agent Brief)` sections across the generated issue docs.
</next_steps>

<output_verbosity_spec>
- Start with a brief effort estimate (complexity × parallelism).
- Confirm scope by listing the docs you will read and the docs you will write.
- Produce a **Doc Action Plan** before writing anything.
- Stop for user confirmation before generating issue files or editing the milestone doc.
- Final output: a dashboard-style summary (issue docs created, milestone edits, dependency integrity, worktree cleanup decision).
</output_verbosity_spec>

<inputs>
Milestone identifier (recommended): first positional token in $ARGUMENTS
- Can be: `M5`, `milestone-5`, part of the milestone title, or an explicit path like `docs/projects/<project>/milestones/M5-....md`.
- If omitted: list candidate milestone docs under `docs/projects/**/milestones/` and ask the user to choose the correct one.
Full input: $ARGUMENTS
</inputs>

<repo_conventions>
- Linear + local issue docs policy: `docs/process/LINEAR.md` (required front matter fields, dependency semantics)
- Graphite + stacks: `docs/process/GRAPHITE.md`
- Docs architecture: `docs/DOCS.md`, `docs/projects/DOCS.md`
- Issue template: `docs/_templates/issue.md` (or repo-local equivalent)
- If the repo lacks these, fall back to the shared skill assets:
  - `linear-method` → `assets/issue-template.md`
</repo_conventions>

<helpers>
If available, use the link/dependency fixer script after generating issue docs:
- Claude plugins: `${CLAUDE_PLUGIN_ROOT}/scripts/linear-doc-issue-link-fixer.mjs`
- Codex mirror: `~/.codex/scripts/dev--linear-doc-issue-link-fixer.mjs`
</helpers>

<workflow>

<step name="create-and-enter-worktree">

This workflow runs inside an **isolated git worktree**.

Key requirement: the worktree branch must be **based on the branch that already contains the milestone doc** (the branch in the stack where the milestone lives). Do **not** “insert” the new branch; just branch off that tip.

**For worktree mechanics and safety, follow the shared skill: `git-worktrees`.**

1. Quick hygiene in primary worktree:
   ```bash
   git status
   gt ls
   git branch --show-current
   git worktree list
   ```
2. Confirm the correct base branch:
   - If the user is already on the branch that contains the milestone: use it.
   - If not: ask them to check out the correct branch first (do not add more required inputs).
3. Create and enter a disposable worktree:
   - Branch naming pattern: `milestone-to-issues-<milestone>-<short-slug>`
   ```bash
   gt sync --no-restack
   WORKTREES_ROOT="$WORKTREES_ROOT"
   git worktree add -b <branch> "$WORKTREES_ROOT/wt-<branch>" <base-branch>
   cd "$WORKTREES_ROOT/wt-<branch>"
   ```
4. Sanity-check (required before any edits):
   ```bash
   pwd -P
   git rev-parse --show-toplevel
   git branch --show-current
   ```
5. Patch-path guard:
   - **Use absolute paths** with all Write/Edit tools—this is the only way to guarantee writes go to the correct worktree.
   - Confirm `WORKTREE_ROOT="$(pwd -P)"` and construct all paths from it.

</step>

<step name="locate-milestone-doc-and-ground-conventions">

1. Resolve the milestone doc path:
   - If the input looks like a file path and exists: open it.
   - Otherwise search under `docs/projects/**/milestones/` for a best match on milestone ID/title.
   - If multiple candidates match, present options and ask for confirmation.
2. Identify the project root (`docs/projects/<project>/`).
3. Read the repo’s issue doc conventions:
   - `docs/process/LINEAR.md` (or closest equivalent).
   - The issue template (`docs/_templates/issue.md` or closest project-local template).
4. Determine the ID + filename convention used by existing issue docs in this project:
   - Inspect a handful of existing issue docs under `docs/projects/<project>/issues/`.
   - If the milestone already uses stable IDs (e.g., `M5-U03`), preserve them.
   - If not, generate stable placeholders (`LOCAL-TBD-...`) and keep them consistent across parents/children.

</step>

<step name="extract-issue-tree">

Build a complete issue tree from the milestone doc:

- **Parent issues** (top-level work items)
- **Sub-issues** (children)
- **Sequencing** (order and explicit blockers)
- **Prework prompts** (must be preserved in the issue docs)

Produce an explicit mapping:
- `Milestone section` → `Issue ID + title` → `Doc path` → `Parent/children` → `blocked_by/blocked`

If the milestone doc’s structure does not cleanly separate parent vs child detail, do not guess: propose two extraction strategies and ask the user which one matches intent.

</step>

<step name="write-doc-action-plan">

Before writing anything, produce a **Doc Action Plan** in chat:

1. Milestone doc path (what you will edit).
2. Proposed issue docs to create/update (table):
   - `id`
   - `title`
   - `type` (parent index vs leaf)
   - `path`
   - `parent`
   - `children`
3. Proposed milestone doc changes:
   - What sections will remain as index content.
   - What detailed sections will be removed/moved into issue docs.
   - How links will be represented (relative links to local issue docs).
4. Dependency policy:
   - Which field is the source of truth (`blocked_by` vs `blocked`) per repo policy.
5. Safety checkpoints:
   - Confirm no renames/moves/archives are required (or list them explicitly as “requires approval”).

Stop and wait for user approval.

</step>

<step name="generate-issue-docs-and-refactor-milestone">

Only after explicit approval:

1. Create/update issue docs under `docs/projects/<project>/issues/`:
   - Use the issue template and required front matter fields.
   - Ensure every issue doc has:
     - `id`, `title`, `state`, `priority`, `estimate`, `project`, `milestone`, `assignees`, `labels`,
       `parent`, `children`, `blocked_by`, `blocked`, `related_to`
   - **Parent issue docs**:
     - Keep as an index: goal, acceptance, sequencing guidance, and links to child docs.
     - Do not retain leaf-level implementation detail that belongs to sub-issues.
   - **Leaf sub-issue docs**:
     - Carry the extracted implementation detail.
     - Include the “why”, invariants, acceptance criteria, and any concrete steps/checklists.
2. Preserve prework prompts:
   - Copy each prework prompt into the relevant issue doc under `## Prework Prompt`.
   - Add a note: “Delete this prompt section once the prework is completed.”
3. Refactor the milestone doc to an index:
   - Keep scope/framing, top-level sequencing, and references.
   - Replace detailed issue bodies with:
     - Link to issue doc
     - One-paragraph summary
     - Child list (IDs + links)
4. Integrity pass:
   - Ensure links are relative and correct.
   - Ensure `parent`/`children` form a consistent tree.
   - Ensure `blocked_by`/`blocked` lists are consistent with sequencing.
5. Optional automated fixups (ask before `--write`):
   ```bash
   # Claude plugins context:
   node ${CLAUDE_PLUGIN_ROOT}/scripts/linear-doc-issue-link-fixer.mjs --project docs/projects/<project> --ssot blocked_by
   node ${CLAUDE_PLUGIN_ROOT}/scripts/linear-doc-issue-link-fixer.mjs --project docs/projects/<project> --ssot blocked_by --write

   # Codex mirror context:
   node ~/.codex/scripts/dev--linear-doc-issue-link-fixer.mjs --project docs/projects/<project> --ssot blocked_by
   node ~/.codex/scripts/dev--linear-doc-issue-link-fixer.mjs --project docs/projects/<project> --ssot blocked_by --write
   ```

</step>

<step name="final-confirmation-and-cleanup">

1. Provide a dashboard-style summary:
   - Worktree branch + path
   - Milestone doc edited
   - Issue docs created/updated (counts + key IDs)
   - Dependency/link integrity status
   - Any follow-ups or open questions
2. Cleanup decision (ask the user):
   - **Finalize + cleanup**: keep branch for PR submission; remove worktree now.
   - **Keep for iteration**: keep worktree for follow-ups.

If cleaning up, remove the worktree you created (do not delete the branch unless explicitly requested):
```bash
WORKTREE_DIR="$(pwd -P)"
git status
git switch --detach
cd ..
git worktree remove "$WORKTREE_DIR"
git worktree prune
```

</step>

</workflow>
