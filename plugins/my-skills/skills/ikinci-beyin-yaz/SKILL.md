---
name: ikinci-beyin-yaz
description: Write notes to Batuhan's second brain (Obsidian vault ~/IkinciBeyin) from any project or session. Use for requests like "ikinci beyne yaz", "not al", "beyne kaydet", "bunu hatırla", and when a meaningful piece of work ends and its result or decision should be kept. When working inside the vault itself, the vault's own `beyin` skill applies instead.
---

# Writing to the second brain (from any session)

Vault: `~/IkinciBeyin` (CLI: `python3 ~/IkinciBeyin/beyin.py --vault ~/IkinciBeyin ...`).
The full protocol lives in `~/IkinciBeyin/.agents/skills/beyin/SKILL.md`. This skill is the shortcut; for anything not covered here (person-note details, the task contract, compaction, conflicts) read that one.

Notes in the vault are written in Turkish, like the user's own notes; the vault paths below are literal.

## 1. Decide what goes where

| Information | Target |
|---|---|
| Project summary, architecture, what was done, what is left, decisions | `knowledge/<project>-proje-ozeti.md` (`kind: fact`, `project: <project>`) |
| A user rule or correction that belongs to ONE project | `projects/<project>/Kurallar.md`, plus a one-line pointer in `🔮 850-Companion/Kurallar.md`: `- [kapsam: <project>] <project> işinde önce projects/<project>/Kurallar.md dosyasını oku.` |
| A user rule that applies to all work | `🔮 850-Companion/Kurallar.md` (dated, 1–2 lines) |
| This session's handoff card | Top of `🔮 850-Companion/Last-Session.md`: `## YYYY-MM-DD HH:MM · <label> · <session_id[:8]>`; what we did / why / `**Karar:**` lines / open items / next step / links. Edit ONLY your own card, ≤3000 characters. |
| An ongoing open topic | `🔮 850-Companion/Threads.md` → `### <topic>` under `## Active Threads`; owner + status + next step, updated in place. A finished topic becomes one line under `## Closed Threads`. |
| A person | `notes/kisiler/<first-last>.md` (`kind: person`; details in the main skill) |
| A task | `beyin.py task-create` (schema in the main skill) |
| A new knowledge note | Add one line to `knowledge/index.md` |

A decision or preference the user states directly is not an inference; write it without waiting to be asked. Your own guesses are not written down as facts.

## 2. Write with the helper script

Do NOT edit existing notes directly with file tools. The script reads the sha itself, calls `note-create` / `note-edit` and runs `sync` at the end. It is `scripts/beyin_yaz.py` in this skill's folder (the base directory shown when the skill loads; in the local install `~/.agents/skills/ikinci-beyin-yaz`):

```bash
python3 <skill-folder>/scripts/beyin_yaz.py ops.json
```

`ops.json` is a list of operations (keep the temporary file in the scratchpad):

```json
[
  {"create": "knowledge/ornek-proje-ozeti.md", "text": "# Başlık\n\nGövde", "metadata": {"kind": "fact", "project": "ornek", "visibility": "internal"}},
  {"new": "projects/ornek/Kurallar.md", "content": "# Ornek kuralları\n\n- 2026-11-09: ...\n"},
  {"edit": "🔮 850-Companion/Threads.md", "edits": [{"old": "text that occurs exactly once", "new": "new text"}]}
]
```

- `create`: a new `knowledge/` or `notes/` record (refused if it exists).
- `new`: a new file in another folder (for example `projects/<project>/Kurallar.md`); refused if it exists.
- `edit`: an existing note; every `old` must occur exactly once in the file. Look at the current text first with `python3 ~/IkinciBeyin/beyin.py --vault ~/IkinciBeyin note-read "<path>"`.
- If an operation fails, the script stops and says which one; on a conflict, re-read and rebuild the edit while keeping the other text.

## 3. Close with a receipt

```bash
python3 ~/IkinciBeyin/beyin.py --vault ~/IkinciBeyin receipt --harness claude \
  --event-id <topic-date-unique> \
  --summary "Ne kaydedildi ve sonuç.
Öğrenilen: <tek cümle> | yok (<gerekçe>)" \
  --ref <changed vault-relative path> --ref ...
```

Set `--harness` to the client you are running in (`claude`, `codex`, `opencode`...). For results outside the vault add `--link https://...`. Do not say it was saved until the output shows `"status": "succeeded"`.

## Don't

- Write tokens, passwords, API keys, student numbers, raw logs or transcripts.
- Change other sessions' Last-Session cards, older sections or unrelated notes.
- Hand-edit `daily/v3/`, `knowledge/v3/outcomes.md` or `receipts/` (generated automatically).
- If Last-Session exceeds 3000 or Threads exceeds 8000 characters, run `beyin.py companion-compact` first.
- If the user said not to write to memory ("hafızaya yazma"), write nothing.
