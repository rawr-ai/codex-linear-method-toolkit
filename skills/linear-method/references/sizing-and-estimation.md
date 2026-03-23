# Sizing and estimation

## Issue sizing
- Right size: 3-10 distinct work items that combine into one outcome.
- A single owner can complete it in about 1-2 weeks of focused work.
- Split when work spans multiple cycles, multiple owners, or staged dependencies.
- Keep atomic when the work is tightly coupled and a split would force artificial handoffs.
- Prefer smaller issues when possible; visible progress and reviewable changes are easier to sustain.

Quick test:
- If you cannot state the deliverable in one sentence, it is probably too big.
- If the acceptance criteria are more than a short list, split or reframe.

## Milestone sizing
- Milestones should be completion-oriented, not time-boxed.
- Typical scope: 3-6 parent issues that complete a coherent phase.
- A milestone should leave the system in a stable, usable state.

## Estimation conventions
Parent-only estimation keeps totals accurate:
- Estimate the parent issue only; leave sub-issues unestimated.
- Update the parent estimate when scope changes, not each sub-issue.
- Avoid double-counting work by mixing parent and child estimates.
- Use the exponential scale (1, 2, 4, 8, 16). Leave sub-issues at 0 or unset.

## Complexity and guidance (alternative to time)
Use two signals when time estimates are unreliable:
- Complexity: technical difficulty and unknowns.
- Guidance: how much human decision-making is required.

Examples:
- Low complexity + minimal guidance: routine, automatable work.
- High complexity + heavy guidance: requires design decisions and multiple feedback cycles.
