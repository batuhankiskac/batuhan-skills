---
name: agy
description: Send a message to, or hand a task to, the agy (Antigravity CLI) coding agent on Batuhan's machine. Use for requests like "agy'ye sor", "agy'ye yaptır", "agy ile yap", "agy tarafındaki modele söyle/selam ver", "işi agy'ye ver", "Gemini'ye yaptır (agy)". agy uses its own model (default Gemini 4 Hydrogen); do not confuse it with Claude's own subagents or with omp.
---

# Handing work to agy

`agy` = `/opt/homebrew/bin/agy`, Antigravity's coding agent CLI with its own model and its own tools (file read/write, terminal and so on). Claude gives it work in print mode (`-p`) and reads its output. There is no `--cwd` flag: agy works in the folder the command runs in, so `cd` first.

## 1. Model

The default model is Gemini 4 Hydrogen. If the user asks for a specific model, pass `--model <id>`; do not guess the id, list them with `agy models` (for example `gemini-4-hydrogen-high`, `gemini-3.8-flash-medium`, `claude-sonnet-5-5-medium`). Reasoning level: `--effort low|medium|high|xhigh|max`.

## 2. Send the work

One-off question or greeting:

```bash
agy -p "<message>" --print-timeout 90s 2>&1 | tail -40
```

Work inside a folder (writes files, runs commands):

```bash
cd "<absolute folder path>" && agy -p "<task>" --mode auto --print-timeout 10m --output-format json 2>&1 | tail -c 4000
```

- Permission modes (headless agy cannot ask for approval; a tool that needs a missing permission is rejected automatically):
  - `--mode plan`: read and plan only.
  - `--mode accept-edits`: may edit files but cannot run terminal commands (fails with "no output produced — a tool required the "command" permission").
  - `--mode auto`: writes files and runs commands. Coding work usually needs this.
  - `--dangerously-skip-permissions`: approves everything; do not use unless the user explicitly asks.
- `--output-format json` returns `conversation_id`, `status`, `response`, `usage`; note the `conversation_id` to continue the work.
- `--add-dir <folder>` grants access to an extra folder.
- Give the Bash call a `timeout` (up to 600000); run anything that may exceed two minutes with `run_in_background: true` and wait for the notification.
- Write the task for someone with no context: the folder, the files, what to do, what "done" means, and that a short summary is expected at the end.
- In `auto` mode agy uses tools without asking. So always run it in the folder the work belongs in; do not give agy work in a project the user did not explicitly name, or irreversible work (deleting, pushing, deploying, money).

Continue the same work:

```bash
cd "<same folder>" && agy --conversation <conversation_id> -p "<follow-up instruction>" --mode auto --print-timeout 10m 2>&1 | tail -60
```

Careful: the prompt must come right after `-p`; with `-p --conversation ...` agy takes the flag as the prompt and fails.

(`-c` continues the latest conversation in the same folder; if another agy call ran in between, `--conversation` is safer.)

## 3. Verify and report the result

- agy saying "done" is not evidence: check the changed files yourself (`git diff`, `ls`, `cat`).
- Tell the user agy's answer (quoted if useful) and what you verified, separately.

## Known errors

| Output | Meaning / fix |
|---|---|
| `no output produced — a tool required the "command" permission ...` | The mode does not allow running commands; rerun with `--mode auto`. |
| The command hangs | Pass `--print-timeout` (for example `10m`); 0 waits forever. |
