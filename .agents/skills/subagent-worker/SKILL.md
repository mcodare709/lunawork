---
name: subagent-worker
description: Use when the user explicitly asks for Subagent Worker, `$subagent-worker`, or delegated code review, focused unit-test work, reproducible debugging, or root-cause analysis in the current project.
---

# Subagent Worker

## Overview

Delegate one bounded software-quality task to the right project agent — the skill picks `subagent_worker` or `subagent_worker_debug` for you based on task type (see Workflow step 2). You invoke `$subagent-worker` once; you never need to name the target agent yourself. Return verified evidence, not unsupported success claims.

> Note: each agent's actual behavior is defined in its own file under `.codex/agents/` — `subagent-worker.toml` for `subagent_worker` (review/tests), `subagent-worker-debug.toml` for `subagent_worker_debug` (root-cause debugging). The Workflow below describes what the parent agent should request and expect from each — if you change a responsibility in one file, update the other to match.

## Workflow

1. Extract exact target, constraints, and expected result from user request.
2. Select agent type by task category: `subagent_worker` for code review or unit-test work (`high` reasoning effort), `subagent_worker_debug` for reproducing failures or root-cause debugging (`max` reasoning effort). When spawn supports context-fork control, do not use a full-history fork with an explicit agent type; provide a complete task-local brief instead.
3. Tell child to use project `caveman` skill at `full` intensity, preserve unrelated changes, and stay inside assigned scope.
4. For review, request findings by severity with file and line references. For tests, request focused deterministic coverage and exact test output. For debugging, require reproduction, evidence, root cause, smallest authorized fix, and fresh verification.
5. Wait for child completion. Return findings, changes, commands, results, and blockers.

## Permissions

- Use read-only permission for review-only work.
- Require workspace-write permission before tests or fixes change files.
- Use clear normal language for security warnings or destructive confirmations.

## Output Contract

Return verdict or root cause, findings or changes, verification evidence, then remaining risks or blockers. Use Caveman `full`: terse prose, intact technical substance. Preserve exact code, paths, commands, API names, and error strings.

## Example

User: `$subagent-worker review current branch against main and check missing tests`

Action: Spawn one `subagent_worker`, pass branch scope and review criteria, wait, then return severity-ranked findings and test gaps.

User: `$subagent-worker reproduce the intermittent checkout failure and find root cause`

Action: Spawn one `subagent_worker_debug`, pass failure description and reproduction context, wait, then return root cause, evidence, fix, and verification.

## Common Mistakes

- Generic worker instead of `subagent_worker`/`subagent_worker_debug`: select the exact custom type matching the task category.
- Using `subagent_worker` (not `_debug`) for open-ended debugging: escalate instead of forcing it at the wrong effort level.
- Explicit agent type with full-history fork: use task-local context.
- Reporting before child finishes: wait.
- Claiming tests pass without fresh output: include exact command and result.
- Compressing code or safety warnings: Caveman changes prose only.
