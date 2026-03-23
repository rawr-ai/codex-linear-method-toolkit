# Spike → Spec Workflow

> **Context**: This reference supports the `/dev:spike-to-spec` command.
> **Related**: See `decision-packets.md` for packet structure, `migration-slices.md` for slice guidance.

This workflow turns architecture exploration (spikes) into durable, accepted specifications through structured decision-making and phased migration planning.

## When to use this workflow

- You have (or are creating) a current-state audit SPIKE and a target-architecture canvas SPIKE
- The team needs a **pure target SPEC** (greenfield contract language) that does not mix in transitional realities
- Work is thrashing because decisions are being resolved out of order, or because current/target/bridge are conflated

## The three-doc split

<doc-set>
<doc type="audit">
**Current-state audit SPIKE**: What exists today, where indirection comes from, what is transitional vs accidental, where it diverges from target.
</doc>
<doc type="canvas">
**Target canvas SPIKE**: Open questions and decision packets (context + options + proposed defaults).
</doc>
<doc type="spec">
**Pure target SPEC**: Accepted decisions only, written as greenfield contract language.
</doc>
</doc-set>

If any of these are missing, create placeholders and confirm intended doc locations and ownership.

## Decision dependency ordering

<ordering-principle>
Resolve decisions in dependency order so downstream work doesn't thrash. Use this as default, then adjust if the project has a different "spine".
</ordering-principle>

### Tier 1: Spine (contract language)

Decisions about how things compose and what orchestrates them:
- Source of truth for ordering/composition (recipe vs manifest vs hard-coded)
- Enablement model (recipe-only vs per-step self-skipping)
- Schema/versioning rules for composition format
- Registry model (what must be declared up front; naming and validation)

### Tier 2: Boundaries (policy + execution surface)

Decisions about what the system touches and how it fails:
- External boundary policies (engine/state effects, verification stance, adapters)
- Validation/diagnostics baseline (fail-fast points, error surfacing, author vs compile vs runtime)

### Tier 3: Domain contracts (what the pipeline "means")

Decisions about semantic content:
- Core domain artifacts/fields
- Canonical representations (single source of truth; avoid double-derived state)
- Extension/mod boundary rules (namespacing, ownership, compatibility)

## Decision packet loop

<decision-loop>
<step n="1" name="create-packet">
Create/update a decision packet in the canvas SPIKE using `assets/decision-packet.md`.
</step>
<step n="2" name="gather-context">
Gather minimum necessary context (code + docs + known deferrals). Avoid over-researching.
</step>
<step n="3" name="present-options">
Present 2–4 options with tradeoffs and a proposed default. Include "defer" only if there's an explicit trigger to revisit.
</step>
<step n="4" name="ask-or-accept" condition="if value-laden or ambiguous">
Ask 1–3 targeted questions and stop. Do not proceed with implicit assumptions.
</step>
<step n="5" name="accept-and-update" condition="when accepted">
Update the SPEC immediately. Link back to the decision packet.
</step>
</decision-loop>

## Migration slice loop

<slice-loop trigger="after coherent batch of accepted decisions">
<step n="1">Write a migration slice using `assets/migration-slice.md`, mapping current divergence → target change → phased steps.</step>
<step n="2">Tie each phase to concrete deletions/cleanup targets.</step>
<step n="3">Map to deferrals/issues; if tracking is missing, call out the gap explicitly.</step>
</slice-loop>

## Quality gates

<quality-gates>
<gate name="no-duplication">Do not maintain two competing "views" of the same contract; pick one and delete/relegate the other.</gate>
<gate name="renderable-artifacts">Diagrams must render; if graphs become unreadable, use matrices/tables.</gate>
<gate name="separation">Do not let the SPEC accumulate transitional details; keep bridge policy in the audit or migration doc.</gate>
<gate name="grounding">Every non-obvious claim has a pointer (code path, doc section, issue link).</gate>
</quality-gates>
