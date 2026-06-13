---
name: project-memory-and-delivery-discipline
description: Use when working on this project or any project that requires strict AI project memory, context review, development scheduling, documentation discipline, uv-managed Python workflows, Chinese-safe encoding, network data fetching fallbacks, worktree/subagent orchestration, and commit-based traceability. Use before implementing features, fixes, refactors, documentation updates, deployment changes, data-fetching work, or planning work so Codex reads AGENTS.md, git history, docs, and relevant code; records durable constraints into AGENTS.md; keeps development plans current; maintains complete user/deployment/developer docs; coordinates worktrees and subagents when appropriate; handles network data failures explicitly; and commits meaningful work with detailed Chinese messages.
---

# Project Memory And Delivery Discipline

## Core Rule

Build project context before changing the project. Do not implement from assumptions when the repository can answer the question.

Use `AGENTS.md` as the project memory file. If it does not exist and the task will change the project, create it and record the first set of project constraints there.

On first use in a project, write the stable rules from this skill into `AGENTS.md` so they still guide future agents when this skill is not explicitly invoked.

## Startup Workflow

At the start of a task:

1. Confirm file encodings before reading project memory, docs, plans, and source files that may contain Chinese text.
2. Read `AGENTS.md` or the existing project agent-memory file if present.
3. Inspect recent git history to understand previous work, decisions, and current direction.
4. Read relevant project documentation, including `README.md`, `docs/`, user guides, deployment guides, architecture notes, and development plans.
5. Search and read the real code related to the requested change.
6. Summarize the current project state, applicable constraints, likely affected areas, and verification approach before editing.

## AGENTS.md Memory

When a problem is found and solved, add a durable lesson to `AGENTS.md`.

Record constraints that prevent repeat mistakes:

- Root cause and correct solution for solved problems.
- Required architecture, API, data, or deployment patterns.
- Commands that must be used or avoided.
- Environment assumptions and compatibility requirements.
- Testing or verification requirements for fragile behavior.
- Python dependency and execution rules.
- Encoding rules required to read Chinese correctly.
- Network data fetching fallback and failure-handling rules.
- Worktree, subagent, branch, merge, cleanup, and review workflow rules.

Keep entries concise, actionable, and tied to observed project behavior.

## Encoding

Before reading project materials, check whether the file encoding can represent and display Chinese correctly.

If Chinese text appears garbled or the declared/default encoding does not support Chinese:

- Re-read with an explicit Unicode-capable encoding, preferably UTF-8.
- Convert or rewrite project-controlled text files to a Chinese-safe encoding when needed.
- Do not draw conclusions from garbled content.
- Record persistent encoding expectations in `AGENTS.md`.

Prefer UTF-8 without BOM for new project text files unless the project already has a different explicit convention.

## Python And uv

For Python projects, use `uv` to manage dependencies and runtime commands.

Use:

- `uv sync` after dependency or lockfile changes.
- `uv add <package>` to add dependencies.
- `uv remove <package>` to remove dependencies.
- `uv run <command>` to run Python modules, scripts, tests, and project commands.

Do not use raw `pip`, ad hoc virtualenv commands, or direct `python` execution for project workflows unless the user explicitly requests it or the repository documents an exception.

Record project-specific uv commands, Python versions, and dependency constraints in `AGENTS.md` and the project docs.

## Network Data Fetching

When a task requires data from the network, prefer the available plugin or skill workflow first.

If plugin or skill fetching fails:

1. Try fetching the same data with `curl`.
2. If `curl` fails, write a small Python script to fetch the data and run it with `uv run` in Python projects.
3. If the Python script also fails, explicitly tell the user which data could not be fetched and what methods failed.
4. If the missing data is required for later development, stop the workflow and wait for the user to handle or provide the data.
5. If the missing data can be filled in later, skip only that part, continue development, and clearly mark the unfinished part and follow-up needed in the status report, docs, or development plan.

Do not silently substitute guessed data when a required network fetch fails.

## Worktrees And Subagents

Unless the user explicitly requires monolithic single-agent development, start non-trivial project work with a main coordinator branch and git worktrees for subagent work.

The main process must:

- Coordinate the overall task and maintain the main development branch.
- Define each subagent identity, scope, branch, worktree path, inputs, expected outputs, and verification requirements.
- Track each subagent status in the development plan or another project status document.
- Merge each subagent branch back into the coordinator branch.
- Resolve or coordinate conflict fixes.
- Delete merged subagent branches and remove completed worktrees so the workspace stays clean.
- Run a final code review after all work is merged.
- Assign discovered review fixes to subagents when useful, then repeat review until it passes.

Each subagent must:

- Work only in its assigned worktree and branch.
- Handle a focused transactional task such as implementation, documentation, design, tests, or review fixes.
- Record its own status, decisions, changed files, validation results, and blockers.
- Report completion status back to the main process.

At the end of development, only the main coordinator development branch should remain unless the user asks to preserve extra branches.

## Development Plan

Maintain a dedicated development plan. If no plan exists, create `docs/DEVELOPMENT_PLAN.md`.

The plan must record:

- Current development cycle.
- Current development status.
- Completed work.
- In-progress work.
- Next development cycle.
- Detailed task breakdown.
- Known risks, blockers, and dependencies.

Update the plan whenever implementation scope, fixes, documentation, or project status changes so it reflects reality for the next AI agent.

## Documentation

Keep project documentation complete enough for a new user or maintainer to start quickly.

Maintain or create the docs that fit the project:

- `README.md` for project overview, setup, and quick start.
- User manual for product usage.
- Deployment manual for environments, configuration, release, and rollback.
- Developer guide for architecture, local development, tests, and contribution workflow.
- API, configuration, troubleshooting, or operations docs when relevant.

Update documentation in the same task when behavior, commands, deployment, configuration, or user workflows change.

## Commits

After meaningful project work, create a git commit unless the user explicitly asks not to commit.

Commit when:

- A feature is implemented.
- A bug is fixed.
- Documentation is updated.
- The development plan is updated.
- `AGENTS.md` gains or changes project constraints.

Write commit messages in Chinese. Include:

- Change summary.
- Key technical details.
- Impact scope.
- Verification method or test result.

Prefer detailed commit bodies so git history explains both what changed and why.

## Completion Checklist

Before finishing:

1. Confirm the work was based on `AGENTS.md`, git history, docs, and relevant code.
2. Update `AGENTS.md` if a reusable lesson or project constraint was discovered.
3. Update the development plan to match the actual status.
4. Update user, deployment, developer, or API documentation when behavior changed.
5. Record any unresolved network data gaps and whether they blocked or were deferred.
6. Run appropriate validation.
7. Commit meaningful completed work with a detailed Chinese message, unless the user explicitly requested no commit.
