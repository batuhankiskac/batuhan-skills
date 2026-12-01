---
name: nvidia-nim
description: Read before handing work to omp on an NVIDIA NIM model (free build.nvidia.com key, model names `nvidia/...`). Use when omp's default model starts with `nvidia/`, when the user mentions "NIM" or "nvidia", or before running omp as parallel subagents. Covers managing the free tier's limits (~40 requests per minute per key, variable speed, models that sometimes drop). The omp skill has the invocation commands; this skill adds the rules on top of it.
---

# omp subagents on NVIDIA NIM

The NIM key is free and practically unlimited, but it has three weaknesses. The
goal here is that work does not die halfway because of them: few requests, low
parallelism, constant liveness checks, and resuming without losing work after a cut.

| Constraint | What it means in practice |
|---|---|
| ~40 requests/minute per key | The limit belongs to the **key**: every omp process running at once and omp's own internal subagents draw from the same pool. In an agent loop every turn (after each tool call) is one request; a single fast agent can send 10-20 requests a minute. |
| Variable speed | The same model can be fast for an hour and then very slow. Long work can take long; "slow" and "stuck" have to be told apart. |
| Models drop | 5xx, timeouts, dropped connections, `not found` or no answer at all happen. Free preview models (`*-preview`) are more fragile. |

omp already retries 429s and transient errors itself (`retry.maxRetries` 10,
backoff growing up to 5 minutes). So Claude does not need to resend on a 429;
the real dangers are opening new processes while omp waits, which drains the pool
further, and not noticing a process that hung silently.

## First: will NIM run?

```bash
grep -A2 'modelRoles:' ~/.omp/agent/config.yml
```

If `default:` starts with `nvidia/`, this skill applies. The user's rule: normally
do not pass `--model`, use the default. The exception is the "model dropped" case below.

## Request budget

- **Default parallelism is 2 omp processes**, 3 if the work is light (few tool
  calls, mostly reading). More than that overflows the 40/min pool, everything
  falls into a 429 loop and slows down together. With many pieces, queue the
  rest and start the next one when one finishes.
- Start processes a few seconds apart, not all at once; the first turns
  (reading context) are the busiest moment.
- Stop omp from opening its own subagents; each internal subagent sends requests
  from the same key and Claude cannot count them. Put it in the task text or use
  `--append-system-prompt "Do not spawn subagents or parallel tasks; work sequentially yourself."`
- Cut the number of turns: write the task with full context (exact file paths,
  relevant function names, expected output, definition of done). The fewer turns
  omp spends exploring, the fewer requests it sends. Claude can paste short
  context it has already read into the task.
- Do not split small jobs into separate processes; give several related small
  jobs as one task.
- If something else is also using NIM at the same time (including the user's own
  open omp session), lower the budget accordingly; if unsure, start with 1 process.

## Running: so liveness can be watched

Do not run real work with `--no-session`: the session record is both the liveness
signal and what lets you continue from where it stopped with `-c` after a cut.

```bash
omp -p --cwd "<folder>" --max-time 20m \
  --append-system-prompt "Do not spawn subagents. Write progress notes to <folder>/.omp-progress.md after each finished step." \
  "<task>" > "<log>" 2>&1
```

- Start it in Bash with `run_in_background: true`; a notification arrives when it ends.
- `--max-time` is a hard ceiling so a hung process does not wait forever. NIM is
  slow, so give a bit more than you would for Claude models.
- For long work, ask omp to write progress to a file and to split the work into
  small, self-contained steps; if it is cut, what was done is not lost.

### Noticing a hang

omp's session is a `.jsonl` file under `~/.omp/agent/sessions/`, in a folder whose
name comes from the working folder's path (home prefix dropped, `/` replaced by
`-`); it grows with every message. If the file has not changed for a few minutes,
the process is most likely stuck (it may also be a 429 wait; check the log). Watch
this with Monitor waiting on a single condition, not a polling loop: wake when the
process ends or when the session file has been unchanged for ~5 minutes.

```bash
# stall watcher: exits when omp is gone or its newest session file is stale
dir=$(/bin/ls -td ~/.omp/agent/sessions/*"$(basename "<folder>")"/ | head -1)
until ! pgrep -f "omp -p --cwd <folder>" >/dev/null || \
  [ $(( $(date +%s) - $(stat -f %m "$(/bin/ls -t "$dir"/*.jsonl | head -1)") )) -gt 300 ]; do sleep 30; done
```

Claude can keep working on other things while long work runs; do not put omp on the critical path.

## When something fails

| Symptom | What to do |
|---|---|
| 429 / rate limit in the log, process still alive | omp is waiting by itself. Do not open new processes; postpone queued ones if needed. |
| Session file stale for a long time, no progress in the log | Stop the process (TaskStop / `pkill -f`) and continue it in the same folder with `omp -p -c --cwd "<folder>" "Continue where you left off; check .omp-progress.md."`. Do not restart from scratch. |
| `not found`, 5xx, connection error, no answer to the first request | The model may be down. Confirm with one request: `omp -p --no-session --no-tools "ping"`. If it is down, continue on another NIM model (`omp models find nvidia`, preferring large-context models with thinking) with `--model nvidia/<model>`, and tell the user you switched models. |
| The same piece fails twice | Do not insist on NIM: give the piece to a Claude subagent (model-routing) or do it yourself. The free tier is not worth waiting on. |

## Result

omp saying "done" is not evidence; NIM models can report half-finished work as
complete. Check the diff, the files and any tests yourself. Tell the user briefly
which model ran, whether there was a cut and resume, and what you verified.
