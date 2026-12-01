---
name: omp
description: Send a message to, or hand a task to, the omp (oh-my-pi) coding agent on Batuhan's machine. Use for requests like "omp'ye sor", "omp'ye yaptır", "omp tarafındaki modele söyle/selam ver", "işi omp'ye ver", "omp ile dene". omp uses its own model (the default in its config); do not confuse it with Claude's own subagents.
---

# Handing work to omp

`omp` = `/opt/homebrew/bin/omp`, a separate coding agent CLI with its own model and its own tools (file read/write, bash and so on). Claude gives it work from the command line in print mode (`-p`) and reads its output.

## 1. Check which model will run

```bash
sed -n '/modelRoles:/,/^[a-zA-Z]/p' ~/.omp/agent/config.yml | head -5
```

The `default:` line is the model omp will use. If it starts with `nvidia/` (free NVIDIA NIM: ~40 requests per minute per key, variable speed, models that sometimes drop), read the `nvidia-nim` skill first; it covers parallelism, liveness checks and resuming after a cut. If the user asks for a specific model, pass `--model "<provider/model>"`; if you do not know the model name, look it up with `omp models find <pattern>` rather than guessing.

## 2. Send the work

One-off question or greeting (leaves no session record):

```bash
omp -p --no-session "<message>" 2>&1 | tail -40
```

Work inside a folder (reads/writes files, runs commands):

```bash
omp -p --cwd "<absolute folder path>" --max-time 10m "<task>" 2>&1 | tail -60
```

- Give the Bash call a `timeout` (up to 600000 for long work); run anything that may exceed two minutes with `run_in_background: true` and wait for the notification.
- Write the task for someone with no context: the folder, the files, what to do, what "done" means, and that a short summary is expected at the end.
- In print mode omp uses tools without asking (writes files, runs commands). So always point `--cwd` at the folder the work belongs in; do not give omp work in a project the user did not explicitly name, or irreversible work (deleting, pushing, deploying, money).
- `--max-cost <USD>` caps spend; use it when a paid model is the default.

Continue the same work (resumes the last session; work started with `--no-session` cannot be resumed):

```bash
omp -p -c --cwd "<same folder>" "<follow-up instruction>" 2>&1 | tail -60
```

## 3. Verify and report the result

- omp saying "done" is not evidence: check the changed files yourself (`git diff`, `ls`, `cat`).
- Tell the user omp's answer (quoted if useful) and what you verified, separately.

## Known errors

| Output | Meaning / fix |
|---|---|
| `403 An active OpenCode Go subscription is required` | The default model `opencode-go/...` needs a subscription (including the `*-free` ones). Ask the user to change the model in omp, or pass a working model with `--model`. |
| `Model "..." not found` | Wrong model name; find the right one with `omp models find <pattern>`. |
| `ENAMETOOLONG ... mkdir ~/.omp/agent/sessions/...` | The folder path is too long (for example Claude's scratch/scratchpad folders) for the session folder name. Use `--no-session`, or run the work in a folder with a short path. |
| Starting inside `~` switches to a temp folder | Pass `--cwd` (or deliberately `--allow-home`). |
