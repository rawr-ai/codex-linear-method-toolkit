# Triage and intake

## Purpose
Triage captures real work that is not sequenced yet. Milestones and issue docs remain canonical for scheduled or active scope.
Project triage/backlog entries live in `docs/projects/<project>/triage.md`.

## Triage vs backlog vs deferral
- Use **triage** when a decision or research step is needed before it becomes scoped work.
- Use **backlog** when the work is definite but unsequenced.
- Use **deferrals** for temporary compromises or compatibility tradeoffs that must be revisited.
- System-wide deferrals live in `docs/system/DEFERRALS.md`; project-scoped deferrals live in `docs/projects/<project>/deferrals.md`.
- If a triage item is derived from a deferral, reference the deferral ID explicitly.

## Entry format (use this structure)
- **Title**
  - **Context:** milestone + issue(s), review, or source discussion.
  - **Type:** `triage` (needs decision) or `backlog` (definite, unsequenced).
  - **Notes:** short rationale, constraints, links.
  - **Next check:** when/how to re-evaluate.

## Intake flow
1. Capture the item quickly and link the original source (issue, doc, review, feedback). Quote user feedback when it clarifies the pain.
2. Decide: triage, backlog, or deferral.
3. If it is ready now, convert it into a right-sized issue with outcome + acceptance criteria.
4. If it is a deferral, record the trigger and impact in the deferrals doc.

## Anti-patterns
- Leaving real work only in reviews, chats, or milestone notes.
- Mixing temporary compatibility tradeoffs into triage without a decision need.
- Missing a trigger/next-check for later revisits.
