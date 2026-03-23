<!--
MIGRATION SLICE TEMPLATE
========================
Copy this template when creating a phased migration plan after a batch of decisions.
See references/migration-slices.md for guidance on each section.

Key principles:
- One slice per coherent batch (Spine, Boundaries, Domain groups)
- 2-4 phases typical; more suggests the slice is too large
- Every bridge must have an explicit deletion target
-->

# Migration Slice: <batch name> (Current → Target)

<!-- Name the batch clearly: "Spine: Recipe-based composition", "Boundaries: Validation baseline" -->

## Scope

<!-- Link to the decision packets this slice implements -->
- Decision packets:
  - [ ] <!-- decision packet title + link -->
  - [ ] <!-- decision packet title + link -->

## Current divergence

<!-- Be specific about what exists and why. This grounds the migration. -->
- What exists today:
- Why it exists:
  - [ ] Compatibility requirement: <!-- describe consumer -->
  - [ ] Accidental complexity: <!-- how it happened -->
  - [ ] Partial refactor: <!-- what was started but not finished -->
  - [ ] Bridge construct: <!-- what it bridges -->

## Target change

<!-- Cite the SPEC section. This is the "north star" for the slice. -->
- SPEC section: <!-- path#anchor -->
- Target behavior:

## Phased plan

<!--
Typical pattern: Prepare → Cutover → Cleanup
Each phase should be independently verifiable.
-->

### Phase 1: Prepare

<!-- Add new code paths while old behavior remains unchanged. Low risk. -->
- Changes:
- Verification: <!-- what test/check proves this phase is safe? -->
- Rollback: <!-- how to revert if needed -->

### Phase 2: Cutover

<!-- Switch consumers to new paths. May require coordination. Medium risk. -->
- Changes:
- Verification:
- Rollback:

### Phase 3: Cleanup

<!-- Delete old code paths, bridges, shims. Often irreversible. High confidence required. -->
- Deletion targets:
  - [ ] <!-- specific file/function/construct to remove -->
  - [ ] <!-- specific file/function/construct to remove -->
- Verification:
- Rollback: <!-- "N/A - deletion is final" if appropriate -->

## Risks and quality gates

<!-- What could go wrong? What must pass before proceeding? -->

| Risk | Likelihood | Mitigation | Gate |
|------|------------|------------|------|
| <!-- risk --> | <!-- H/M/L --> | <!-- mitigation --> | <!-- what check passes --> |

## Tracking

<!-- All work should be tracked. If not, explicitly note the gap. -->
- Deferrals/issues:
  - <!-- issue ID: description -->
- Tracking gaps (if any):
  - <!-- "Needs issue for X" or "None" -->

