---
name: vibe
description: Send a message to, or hand a task to, the Mistral Vibe CLI coding agent (`vibe`) installed on this machine, which runs a DeepSeek model by default. Use for requests like "ask vibe", "say hi to the vibe agent", "have vibe do it", "hand this to the DeepSeek agent in vibe". Vibe uses its own model and tools; do not confuse it with Claude's own subagents, omp or agy.
---

# Handing work to Vibe

`vibe` = `~/.local/bin/vibe` (Mistral Vibe, tested on 3.2.1), a separate coding agent CLI with its own model and tools (`read_file`, `write_file`, `edit`, `bash`, `web_search`, ...). Claude talks to it in headless mode (`-p`): one prompt in, the answer on stdout, then it exits.

## 1. Check which model will run

```bash
grep -E '^active_model|alias' ~/.vibe/config.toml
```

`active_model` is what runs (at the time of writing `deepseek-v4-1-flash-1017`, thinking `max`, priced at $0). The agent itself does not know its model name and introduces itself as "Mistral Vibe"; take the model from the config, not from its answer. If the user asks for another model, pass `--model <alias>` (aliases are the `[[models]]` entries in the config). API keys come from the macOS Keychain; never print or pass them.

## 2. Send the work

Always run Vibe inside the folder the work belongs to (`cd <folder> &&` or `--workdir <folder>`), and always set limits so a headless run cannot loop or spend: `--max-turns`, `--time-limit <seconds>`, `--max-price <USD>`.

Greeting or a question that needs no tools. Say in the prompt not to use tools: otherwise it tries `bash`, a headless run cannot approve it, and with a low turn limit it stops with no answer (`Stopped: turn_limit`).

```bash
cd "<folder>" && vibe -p "<message>. Do not use any tools, just answer." --max-turns 2 --max-price 0.05 --time-limit 90 2>&1 | tail -30
```

Read-only work (it may read files, may not change anything):

```bash
cd "<folder>" && vibe -p "<task>" --trust --enabled-tools read_file --max-turns 8 --max-price 0.5 --time-limit 300 --output-dir "<scratch>/vibe-out" 2>&1 | tail -40
```

Work that edits files: add `--approval-policy accept-edits` (file writes and edits run, `bash` still gets denied). Use `--auto-approve` (runs every command, alias `--yolo`) only when the user explicitly asked for it and the folder is one they named; never for irreversible work (deleting, pushing, deploying, money).

- `--trust` trusts the folder for this run only; without it Vibe may refuse an untrusted folder.
- `--enabled-tools` takes Vibe's tool names (`read_file`, `write_file`, `edit`, `bash`, `web_search`, `web_fetch`, `todo`, `task`...). There is no `grep` tool: it searches through `bash`, and an unknown name only produces a warning. Even with `read_file` alone the model may still try `bash`; those calls are denied and it carries on.
- `--output-dir <dir>` writes `export.json` (session id, outcome, stop reason, tokens, cost, warnings) and the session journal. Put it in the scratchpad, not in the user's project.
- Give the Bash call a `timeout`; run anything that may exceed two minutes with `run_in_background: true` and wait for the notification.
- Write the prompt for someone with no context: the folder, the files, what to do, what "done" means, and that a short summary is expected at the end. Vibe answers in the language of the prompt.

Continue the same conversation: take `session_id` from `export.json` and pass `--resume <session_id>` (tested: it remembers earlier turns). `-c` resumes the most recent session in the folder, which may be someone else's.

```bash
cd "<same folder>" && vibe -p "<follow-up>" --resume <session_id> --trust --max-turns 6 --max-price 0.5 --time-limit 300 2>&1 | tail -40
```

## 3. Verify and report

- Vibe saying "done" or "verified" is not evidence: check the changed files yourself (`git diff`, `cat`).
- Tell the user Vibe's answer (quote it if useful) and what you checked, separately. If `export.json` exists, its `outcome`, `stop_reason` and `warnings` say whether the run really finished.
- If the user has Vibe open interactively in the Terminal panel, that is a different session: a headless run does not write into it. Say so, and type into their tab only if they ask.

## Known output

| Output | Meaning / fix |
|---|---|
| `Reading API keys from the macOS Keychain` | Normal, on every run. |
| `Tool call denied: file_system.bash (needs approval, which a headless run cannot give)` | It tried a shell command. For a plain question, tell it not to use tools; for real work, either accept it working around the denial or, if the user agreed, use `--auto-approve`. |
| `Stopped: turn_limit` with no answer | Turns ran out on denied tool calls. Raise `--max-turns` or tell it not to use tools. |
| `... matches no tool` warning | Wrong name in `--enabled-tools`; see the list above. |
| Exit code 3 | `--time-limit` interrupted the run. |
