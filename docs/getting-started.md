# Getting Started

This guide walks you through running the pipeline on a real project for the first time.

## Prerequisites

- **Claude Code** (claude.ai/code) or **Codex** with a custom command setup
- **Git** — the workflows require git worktrees (git 2.5+)
- **Graphite** (optional) — for stacked PRs. If you don't use it, replace `gt` commands with plain git equivalents
- A project with a clear-enough direction to write a rough spec

## Step 1: Write a Rough Spec (You, ~30 min)

You don't need a polished document. A SPEC is just a description of the target state — what the system should look like after the work is done.

Write it as a markdown file. Cover:
- What changes (at a high level)
- What the key interfaces or contracts are
- What the system should stop doing (deletions matter)
- Any non-obvious constraints or invariants

Don't worry about completeness. The agent will discover gaps and surface them as open questions.

Save it as something like `docs/projects/my-feature/SPEC.md`.

## Step 2: Generate the Milestone (Agent)

Run the `spec-to-milestone` workflow with your spec file path:

```
/spec-to-milestone docs/projects/my-feature/SPEC.md
```

The agent will:
1. Read your spec and the existing codebase
2. Identify current state vs. target state delta
3. Produce a milestone doc with 6-10 issues, sequencing, and dependencies

Review the milestone. Check that:
- The phase boundary makes sense (it's achievable in one go)
- The issue list covers the delta (nothing major missing)
- The sequence is logical (dependencies flow correctly)

Edit it until it reflects your intent. The milestone is your plan.

## Step 3: Harden the Milestone (Agent + You)

Run the `harden-milestone` workflow on the milestone doc:

```
/harden-milestone docs/projects/my-feature/milestones/M1-my-feature.md
```

The agent will expand every issue with acceptance criteria, scope boundaries, and verification steps. It will flag ambiguous decisions as prework prompts.

**Review the hardened milestone carefully.** This is the most important review in the pipeline. Look for:
- Acceptance criteria that are too vague or restate the task
- Scope boundaries that are too loose
- Prework prompts where you already know the answer (fill them in)

Hardening is a collaboration. The agent produces the structure; you validate the intent.

## Step 4: Break Into Issue Docs (Agent)

Run the `milestone-to-issues` workflow:

```
/milestone-to-issues docs/projects/my-feature/milestones/M1-my-feature.md
```

The agent creates one doc per issue in `docs/projects/my-feature/issues/`. Each doc inherits the context, acceptance criteria, and verification steps from the hardened milestone.

## Step 5: Prework Sweep (Agent)

Run the `prework-sweep` workflow to resolve all embedded open questions:

```
/prework-sweep docs/projects/my-feature/issues
```

The agent will iterate through every issue doc, find prework prompts, research answers, and update the docs. After the sweep, issue docs should be ready to execute with no open questions.

Review the sweep results. If any prework answers are wrong or incomplete, fix them manually.

## Step 6: Execute (Agent)

Now you're ready to run. Choose your execution mode:

**Single issue** (good for testing the pipeline):
```
/execute-issue A=myagent I=@PROJ-42 M=@M1
```

**Full milestone loop**:
```
/execute-milestone A=myagent M=@M1
```

The agent will:
1. Create an isolated git worktree
2. Load the issue doc into context
3. Implement and verify
4. Commit on a Graphite branch
5. Move to the next issue

Watch the first issue run before leaving it unattended. Once you've confirmed the pattern works, you can let it run the full milestone.

## Installing the Full Toolkit

To use these workflows with your own agent:

**Claude Code (CLAUDE.md approach):**
1. Drop the `skills/` directories into your project
2. Reference skill files in your `CLAUDE.md` with `@skills/linear-method/SKILL.md` etc.
3. Drop the workflow files into `.claude/commands/`
4. Invoke them with `/workflow-name`

**Codex custom commands:**
1. Place workflow files in your Codex commands directory
2. Place skill files where your system prompts can reference them
3. Invoke workflows by name

**Reference in system context:**
You can also paste the contents of relevant skill files directly into a system prompt or CLAUDE.md. The skill files are designed to be self-contained and readable as-is.

## Tips

**Start small.** Run the pipeline on a 2-3 issue milestone first. You'll learn more from watching one clean execution than from a 10-issue run that goes sideways.

**The hardening step is not optional.** If you skip it or rush it, the execution step will drift. Ambiguity compounds.

**Read the issue docs before executing.** After the prework sweep, spend 5 minutes reading through the issue docs. If anything feels off, fix it. The agent will execute exactly what the docs say.

**Set $WORKTREES_ROOT.** Worktrees accumulate. Point them at a directory outside your main repo so they're easy to find and clean up. Example: `export WORKTREES_ROOT="$HOME/worktrees"`.

**Graphite is optional but useful.** If you're running a full milestone, Graphite's stacking makes the PR history much cleaner. Without it, you'll end up with a bunch of flat branches — still works, just noisier to review.
