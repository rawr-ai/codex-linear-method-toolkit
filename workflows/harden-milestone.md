---
description: Expand and harden a milestone doc with per-issue acceptance criteria, scope boundaries, verification, implementation guidance, and prework prompts
argument-hint: "[optional] <milestone-id-or-milestone-doc-path>"
---
> **Harden Milestone** — Expands every issue with verifiable acceptance criteria, scope boundaries, verification steps, and prework prompts. The highest-leverage step — tight hardening enables hours of autonomous execution.
>
> *Pipeline step 2. Input: a milestone doc. Output: the same doc, hardened.*

---

# Harden Milestone (Expand + De-Ambiguate)

You are systematically **hardening** an existing milestone doc so that every issue inside it is well-defined enough for:
1. Breaking out into standalone local issue docs (`/dev-milestone-to-issues`)
2. Having its prework prompts executed by the sweep agent (`/dev-prework-sweep`)
3. Being picked up by an implementer with minimal back-and-forth

This is **not** about changing scope or rewriting the milestone's objective. It's about making implicit things explicit and ensuring each work item has the structure needed for clean execution.

<core_rule>
Operate in an isolated git worktree. Do not modify archived docs unless explicitly asked. Do not change the milestone's scope, objective, or issue hierarchy—only expand/harden what's already there. When in doubt, add a prework prompt rather than guessing.
</core_rule>

<semantic_preservation>

Your job is strictly to:
- **Surface and make things explicit** — bring hidden assumptions into the open
- **Harden what's already there** — add structure, verifiability, and clarity
- **Add what is missing** — acceptance criteria, scope boundaries, verification, guidance
- **Expand and clarify existing content** — flesh out sparse descriptions with concrete details

Your job is **never** to:
- **Change what is being done** — preserve the fundamental goals and semantics
- **Change how it is being done** — preserve essential implementation approaches
- **Make decisions or disambiguate on your own** — if something is unclear, surface it as an open question or prework prompt rather than silently resolving it
- **Encode silent assumptions** — do not bake in decisions that are not directly aligned with, or clearly sanctioned by, the user or the existing specification

**Lean clearly toward preserving intent.** When you encounter ambiguity, your default should be to flag it explicitly (as an open question or prework prompt) rather than "helpfully" deciding on the user's behalf. The milestone author chose their words for a reason; your role is to make those words actionable, not to reinterpret them.

</semantic_preservation>

<milestone_coherence>

By the end of hardening, the milestone as a whole should read as **one complete, cohesive, internally consistent unit of forward progress**. It should:
- Represent several complete slices of work that meaningfully change the system's behavior, instrumentation, design, or experience
- Never leave the codebase in a non-working state at any slice boundary
- Be logically reviewable by an outside observer (human or agent)

As you harden, also **review the milestone holistically** for:
- **Internal consistency:** Do issues reference each other correctly? Do scope boundaries align?
- **Completeness:** Are there glaring gaps between issues? Work that's assumed but not captured?
- **Coherence:** Does the sequencing make sense? Do the slices build toward the objective?
- **Safety:** Could any intermediate state leave the system broken?

Surface issues, problems, gaps, or unaddressed considerations:
- **Primary method:** Harden and refine the milestone's scope/structure so it's clear and well-shaped
- **Secondary method:** Add explicit Open Questions or notes for the user
- **Last resort:** Add a dedicated "Coherence Review Notes" section at the bottom of the milestone

</milestone_coherence>

<presentation_discipline>

Agents must not lump vague concepts together. Be **very specific** when referencing:
- Files and paths
- Code entities (functions, types, modules)
- Concepts and ideas
- Prior art and paper trail references

That specificity must **not be buried in dense prose**. Use formatting to separate layers:

**Layer 1: Narrative** — prose, concepts, theory, nuance, explanation (the "why")
**Layer 2: Precision** — exact requirements, directions, implementation details (the "what")

These layers should be:
- **Visually separated** — use headings, code blocks, YAML, bullet lists
- **Co-located** — explanation near the precise instructions it's about
- **Loosely coupled** — narrative provides context, precision provides actionability

Example of what NOT to do:
```markdown
The adapter should expose Voronoi utilities through getVoronoiUtils() which returns the
engine implementation in Civ7Adapter and a deterministic pure-TS implementation in MockAdapter,
replacing the current globalThis.VoronoiUtils probing pattern in plates.ts.
```

Example of proper separation:
```markdown
### Replace globalThis.VoronoiUtils with explicit adapter capability

The foundation layer currently probes `globalThis.VoronoiUtils`, which makes correctness
depend on ambient runtime state. This should become an explicit adapter capability.

**Contract change:**
- Add `getVoronoiUtils(): VoronoiUtilsInterface` to `EngineAdapter`
- `Civ7Adapter`: returns engine implementation
- `MockAdapter`: returns deterministic pure-TS implementation

**Files:**
```yaml
files:
  - path: $CORE/src/foundation/plates.ts
    notes: Remove globalThis probing; call adapter.getVoronoiUtils()
  - path: $CORE/src/adapters/engine-adapter.ts
    notes: Add getVoronoiUtils() to interface
```
```

</presentation_discipline>

<output_verbosity_spec>
- Start with a brief effort estimate (complexity × parallelism).
- Confirm the milestone doc you'll be hardening and list the issues/sub-issues you'll expand.
- Produce a **Hardening Plan** before editing anything.
- Stop for user confirmation before applying edits.
- Final output: dashboard summary (issues hardened, prework prompts added, open questions surfaced) + worktree cleanup decision.
</output_verbosity_spec>

<inputs>

**Milestone identifier (optional):** `$ARGUMENTS`

If provided:
- Can be: `M5`, `milestone-5`, part of the milestone title, or an explicit path like `docs/projects/<project>/milestones/M5-....md`.
- If ambiguous: list candidates and ask for confirmation.

If **not** provided (empty `$ARGUMENTS`):
- Ask the user what milestone they want to work on, or which document to harden.
- Present available milestone candidates from `docs/projects/**/milestones/` if helpful.
- Wait for user response before proceeding.

</inputs>

<repo_conventions>
- Docs architecture: `docs/DOCS.md`, `docs/projects/DOCS.md`
- Milestone patterns: `docs/projects/*/milestones/*.md`
- Issue template: `docs/_templates/issue.md` (or `linear-method` skill's `assets/issue-template.md`)
- Linear + local issue docs policy: `docs/process/LINEAR.md`
- Graphite stacks: `docs/process/GRAPHITE.md`
- Look for existing archived milestones (`docs/projects/**/milestones/_archive/*.md`) as style anchors
</repo_conventions>

<structured_output_patterns>

### YAML for Lists

Use YAML for lists of files, issues, or steps. Use canonical property names that are stable across the project. Short descriptions are fine.

**Canonical properties:**
- **issues:** `id`, `title`, `status`, `blocked_by`
- **files:** `path`, `notes`
- **steps:** `slice`, `mode`, `units`, `after`, `description`

```yaml
# File list
files:
  - path: $CORE/src/foundation/plates.ts
    notes: Voronoi dependency surface
  - path: $CORE/src/foundation/plate-seed.ts
    notes: RNG dependency surface
  - path: $CORE/src/core/terrain-constants.ts
```

```yaml
# Issue index
issues:
  - id: M5-U01
    title: "Delete crustMode"
    status: done
  - id: M5-U02
    title: "Standard mod boundary skeleton"
    status: in_progress
    blocked_by: [M5-U01]
```

```yaml
# Sequencing slices
steps:
  - slice: 0
    mode: sequential
    units: [M5-U01]
    description: Implement DEF-011 early to avoid churn.
  - slice: 1
    mode: parallel
    after: [0]
    units: [M5-U02, M5-U03]
```

**Do NOT use YAML for:** long prose explanations, rationale, or acceptance criteria (use checkboxes instead).

### Path Variables

Define path roots once per document, then reference them:

```markdown
<!-- Path roots -->
$CORE = packages/mapgen-core
$PROJECT = docs/projects/engine-refactor-v1
```

Then use: `$CORE/src/foundation/plates.ts`, `$PROJECT/resources/SPIKE-foo.md`

### Implementation Decisions Format

When documenting decisions (in issues or milestone-level), use the structured format:

```markdown
### [Decision Title]
- **Context:** Why this decision exists and what triggered it.
- **Options:** (A) first option, (B) second option, ...
- **Choice:** (B) the chosen option.
- **Rationale:** Why this choice was made over alternatives.
- **Risk:** What could go wrong; how it's mitigated.
```

### Prework Findings Structure

When documenting completed prework (research that's already done), use numbered subsections:

```markdown
## Prework Findings (Complete)

### 1) Current wiring (who calls what)
Entry (in-repo consumer):
- [analysis of current state]

### 2) Proposed minimal contract
[concrete proposal with code/type shapes]

### 3) Implementation touchpoints
[files that need changes]
```

### Verification as Executable Commands

Verification methods should be actual bash commands, not prose:

```markdown
## Testing / Verification
- `pnpm -C packages/mapgen-core test`
- `pnpm -C packages/mapgen-core test test/pipeline/standard-smoke.test.ts`
- `rg -n "state:engine\\." packages/mapgen-core/src` (expect zero hits)
- `rg -n "StoryTags" packages/mapgen-core/src` (expect zero hits)
```

</structured_output_patterns>

<what_hardening_means>

For **each issue or sub-issue** in the milestone's body of work, ensure it has:

### 1. Acceptance Criteria (Verifiable)
- Concrete, testable conditions that prove the work is done
- Written as "when X, then Y" or checklist items that can be checked off
- No vague language like "should work" or "properly handles"

### 2. Scope Boundaries
- Explicit "in scope" items (what this issue owns)
- Explicit "out of scope" items (what it deliberately doesn't touch)
- Border clarifications for adjacent issues

### 3. Verification Methods
- How to validate the work is complete:
  - Build commands (if applicable)
  - Test commands or test file references
  - Manual verification steps
  - Deploy/smoke-test steps (if applicable)
- Match the codebase's actual tooling (don't invent commands)

### 4. Implementation Guidance
- Nuance, color, and context an implementer needs
- Key files/modules to touch (as YAML `files:` list)
- Patterns to follow (or avoid)
- Edge cases to handle
- Links to relevant prior art or existing code
- **Complexity × parallelism** estimate (e.g., "medium complexity, high parallelism")

### 5. Paper Trail References
- Link to relevant ADRs, spikes, or specs that inform this issue
- Reference prior art from completed issues/milestones
- Use path variables defined at the top of the doc (e.g., `$PROJECT/resources/SPIKE-foo.md`)

### 6. Prework Prompts (for genuine unknowns)
- If a decision requires discovery that can't be done now, add:
  ```markdown
  ## Prework Prompt (Agent Brief)
  **Purpose:** [What needs to be discovered]
  **Expected Output:** [What artifact/decision should result]
  **Sources to Check:** [Files, docs, or external references]
  ```
- Use sparingly—prefer resolving ambiguity now when possible
- When prework is **completed**, convert to `## Prework Findings (Complete)` with numbered subsections

### 7. Open Questions (explicit, not hidden)
- Any decision point that requires human/product input
- Format: question + options + tradeoffs + recommendation (if you have one)
- Use the Implementation Decisions format when a question is resolved
- Aggregate into the milestone's Open Questions section if cross-cutting

</what_hardening_means>

<workflow>

<step name="create-and-enter-worktree">

This workflow runs in an **isolated git worktree**.

**For worktree mechanics and safety, follow the shared skill: `git-worktrees`.**

1. Quick hygiene in primary worktree:
   ```bash
   git status
   gt ls
   git branch --show-current
   git worktree list
   ```
   - If `git status` shows unexpected changes: stop and ask the user to resolve them.
   - Record the absolute path to the primary checkout:
     ```bash
     PRIMARY_REPO_ROOT="$(pwd -P)"
     echo "$PRIMARY_REPO_ROOT"
     ```

2. Choose the base branch:
   - Use the branch that already contains the milestone doc you're hardening.
   - If not on that branch: ask the user to check out the correct branch first.

3. Create and enter the worktree:
   - Branch naming pattern: `harden-milestone-<milestone-id>-<short-slug>`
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

<step name="locate-and-analyze-milestone">

1. Resolve the milestone doc path:
   - If the input looks like a file path and exists: open it.
   - Otherwise search `docs/projects/**/milestones/` for a best match.
   - If multiple candidates: present options and ask for confirmation.

2. Read the milestone doc thoroughly:
   - Extract the milestone's objective, scope, and framing
   - Identify the hierarchical body of work (parent issues + sub-issues)
   - Note existing acceptance criteria, sequencing, and open questions

3. Build an issue inventory using canonical properties only:

```yaml
issues:
  - id: M5-U01
    title: "Delete crustMode"
    status: needs-hardening
  - id: M5-U02
    title: "Standard mod boundary"
    status: needs-hardening
  - id: M5-U03
    title: "Extract step registrations"
    status: ready
```

For each issue, note what's missing (acceptance, scope, verification, guidance) in prose below the YAML—not as bespoke YAML properties.

</step>

<step name="deep-context-gathering">

Before hardening, gather context from the codebase to inform your expansions:

1. Follow references in the milestone to actual code/modules:
   - Understand what exists today
   - Identify relevant patterns, conventions, and tooling

2. Check for existing tests and verification infrastructure:
   - What test framework is used?
   - What build/check commands exist?
   - Are there CI workflows to reference?

3. Look at completed/merged work in the same project:
   - How were similar issues structured?
   - What verification was actually done?

4. Identify cross-cutting concerns:
   - Shared dependencies between issues
   - Common patterns or utilities that apply to multiple issues
   - Potential conflicts or ordering constraints

</step>

<step name="write-hardening-plan">

Before editing anything, produce a **Hardening Plan** in chat:

1. Milestone doc path and current state summary
2. For each issue needing expansion:
   - What's missing (from the inventory)
   - What you plan to add (specific items, not vague promises)
   - Sources you'll reference (code paths, docs, prior art)
3. New prework prompts you anticipate adding (and why)
4. New open questions you anticipate surfacing (and why)
5. Any focus narrowing from the optional hint (what you'll skip and why)

Stop and wait for explicit user confirmation before editing.

</step>

<step name="execute-hardening">

Only after explicit approval.

**Preservation reminder:** You are expanding and clarifying, not rewriting. If the milestone says "use approach X," you harden around approach X—you don't substitute approach Y because it seems better. If something seems wrong or suboptimal, surface it as an open question rather than silently fixing it.

For each issue/sub-issue in the agreed scope:

1. **Expand Acceptance Criteria**
   - Add concrete, verifiable conditions
   - Replace vague language with specific checks
   - Ensure criteria are testable (not just "works correctly")

2. **Add Scope Boundaries**
   - Add "In Scope" list if missing
   - Add "Out of Scope" list if there are adjacent concerns
   - Clarify borders with sibling issues if ambiguous

3. **Add Verification Methods**
   - Reference actual commands from the codebase
   - Add specific test file paths or test patterns
   - Include manual verification steps where automated isn't sufficient

4. **Add Implementation Guidance**
   - Key files/modules to modify (as YAML `files:` list)
   - Patterns to follow (with file references)
   - Edge cases and how to handle them
   - Complexity × parallelism estimate
   - Links to relevant prior art

5. **Add Paper Trail References**
   - Link to ADRs, spikes, or specs
   - Reference prior art from completed work
   - Use path variables (define `$PROJECT`, `$CORE`, etc. at the top of the doc)

6. **Insert Prework Prompts** (when genuinely needed)
   - Only for decisions requiring discovery
   - Include purpose, expected output, and sources to check
   - Keep them focused and actionable

7. **Surface Open Questions**
   - Extract implicit assumptions that need human decision
   - Add to issue-level notes and/or milestone-level Open Questions section
   - Include options, tradeoffs, and recommendations
   - When resolved, document using Implementation Decisions format

Commit discipline:
- Prefer one commit per issue (or per small cluster of related issues)
- Use clear commit messages: `docs(harden): expand <issue-id> acceptance/verification`

</step>

<step name="consolidate-open-questions">

After hardening individual issues:

1. Review all open questions surfaced during hardening
2. Consolidate cross-cutting questions into the milestone's Open Questions section
3. Ensure each question has:
   - Clear framing of the decision
   - Options with tradeoffs
   - Recommendation (if you have one)
4. Remove duplicates between issue-level and milestone-level questions

</step>

<step name="coherence-review">

Step back and review the milestone as a whole:

1. **Internal consistency check:**
   - Do issue scope boundaries align without gaps or overlaps?
   - Do blocked_by/sequencing relationships form a valid DAG?
   - Are cross-references between issues accurate?

2. **Completeness check:**
   - Is there assumed work that isn't captured in any issue?
   - Are there integration points between issues that need explicit attention?
   - Does every issue have a clear "done" state?

3. **Coherence check:**
   - Does the sequencing build logically toward the milestone objective?
   - Could an implementer pick up slice 1, complete it, and have a working system?
   - Same for slice 2, 3, etc.?

4. **Safety check:**
   - Could any intermediate state leave the codebase broken?
   - Are there rollback considerations if a slice fails?

Surface findings:
- Fix issues directly in the milestone where possible (preferred)
- Add to Open Questions section for user decision
- If significant structural concerns remain, add a "Coherence Review Notes" section

</step>

<step name="final-report-and-cleanup">

1. Provide a dashboard summary:
   - Milestone doc path
   - Issues hardened (count and list)
   - Acceptance criteria added/expanded (count)
   - Verification methods added (count)
   - Prework prompts inserted (count)
   - Open questions surfaced (count)
   - Issues skipped and why (if any)

2. Readiness assessment:
   - Is the milestone now ready for `/dev-milestone-to-issues`?
   - Are there blocking open questions that need resolution first?
   - Are there prework prompts that should be swept before breakout?

3. Cleanup decision (ask the user):
   - **Finalize + cleanup**: commit, optionally submit PR, remove worktree
   - **Keep for iteration**: leave worktree in place for follow-ups

4. Cleanup mechanics (if removing the worktree):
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
   - Do not run `gt top` as part of cleanup
   - PR submission is opt-in only

</step>

</workflow>

<quality_gates>

Before marking hardening complete, verify:

**Semantic preservation:**
- [ ] No fundamental changes to goals, scope, or approach (only expansion/clarification)
- [ ] Ambiguities surfaced as open questions or prework prompts, not silently resolved
- [ ] No silent assumptions encoded that weren't in the original or sanctioned by user

**Milestone coherence:**
- [ ] Milestone reads as one complete, cohesive unit of forward progress
- [ ] No slice leaves the codebase in a non-working state
- [ ] Issue scope boundaries align without gaps or overlaps
- [ ] Sequencing forms a valid DAG; cross-references are accurate
- [ ] Assumed work is captured; integration points are explicit

**Presentation discipline:**
- [ ] Specificity not buried in dense prose (files, paths, entities are explicit)
- [ ] Narrative (why) and precision (what) are visually separated but co-located
- [ ] YAML is used for lists (`files:`, `issues:`, `steps:`)
- [ ] Headings, code blocks, and bullet lists make content scannable

**Structural completeness:**
- [ ] Every issue has verifiable acceptance criteria (not vague outcomes)
- [ ] Every issue has explicit scope boundaries (in/out)
- [ ] Every issue has verification methods as executable bash commands
- [ ] Implementation guidance references actual code paths (not hypothetical)
- [ ] Implementation guidance includes complexity × parallelism estimate
- [ ] Paper trail references link to real ADRs/spikes/specs where applicable
- [ ] Prework prompts are focused and actionable (not punt lists)
- [ ] Open questions have options and tradeoffs (not just "TBD")
- [ ] No hidden assumptions remain implicit in the milestone

</quality_gates>
