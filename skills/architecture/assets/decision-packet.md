<!--
DECISION PACKET TEMPLATE
========================
Copy this template to your canvas SPIKE when creating a new decision.
See references/decision-packets.md for guidance on each section.

Key principles:
- Keep it scannable; push long background into linked docs
- Focus on choosing the TARGET; bridge constraints go in "Why not yet simplify"
- 2-4 options max; collapse similar variations
-->

# Decision Packet: <short title>

<!-- Use imperative phrasing: "Define X", "Choose between Y and Z" -->

## Question

<!-- State the decision clearly. What specific choice must be made? -->

## Context (pointers only)

<!-- Durable references only. These must be verifiable. -->
- Code: <!-- file paths, line numbers, function names -->
- Docs: <!-- doc paths, section anchors -->
- Deferrals/issues: <!-- issue IDs, deferral doc links -->

## Why this is ambiguous

<!-- What created the "this-or-this" confusion? Common causes: -->
<!-- - Legacy vs target: old code does X, target design says Y -->
<!-- - Bridge vs permanent: unclear if current approach is transitional -->
<!-- - Conflicting docs: multiple sources say different things -->

## Why it matters

<!-- If nothing is blocked, question whether this decision is worth making now. -->
- Blocks/unblocks:
- Downstream contracts affected:

## Simplest greenfield answer

<!-- If writing from scratch with no constraints, what would we do? -->
<!-- This is the "north star" - the ideal target. -->

## Why we might not yet simplify

<!-- Constraints forcing transitional complexity: -->
<!-- - Compatibility with existing consumers -->
<!-- - Unstable upstream artifacts -->
<!-- - Missing validation/testing infrastructure -->
<!-- - Performance/engine constraints -->

## Options

<!-- 2-4 options. Include "defer" only if there's an explicit trigger to revisit. -->

1) **Option A**: <name>
   - Description:
   - Pros:
   - Cons:

2) **Option B**: <name>
   - Description:
   - Pros:
   - Cons:

<!-- Add Option C only if meaningfully different from A and B -->

## Proposed default

<!-- Your recommendation. State clearly which option and why. -->
- Recommended: Option X
- Rationale:

## Acceptance criteria

<!-- What "decided" means - all three should be addressed: -->
- [ ] SPEC updated at: <!-- path -->
- [ ] Migration slice created/updated at: <!-- path -->
- [ ] Follow-ups tracked: <!-- issue IDs or "none needed" -->

