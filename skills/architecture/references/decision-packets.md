# Decision Packets

Decision packets are the unit of progress for architecture resolution. They make ambiguity explicit, gather minimum necessary context, and drive accept/reject outcomes that fold into the pure target SPEC.

> **Template**: Use `assets/decision-packet.md` as the starting point.
> **Related**: See `spike-to-spec.md` for how packets fit in the overall workflow.

## Required sections

<packet-structure>
<section name="context-pointers" required="true">
File paths, doc sections, or other durable references. Must be verifiable; no invented context.
</section>
<section name="why-ambiguous" required="true">
What created the "this-or-this" uncertainty: legacy vs target vs bridge, partial refactors, conflicting docs.
</section>
<section name="why-it-matters" required="true">
Downstream implications; what it blocks/unblocks. If nothing is blocked, question whether the decision is worth making now.
</section>
<section name="simplest-greenfield-answer" required="true">
What you'd do if writing from scratch, unconstrained by current state.
</section>
<section name="why-not-yet-simplify" required="true">
Constraints that force transitional complexity: compat consumers, unstable artifacts, missing validation, performance/engine constraints.
</section>
<section name="options" required="true">
Small set (2–4) with tradeoffs. Include "defer" only if there's an explicit trigger to revisit. Each option: description, pros, cons.
</section>
<section name="proposed-default" required="true">
A recommended choice to react to (not a mandate). State why this is the default.
</section>
<section name="acceptance-criteria" required="true">
What "decided" means: SPEC updated at path X, migration slice created/updated, follow-up issues created.
</section>
</packet-structure>

## Failure modes

<failure-modes>
<failure name="mini-essay">
**Symptom**: Packet becomes long-form prose.
**Fix**: Keep scannable; push long background into links or appendices.
</failure>
<failure name="mixed-concerns">
**Symptom**: Target and bridge logic interleaved throughout.
**Fix**: Keep the packet about choosing the target; put bridge constraints in "why not yet simplify".
</failure>
<failure name="option-explosion">
**Symptom**: Five or more options, each subtly different.
**Fix**: Collapse similar options; keep the set actionable (2–4 max).
</failure>
<failure name="orphan-packet">
**Symptom**: Packet exists but no clear owner or acceptance path.
**Fix**: If acceptance needs a specific person/team, state it explicitly and stop.
</failure>
</failure-modes>

## When to stop and ask

<stop-conditions>
<condition>Multiple options are viable and the choice is preference/values-driven.</condition>
<condition>The choice changes public contracts or long-term extensibility.</condition>
<condition>You are missing key context and could easily "decide wrong".</condition>
</stop-conditions>

When stopping, ask 1–3 targeted questions. Do not proceed with implicit assumptions about values-driven choices.
