# FDE Journal: contributor guide

This repository is the **source** of the `fde-journal` Agent Skill. You are working on the skill itself, not running it. To run the pipeline, copy `fde-journal/` into your skills folder (for Claude Code, `~/.claude/skills/`) and use it from a separate workspace folder.

## Rules for changes

1. **Only `fde-journal/` ships.** Anything a user needs at runtime lives inside it. The repository holds nothing else but this file, the README and its cover image (`.github/cover.svg`), the LICENSE and the `.gitignore`.
2. **The skill is self-contained.** Nothing inside `fde-journal/` may depend on this file, on `.claude/`, or on paths outside the skill folder. Paths in skill files are relative to the skill folder, or to the user's workspace when they say so.
3. **One source of truth per contract.** File formats live in `references/workspace.md`, hard rules in `references/rules.md`, style in `references/style.md`, banned words in `scripts/banned-words.txt`. Point to them; never restate them elsewhere.
4. **No personal or client data.** No real names, emails, client names, internal URLs or credentials anywhere in the repo. Examples use invented names and `.example` domains.
5. **No network, no installs** in skill instructions or scripts. Scripts write only inside the workspace they're given, are commented for audit, and run with bash 3.2 (macOS) and perl core modules.
6. **Safety checks stay deterministic where possible.** Anything that decides whether a file reaches `out/` must be backed by a script in `fde-journal/scripts/`, not only by a prompt.
7. **Prose style** in the skill's docs follows `references/style.md`: no em dashes, no banned words.

## Before you commit

- Run `git status`: nothing under `projects/` or `portfolio/`, and no `redact.txt`, pseudonyms or `project.local.yaml`, may be staged.
- After changing a script, try it in a throwaway workspace: `init`, `init demo`, `status`, and a commit through the hook.
- After changing a role or a sub-command procedure, run the demo end to end (`init demo`, `analyze demo`, `write demo`) and compare with `examples/demo/expected/case-study.md`.
