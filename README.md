<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
    <img src="assets/logo.png" width="220" alt="Ponytail Pro">
  </picture>
</p>

<h1 align="center">Ponytail Pro</h1>

<p align="center">
  <strong>Codex is not the problem. Windows is the hard mode.</strong><br>
  <sub>A Windows-aware coding skill that helps AI agents spend fewer tokens on failed commands, wrong paths, mojibake, and unnecessary file reads.</sub>
</p>

<p align="center">
  <a href="LICENSE">MIT License</a> · <a href="NOTICE.md">Upstream Notice</a> · Works with Codex, Claude Code, OpenCode, Gemini, Copilot, Hermes and Pi-style agents
</p>

---

## The Point

Most AI coding tools do not fail because they cannot write code.

They fail because the session slowly turns into a Windows debugging tax:

- a Bash command lands in PowerShell,
- a path with spaces or Chinese characters is quoted wrong,
- console output becomes mojibake,
- a text replacement silently misses,
- the agent retries the same broken command,
- then it reads more files to explain the failure,
- and the token bill grows before the actual bug is touched.

Ponytail Pro is built for that problem.

It keeps the useful idea from Ponytail: do not build more than the task needs.
Then it adds a second discipline: do not waste the session fighting Windows blindly.

> Ponytail reduces over-building. Ponytail Pro reduces Windows trial-and-error.

## My Philosophy

This is not a "make AI write tiny code at all costs" prompt.

Small code is only good when it is still correct, safe, and maintainable.
The real goal is smaller waste:

- fewer irrelevant files opened,
- fewer failed shell attempts,
- fewer unchanged retries,
- fewer hand-written replacements when a parser exists,
- fewer new abstractions when the codebase already has a pattern,
- fewer tokens spent explaining preventable mistakes.

Ponytail Pro tells the agent to be lazy about the solution, not lazy about understanding the task.

## What It Changes

Before editing, the agent has to follow a stricter operating order:

```text
1. Name the exact target.
2. Search first; open only files with evidence.
3. On Windows, preflight shell, path, quoting, encoding, and parser choice.
4. If a command fails, classify the failure before retrying.
5. Reuse codebase patterns, stdlib, native platform features, or installed libraries.
6. Only then write the smallest correct diff.
```

The result is not magic. It is just fewer avoidable detours.

## Windows Guardrails

Ponytail Pro pushes the agent to:

- use PowerShell-native commands on Windows,
- prefer `-LiteralPath` for exact paths,
- quote paths with spaces or non-ASCII characters,
- avoid copying POSIX-only patterns into PowerShell,
- treat mojibake as a real signal, not something to ignore,
- use structured parsers for JSON, TOML, YAML, XML, and config edits,
- avoid regex surgery when the file has a proper format,
- never rerun the same failed command unchanged,
- avoid reading the whole repo just because one command failed.

## Modes

| Mode | Use it when | Behavior |
|------|-------------|----------|
| `lite` | You want a light nudge | Keep the change small and point out the simpler route. |
| `full` | Default daily mode | Search budget, Windows preflight, reuse-first implementation. |
| `ultra` | You are paying close attention to tokens | No speculative reads, no speculative code, no unchanged retries. |
| `off` | You want normal agent behavior | Stops injecting Ponytail Pro context. |

Commands:

```text
/ponytail-pro lite
/ponytail-pro full
/ponytail-pro ultra
/ponytail-pro off
```

The original `/ponytail` command is still supported for compatibility.

## When It Helps Most

Ponytail Pro is most useful on tasks like:

- Windows PowerShell fixes,
- projects stored under Chinese or space-containing paths,
- config edits where JSON/TOML/YAML parsing matters,
- small bug fixes where the agent wants to scan too much,
- frontend changes where native browser controls already solve the problem,
- dependency decisions where the repo already has a library,
- sessions where failed commands are burning more tokens than the code change.

## What It Must Not Do

Ponytail Pro is not permission to cut safety.

It must not remove:

- validation at trust boundaries,
- authentication or authorization checks,
- data-loss handling,
- accessibility requirements,
- error handling that users depend on,
- tests or verification for non-trivial logic,
- compatibility that the project already supports.

The rule is simple:

> Shortest safe path, not shortest possible code.

## Install

This fork is named `ponytail-pro`. If you publish it as your own GitHub repository, use that repository URL in your agent's plugin marketplace or local plugin path.

### Local OpenCode

```json
{
  "plugin": ["./.opencode/plugins/ponytail-pro.mjs"]
}
```

### Codex / Claude Code

Use the plugin UI or marketplace flow for your fork, then trust the lifecycle hooks after reviewing them.

The hooks are intentionally small. Their job is to inject the current Ponytail Pro mode and keep mode state in sync.

## Benchmark It Fairly

Do not measure only lines of code.

For Ponytail Pro, the important measurements are:

- files opened,
- commands executed,
- failed commands,
- repeated commands without changes,
- tokens used,
- final diff size,
- correctness,
- whether safety checks stayed intact.

A fair comparison is:

```text
baseline agent
vs upstream Ponytail
vs Ponytail Pro on the same Windows-heavy tasks
```

Good benchmark tasks include PowerShell errors, Chinese path handling, config edits, failed replacement recovery, and small feature changes where the agent is tempted to over-read or over-build.

## Attribution

Ponytail Pro is a Windows-aware derivative of the original Ponytail project by Dietrich Gebert.
The project remains MIT licensed. See `LICENSE` and `NOTICE.md` for attribution.

The positioning, Windows guardrails, and Pro operating rules in this fork are focused on one idea:

> Not more AI. Less avoidable AI waste.
