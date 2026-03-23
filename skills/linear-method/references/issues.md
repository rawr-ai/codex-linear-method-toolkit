# Issues: unit of value and behavior

## What a good issue does
- Delivers a concrete outcome a reader can recognize as done.
- Preserves system stability while moving work forward.
- Gives the next implementer enough context to start safely, without turning into a spec.

## Write issues, not user stories
- Issues are tasks in plain language, not “As a… I want…” narratives.
- If it is not a task yet (idea, open question), write a brief or spike first and turn it into an issue once the outcome is clear.
- The person doing the work should refine the issue into a task when possible.

## Human-first clarity
Write for a person who was not in the room:
- What is being done, in plain language.
- Why it exists and why it matters now.
- What is in scope and what is explicitly out of scope.
- How completion will be verified.
- Keep descriptions concise while still meeting the required section structure.

## Problem-first framing
- If the trigger is a request or complaint, restate the underlying problem first.
- Then state the chosen deliverable that resolves it.
- Avoid solution-only framing unless the solution is already decided.
- When an issue originates from user feedback, include a short quote and link to the source.

## Issue structure (description)
Use a consistent shape so readers can scan quickly. Our canonical structure is required.

Required sections and order:
- TL;DR (one-sentence outcome)
- Deliverables (tangible outputs)
- Acceptance Criteria (verifiable checks)
- Testing / Verification (how to validate)
- Dependencies / Notes (links, blockers, critical context)

Required markers and rules:
- Keep `<!-- SECTION SCOPE [SYNC] -->` immediately before the TL;DR.
- Use the exact H2 order above; do not insert extra H2s in the public body.
- Keep implementation details below the `<!-- SECTION IMPLEMENTATION [NOSYNC] -->` marker.
- Keep descriptions timeless: no status headers, progress logs, or date-stamped notes.
- Keep dependencies explicit: front matter is the source of truth and the body mirrors it for humans.

Use the templates and checklists:
- `assets/issue-template.md`
- `assets/issue-description-checklist.md`

## Scope discipline
- Keep issues at a parent level: multiple deliverables, one coherent outcome.
- Avoid stuffing unrelated work into one issue.
- If the work spans different owners or needs phased delivery, split into sub-issues.

## Title guidance (short)
- Use imperative, outcome-focused phrasing.
- Favor “verb + object” so the action is scannable in lists and boards.
- Include milestone prefix when used (e.g., `[M2]`) to preserve grouping.

## Common smells
- No clear outcome or acceptance criteria.
- Scope that reads like a backlog of unrelated tasks.
- Status updates or progress logs in the description.
- "Investigate" without a defined deliverable (make it a spike/spec instead).
