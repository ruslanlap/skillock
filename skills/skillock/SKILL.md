---
name: skillock
description: Use when the user asks to install, update, or remove an AI agent skill from GitHub or any external source. Scans the skill BEFORE install (prompt injection, data exfiltration, credential harvesting, destructive commands), pins SHA-256 in a TOML lockfile, and deploys to Claude Code, Codex, Agents, and Cursor in one command.
---

# skillock — install skills without executing them blind

A skill is instructions your agent will obey plus shell commands it will run.
Copy-pasting a repo into `.claude/skills/` executes none of that review path.
skillock scans first, installs second, and remembers what it installed.

## When to use

- User asks to install/try a skill from GitHub, a gist, or a marketplace
- User wants one skill deployed to several agents (claude, codex, agents, cursor)
- User asks "what skills are installed?" or wants an update/audit of installed skills

## How to install a skill

One-off, no global install needed (Python ≥3.11, zero deps):

```bash
# preview the scan verdict and the deploy plan without touching anything
uvx skillock add owner/repo --skill my-skill --agents claude,codex --dry-run

# real install
uvx skillock add owner/repo --skill my-skill --agents claude,codex
```

Other subcommands: `list` (what is installed + lockfile hashes),
`update --dry-run` (diff against pinned commit), `audit` (re-scan everything),
`remove`.

## Reading the output

- A `P0` finding blocks the install by default — do NOT bypass it with `--yes`.
  Report the finding to the user verbatim (rule ID, file, line, snippet) and let
  them decide.
- `--yes` skips the interactive confirm only; it never skips a P0 block.
- The scanner is heuristic, not a sandbox. A clean scan is not proof of safety;
  runtime permissions and human review remain separate controls.

## Hard rules

1. Never install a skill whose scan reported P0 findings without explicit user
   approval of those findings.
2. Always `--dry-run` first when installing from an untrusted source.
3. On `update`, a changed diff means re-review — a skill you vetted once can
   change upstream.
