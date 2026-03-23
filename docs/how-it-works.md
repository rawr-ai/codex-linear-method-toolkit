# How It Works

## The Problem: Agents Drift Because Decomposition Is Bad

When you run Claude Code or Codex on a multi-hour task, it usually isn't the AI that fails — it's the structure of the work. An agent given a vague goal will hallucinate scope, drift into unrelated changes, or stall at the first decision point it wasn't equipped to make.

The root cause: ambiguity. Agents fail when they don't know:
- What "done" looks like
- What's in scope vs. out
- Which invariants must hold when they're finished

The fix isn't a better prompt. It's better decomposition.

## The Core Insight: Issues as Units of Value and Behavior

A well-shaped issue is a small, complete promise:

- **Unit of value:** it delivers something concrete and observable
- **Unit of behavior:** when it ships alone, the system stays stable and usable

An agent with a well-defined issue — clear outcome, explicit scope boundaries, verifiable acceptance criteria — will execute reliably. The issue is the agent's contract with reality.

This toolkit builds on the [Linear Method](https://linear.app/method), which treats issues not as task lists but as descriptions of discrete, achievable states.

## The Ambiguity Funnel

Every project starts with ambiguity and ends with executable code. The pipeline is a structured way to reduce ambiguity at each step before committing to the next:

```
SPEC (high ambiguity)
  → Milestone (structured ambiguity: phases, issues, sequences)
    → Hardened Milestone (low ambiguity: acceptance criteria, scope boundaries)
      → Issue Docs (near-zero ambiguity: one issue, fully specified)
        → Execution (autonomous, grounded)
```

Each step produces a concrete artifact. Each artifact becomes the input to the next step. The agent never has to make a structural decision — it only has to execute against a clear spec.

## The Pipeline, Step by Step

### Step 1: Spec → Milestone

You write (or have an agent generate) a target architecture SPEC: what the system should look like. The spec covers the target state, not the current state.

The agent converts the spec into a **milestone** — a completion-oriented phase of work, typically 6-10 issues. The milestone frames:
- What changes
- What the completion criteria for the whole phase are
- How issues sequence and depend on each other

A milestone is not a sprint backlog. It's a phase with a clear end state.

### Step 2: Harden the Milestone

The hardening step is the highest-leverage intervention in the whole pipeline.

The agent expands every issue in the milestone with:
- **Acceptance criteria** — verifiable checks, not activity descriptions
- **Scope boundaries** — what's explicitly in and explicitly out
- **Verification steps** — how to confirm the issue is done
- **Prework prompts** — flagged questions that must be resolved before execution

A hardened issue eliminates the ambiguity an agent would otherwise have to invent its way through. The 30-60 minutes spent hardening saves hours of drift.

### Step 3: Milestone → Issue Docs

The hardened milestone fractures into individual **issue docs** — standalone files, one per issue.

The structure is fractal:
- The milestone becomes an index (just titles and links)
- Parent issues become sub-indexes
- Leaf issues carry full implementation detail: context, acceptance criteria, verification, dependencies

Issue docs are what the agent loads into context when it starts work. They are the source of truth for scope.

### Step 4: Prework Sweep

Before any code runs, the agent resolves all embedded prework prompts across the issue docs.

Prework prompts are flagged open questions: "which pattern should we use here?" or "confirm the target interface before implementing." Sweeping them before execution means the agent never hits an ambiguous branch point mid-task.

### Step 5: Execute

With issue docs ready, the agent executes one issue at a time. Each issue gets:
- Its own **git worktree** — an isolated checkout directory, separate from main
- Its own **Graphite branch** — a stack entry for clean PR ordering
- Its own **context window** — the agent loads only the issue doc and relevant code

Three execution modes:
- **execute-issue** — single issue, agent runs alone
- **execute-milestone** — the agent loops through all issues sequentially
- **orchestrate-milestone** — a supervisory layer adds context injection and steering judgment

### Step 6: Review and Fix

After execution, the agent runs a principal-level review anchored to the acceptance criteria from the issue doc. It's not a style review — it's checking whether the deliverable matches the contract.

Fixes land in separate fix branches, keeping the original implementation atomic.

## Why Git Worktrees?

Each issue executes in an isolated worktree: a separate checkout directory that shares the same git history as the main repo.

This means:
- The agent can't accidentally edit unrelated files in main
- Multiple agents can run in parallel without branch conflicts
- Cleanup is surgical: remove the worktree, the branch stays

Every workflow depends on worktrees. The `git-worktrees` skill has the mechanical details.

## Why Graphite?

[Graphite](https://graphite.dev) manages stacked PRs: a chain of branches where each builds on the previous. For milestones that produce many related changes, stacking keeps the review history clean and preserves the execution order.

If you don't use Graphite, the workflows still work — replace `gt` commands with plain git equivalents. The stacking pattern is optional; the worktree isolation is not.

## The Mental Model

Think of the pipeline as a funnel:

- **You** control the funnel entrance: you write the SPEC, you review the milestone, you confirm the hardening looks right
- **The agent** does the narrow work at the bottom: executing against a spec that leaves it no room to drift
- **The artifacts** — SPEC, milestone, issue docs — are the coordination layer between you and the agent

The pipeline doesn't make the agent smarter. It makes the work smaller and more bounded until the agent can't fail.
