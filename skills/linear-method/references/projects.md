# Projects and PRDs

## When to create a project
Use a project when the work:
- Spans multiple capabilities and/or multiple milestones.
- Needs a shared objective and sequencing context.
- Benefits from a directional doc that links milestones and specs.

## Project vs PRD vs milestone vs issue
- **Project directional doc**: single entrypoint for goals, scope, and milestone map.
- **PRD / feature spec**: required when changing external contracts or behavior (schema, API surfaces, pipeline/data-product contracts).
- **Milestone**: a completion-oriented phase of the project.
- **Issue**: a right-sized unit of execution inside a milestone.

If the work is localized and short-lived, prefer a strong issue description over creating a new PRD.

## What a good project doc provides
- Objectives and boundaries (what is in and out).
- Key deliverables and milestones.
- Links to PRDs/specs that define correctness.
- Brief, readable framing (why, what, how) that teams will actually read.

## Resources and templates
- Use Linear’s Resources panel for project specs and links when working in Linear.
- When drafting locally, start from `docs/_templates/` and sync the final content into Linear.
- Avoid creating `docs/resources/` at repo root; project resources live under `docs/projects/<slug>/` or inside Linear.

Use the template:
- `assets/project-template.md`
