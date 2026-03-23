# Migration Slices

Migration slices map "current hybrid" → "target" in phased, realistic steps. They are the bridge between target decisions and executable work.

> **Template**: Use `assets/migration-slice.md` as the starting point.
> **Related**: See `spike-to-spec.md` for when slices are created in the overall workflow.

## Purpose

A migration slice answers: "Given these accepted decisions, what is the realistic path from current state to target state, and how do we verify each step is safe?"

## Required content

<slice-structure>
<section name="scope">
What coherent set of accepted decisions does this slice implement? Link to the decision packets.
</section>
<section name="current-divergence">
What exists today and why: compatibility requirement, accidental complexity, partial refactor, bridge construct.
</section>
<section name="target-change">
What the target requires (cite SPEC section). This is the "north star" for the slice.
</section>
<section name="phased-plan">
Concrete phases with:
- **Changes**: what gets added, modified, or removed
- **Verification**: what proves this phase is safe (tests, rendering checks, consumer validation)
- **Rollback**: how to revert if something goes wrong (not always possible in later phases)
</section>
<section name="risks-and-gates">
What could go wrong and what gates must pass before proceeding.
</section>
<section name="tracking">
Links to deferrals/issues. If tracking is missing, explicitly call out the gap.
</section>
</slice-structure>

## Slice granularity

<granularity-guide>
<level name="batch">One slice per coherent batch of accepted decisions (commonly: "Spine", then "Boundaries", then major "Domain" groups).</level>
<level name="phase">Within a slice, 2–4 phases is typical. More than 5 phases suggests the slice is too large.</level>
<level name="step">Within a phase, individual changes should be small enough to verify independently.</level>
</granularity-guide>

## Phase patterns

Typical phase structure for most migrations:

<phase-patterns>
<pattern name="prepare">
Add new code paths, feature flags, or parallel implementations. Old behavior unchanged. Low risk.
</pattern>
<pattern name="cutover">
Switch consumers to new paths. May require coordination if multiple consumers exist. Medium risk.
</pattern>
<pattern name="cleanup">
Delete old code paths, bridges, shims. High confidence required; this is often irreversible.
</pattern>
</phase-patterns>

## Quality gates

<quality-gates>
<gate name="observable-verification">Each phase has a verification story: what specific check proves it's safe to proceed?</gate>
<gate name="no-forever-transitional">Avoid "forever transitional" constructs. If something is knowingly temporary, include a sunset trigger (date, issue, or condition).</gate>
<gate name="deletion-targets">Every bridge or shim introduced must have an explicit deletion target in a later phase.</gate>
<gate name="consumer-awareness">If the change affects consumers outside your control, the slice must include a consumer migration/notification phase.</gate>
</quality-gates>

## Failure modes

<failure-modes>
<failure name="zombie-bridges">
**Symptom**: Bridges and shims accumulate with no deletion plan.
**Fix**: Every bridge must have an explicit deletion target in the slice.
</failure>
<failure name="big-bang-cutover">
**Symptom**: Single phase that changes everything at once.
**Fix**: Break into prepare/cutover/cleanup phases with independent verification.
</failure>
<failure name="untracked-work">
**Symptom**: Slice describes work but doesn't link to issues or deferrals.
**Fix**: Create tracking or explicitly note "tracking gap: needs issue for X".
</failure>
</failure-modes>
