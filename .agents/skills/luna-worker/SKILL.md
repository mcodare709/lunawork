---
name: luna-worker
description: Use when the user explicitly asks for Luna Worker, `$luna-worker`, or delegated code review, focused unit-test work, reproducible debugging, or root-cause analysis in the current project.
---

# Luna Worker

## Overview

Delegate one bounded software-quality task to project agent `luna_worker`. Return verified evidence, not unsupported success claims.

## Workflow

1. Extract exact target, constraints, and expected result from user request.
2. Select custom agent type `luna_worker`. When spawn supports context-fork control, do not use a full-history fork with an explicit agent type; provide a complete task-local brief instead.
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

User: `$luna-worker review current branch against main and check missing tests`

Action: Spawn one `luna_worker`, pass branch scope and review criteria, wait, then return severity-ranked findings and test gaps.

## Common Mistakes

- Generic worker instead of `luna_worker`: select exact custom type.
- Explicit agent type with full-history fork: use task-local context.
- Reporting before child finishes: wait.
- Claiming tests pass without fresh output: include exact command and result.
- Compressing code or safety warnings: Caveman changes prose only.
