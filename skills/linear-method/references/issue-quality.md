---
name: linear-issue-quality
description: |
  This skill should be used when the user asks about "issue quality", "issue sizing", "scope clarity", "split this issue", "refine issue", "acceptance criteria", "right-sized issue", or needs guidance on shaping high-quality Linear issues as clear, right-sized units of value and behavior. Covers writing, reviewing, splitting, or refining issues, and making issues easy for a human implementer to pick up.
---

<skill-usage-tracking>

# Linear Issue Quality: Unit of Value and Behavior

## Purpose
A good Linear issue is a small, complete promise: what will be true after it's done, and what won't break along the way. It is both:
- A unit of value: it delivers something concrete.
- A unit of behavior: it keeps the system stable, predictable, and safe to extend.

## Core Principles
1. Outcome before activity: describe the result, not the process.
2. Human-first clarity: assume a reader will pick this up later and needs the story fast.
3. Explicit boundaries: say what's in scope and what's out.
4. Timelessness: the issue should read the same at start and finish (no status logs).
5. Traceability: connect to milestones/PRDs/related issues without offloading context.

## System Health Lens (Intake + Triage)
- Treat the issue tracker as shared memory. Incomplete or inaccurate issues corrupt planning and trust.
- Capture unplanned work quickly, then make it explicit and actionable.
- Triage clarifies, de-duplicates, and assigns priority; bugs and feature requests follow different tracks.
- If a pattern emerges, roll it up into a candidate project so issues stay focused on execution.

## Linear Method Lens (External Guidance)
- Write issues, not user stories: keep it direct, short, and in plain language.
- An issue should describe a concrete task with a defined outcome. If it is not a task, it does not belong in the issue tracker.
- Titles should be easy to scan on lists and boards. State the task directly.
- Descriptions are optional; include only what is needed to do the work and share context.
- If you are filing for someone else, frame it as a problem or ask; the assignee can reframe it as a task.
- Keep user experience discussions at the product or feature level, not in task-level issue text.

## Problem-First Framing (Customer Signal)
- Customer requests are input, not instructions. Translate them into the underlying need.
- Prefer problem statements over solution prescriptions, then list the chosen deliverable.
- Ask "what changes for the user" before "what should we build."

## Right Size (Issue as a Unit of Work)
- A good issue is not a task list and not an epic. It is a parent-level slice with 3-10 distinct deliverables.
- Typical size: one developer can complete in roughly 1-2 weeks without handoffs.
- Quality/polish issues should be small (minutes to hours). If it takes more than a day, split or elevate.
- Split into sub-issues when work spans multiple cycles, ownership splits, or dependencies must be sequenced.
- Keep atomic when work is tightly coupled and separation would create artificial handoffs.
- If you cannot describe the deliverable in one sentence or the acceptance criteria in a handful of bullets, it is probably too big.

## Task vs. Spec
- If the work is exploratory, define the deliverable as a spec, design, or investigation report.
- If context is scattered, use a tracking issue or short spec to consolidate feedback and open questions before writing execution tasks.
- If the work is a feature idea or vague goal, push it up to a project doc or PRD, then create issues from that plan.

## What "Good" Feels Like to the Implementer
A reader can quickly answer:
- What am I building?
- Why does it exist, and why now?
- How do I know it's done?
- What should I ignore or defer?
- What could break, and how do I keep it stable?

## Content Checklist (Human-First)
- **Outcome (TL;DR):** One sentence describing the concrete end state.
- **Problem framing:** The user goal or pain in plain language; avoid solution-only framing.
- **Why now:** The trigger, risk, dependency, or milestone reason this must happen in this phase.
- **Scope:** What's in and out, with crisp boundaries.
- **Deliverables:** Tangible outputs (code paths, behavior changes, docs, data migrations).
- **Acceptance criteria:** Verifiable checks; not steps.
- **Dependencies / context:** Related issues, PRDs, or milestones; call out blockers.
- **User signal (when relevant):** Quote the user pain point directly and link to source context.

## Unit of Behavior Lens
Ask:
- If this ships alone, does the system stay stable and usable?
- Does it create a half-feature that forces follow-up just to make things safe?
- What invariants must hold after completion?
- What downstream work becomes possible?

## Common Smells (Triggers to Re-scope)
- "Investigate / explore / maybe" without a clear outcome (consider a spike instead).
- "Refactor X" without a resulting behavior change or quality bar.
- Acceptance criteria that restate the task list.
- Decisions deferred without criteria for deciding.
- An issue that is really a discussion with no completion state (move to a doc/chat, then convert when decisions exist).
- Bugs parked in backlog without a decision to fix or close.
- Too many unrelated components in one issue.
- Hidden dependencies not linked or surfaced.

## Grounding in Local Docs
- Use `docs/process/LINEAR.md` for naming, description sections, and sizing conventions.
- Use `docs/_templates/issue.md` for structure; keep this guidance focused on issue quality.
- External reference: Linear Method plus Linear Now posts on continuous planning, unplanned work, customer feedback, project execution, and quality discipline.

</skill-usage-tracking>
<!-- Skill usage disclosure: On completion, state "Skills used: [name], [name]" with optional rationale. Omit if no skills invoked. -->
