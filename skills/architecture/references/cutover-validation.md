# Cutover Validation

> **Context**: This reference supports validating that a milestone plan will successfully cut over from legacy/hybrid state to target architecture.
> **Related**: See `spike-to-spec.md` for creating the SPEC being validated against, `migration-slices.md` for the phased work structure.

This workflow stress-tests a cutover milestone against the target architecture SPEC and a "no legacy left" requirement. It identifies gaps, hidden dependencies, and risks before implementation begins.

## When to use this workflow

- You have an accepted target architecture SPEC (from spike-to-spec)
- A milestone is planned to cut over from legacy/hybrid to target state
- The milestone claims to leave "no legacy left" or similar hard constraint
- You want to validate the plan before starting implementation

## Prerequisites

Before running cutover validation, you need:

| Artifact | Purpose | Example path |
|----------|---------|--------------|
| Target SPEC | Accepted decisions, greenfield contract language | `resources/SPEC-*.md` |
| Target SPIKE | Decision context, open questions resolved | `resources/SPIKE-*.md` |
| Deferrals doc | Explicit post-scope items with triggers | `deferrals.md` |
| Milestone doc | Parent issues, children, estimates, acceptance | `milestones/M*-*.md` |
| Parent issues | Scope, acceptance criteria, dependencies | `issues/M*-*.md` |

If any are missing, pause and create them before validating.

## Validation phases

### Phase 1: Deep context gathering

<context-gathering>
<step n="1">Read the milestone doc and all parent issues.</step>
<step n="2">Read all child/LOCAL-TBD issues referenced from parents.</step>
<step n="3">Read target SPEC, SPIKE, and deferrals for the same project.</step>
<step n="4">Cross-reference code touchpoints mentioned in issues against actual codebase state.</step>
</context-gathering>

Goal: Reconstruct the full cutover scope in your head, including dependencies and ordering.

### Phase 2: Gap analysis

For each parent issue and its children, analyze:

#### Hidden dependencies

- Cross-parent dependencies not explicitly captured as `blocked_by`
- Child issues that silently require other children to complete first
- Shared code/module touchpoints that create implicit ordering

Output: Propose missing dependency edges.

#### Estimate sanity

- Evaluate current estimates (typically 1/2/4/8/16 Fibonacci)
- Compare against code complexity discovered in Phase 1
- For off estimates: propose concrete new numbers with rationale

Output: Adjusted estimates with justification.

#### Legacy gaps

Answer: If we execute the plan as written, do we:
- Fully reach the target architecture described in the SPEC?
- Remove/deprecate all legacy paths claimed as in-scope?

If not:
- Enumerate exactly what legacy would remain (files/modules/paths)
- Classify as oversight vs intentional deferral
- Propose minimal additional issues to close the gap

Output: Legacy remainder list with disposition.

#### Risks and derailers

Surface unspoken assumptions and subtle risks:
- Ordering edge cases after cutover
- Adapter or boundary constraints that could block verification
- Coupled systems assumed to be independent
- Missing test coverage for regression detection

Output: Risk list with mitigation recommendations.

#### SPEC/SPIKE ambiguities

Flag sections in target docs that:
- Still read as "open", "pending", or "TBD" with no milestone work
- Contain nuance the plan doesn't obviously implement

Output: Ambiguity list with classification (already covered / needs issue / post-scope).

### Phase 3: Consolidation

<consolidation>
<step n="1">Add a `## Triage` section at the bottom of the milestone doc.</step>
<step n="2">Structure all detailed findings there (dense format is acceptable).</step>
<step n="3">Use tags to classify items: `[MUST]`, `[SHOULD]`, `[ISSUE]`, `[DEFER]`.</step>
<step n="4">Return a high-level summary covering:
  - What kinds of work/decisions are missing
  - What would have happened without corrections
  - What oversights or unexamined assumptions exist
</step>
</consolidation>

The Triage section is a working space for multi-agent use. It does not need to be polished.

### Phase 4: Cleanup pass (after user approval)

<cleanup>
<step n="1" name="adr-check">Check if any decisions are genuinely NEW architecture (not just clarifying existing). If yes, create/update ADR.</step>
<step n="2" name="doc-sweep">Sweep related docs for contradictions:
  - Completed milestones: archive (don't edit)
  - Superseded content: strikethrough + dated update note
  - Still-open questions: surface explicitly
</step>
<step n="3" name="single-source">Goal: milestone becomes single source of truth for cutover scope.</step>
</cleanup>

## Invariants

<invariants>
<invariant name="archive-not-edit">Don't edit completed milestones; archive them instead.</invariant>
<invariant name="no-invention">Never invent decisions during validation; only reflect or surface gaps.</invariant>
<invariant name="concrete-estimates">Estimate adjustments must be concrete numbers with rationale.</invariant>
<invariant name="triage-is-working-space">Triage section is temporary multi-agent working space, not final copy.</invariant>
<invariant name="strikethrough-superseded">Use strikethrough + dated update notes for superseded content in active docs.</invariant>
</invariants>

## Anti-patterns

- **Scope creep during validation**: Adding work that wasn't in the original plan without explicit user approval
- **Implicit decisions**: Treating "this seems right" as decided without surfacing it
- **Orphan gaps**: Identifying legacy gaps but not proposing concrete issues to close them
- **Estimate hand-waving**: Saying "too big" without proposing a new number
- **Editing history**: Modifying completed milestone docs instead of archiving them

## Integration with other workflows

| Workflow | Relationship |
|----------|--------------|
| spike-to-spec | Produces the SPEC this workflow validates against |
| migration-slices | Provides the phased structure for cutover work |
| linear-method/milestones | Provides the milestone structure being validated |
| linear-method/triage | Provides the format for capturing gaps in Triage section |

## Example validation questions

Use these to probe the plan:

1. "If we execute all issues as written, what legacy code paths would still exist?"
2. "Which parent issues have implicit dependencies on other parents?"
3. "Are there SPEC sections with 'TBD' that have no corresponding milestone work?"
4. "What happens if [specific subsystem] can't be fully migrated?"
5. "Which estimates assume code that doesn't exist yet?"
