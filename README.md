# Luna Worker

Luna-worker: A Codex subagent that uses Caveman to reduce reporting tokens for code review, testing, and debugging.
> 一個使用 Caveman 壓縮回報、降低輸出 token 的 Codex 子代理。

Configuration:

- Agent: `luna_worker`
- Model: `gpt-5.6-luna`
- Reasoning effort: `max`
- Default sandbox: `workspace-write`
- Reporting style: Caveman `full`


## Caveman Reporting

Luna Worker uses the project [Caveman skill](.agents/skills/caveman/SKILL.md) at `full` intensity for status updates and final reports. Caveman uses compressed, technically precise wording to reduce report/output tokens by removing filler and shortening status updates.

Caveman reduces visible output only; it does not guarantee lower total task-token use. Delegating work to subagents can still add reasoning and context tokens. Caveman affects concise reporting only: it must not alter code, commands, file paths, API names, symbols, or exact error strings. Luna Worker uses normal clear language for security warnings, destructive confirmations, and multi-step instructions where compressed wording could be ambiguous.

## Project Structure

```text
.
├── .codex/
│   └── agents/
│       └── luna-worker.toml
├── .agents/
│   └── skills/
│       ├── luna-worker/
│       │   ├── SKILL.md
│       │   └── agents/openai.yaml
│       └── caveman/
│           ├── SKILL.md
│           └── README.md
├── .gitignore
├── LICENSE
└── README.md
```

## Installation

Keep `.codex` and `.agents` in the repository root so Codex can discover the project agent and skills.

Enable project agents in `~/.codex/config.toml`:

```toml
[agents]
enabled = true
```

Restart Codex after changing the configuration if the agent or skills do not appear.

## Use

Request Luna Worker through the `$luna-worker` skill.

Code review:

```text
$luna-worker Review current branch against main. Return severity-ranked findings with precise file and line references, plus missing test coverage.
```

Unit testing:

```text
$luna-worker Add focused deterministic unit tests for the payment service. Run the narrowest relevant test command and report exact results.
```

Debugging:

```text
$luna-worker Reproduce the intermittent checkout failure, gather evidence, identify root cause, make the smallest authorized fix, and rerun relevant verification.
```

You can also find and invoke the skill through `/skills` by selecting `luna-worker`.


## Permissions

- Use `read-only` access for review-only tasks.
- Use `workspace-write` access when authorized work requires tests or code changes.
- Preserve unrelated user changes.
- Do not broaden scope or rewrite working code without evidence.
- Use clear normal language for security warnings and destructive confirmations.

## Limits

- Luna Worker handles one bounded software-quality task at a time.
- It should not claim success without fresh verification.
- It should avoid style-only review comments unless they conceal a real defect.
- If blocked, it must state the missing evidence or permission and provide actionable next steps.

## Validation

Validate the bundled skills with:

```powershell
python "$HOME\.codex\skills\.system\skill-creator\scripts\quick_validate.py" .agents\skills\luna-worker
python "$HOME\.codex\skills\.system\skill-creator\scripts\quick_validate.py" .agents\skills\caveman
```

## Paste-Ready Codex Action

```text
Use the `$luna-worker` skill to delegate one bounded software-quality task to the project custom agent `luna_worker`.

Requirements:
1. Use the project Caveman skill at `full` intensity for status and final responses.
2. Stay within the assigned scope and preserve unrelated user changes.
3. For code review, return severity-ranked findings with precise file and line references and missing test coverage. For unit testing, add or improve focused deterministic tests, run the narrowest relevant test command first, and report exact results. For debugging, reproduce the failure, gather evidence, identify root cause, make the smallest authorized fix, and rerun relevant verification.
4. Return a verdict or root cause, findings or changes, verification evidence, and remaining risks or blockers.
5. Do not claim success without fresh verification.

Task: Replace this line with the concrete task for Luna Worker.
```

## License

[MIT](LICENSE) 
### If u like, get me the star.

##  Credits

Caveman reporting method and skill: [caveman](.agents/skills/caveman/SKILL.md). It favors terse, technically accurate output to reduce report/output tokens where clarity remains intact.
