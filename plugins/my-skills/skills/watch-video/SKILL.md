---
name: watch-video
description: Have Gemini (through the agy CLI) watch a video file and report what it shows and sounds like, because Claude cannot take video as input. Use whenever a task depends on the content of a video - reviewing a rendered or edited clip, QA of generated videos, summarizing a recording or screen capture, finding the timestamp where something happens, describing a video the user points at. Not for still images (Claude reads those itself) and not for audio-only files (use `listen-audio`).
---

# Watching a video through agy (Gemini)

Claude sees images but not video. Gemini takes video natively: when agy reads
a video file, the model receives timestamped frames together with the audio
track. Claude writes the question, agy watches, Claude checks the claims that
matter. See the `agy` skill for CLI basics.

## How to run it

```bash
cd "<folder that holds the video>" && agy -p "<question about FILE.mp4>" --print-timeout 5m --output-format json 2>&1 | tail -c 6000
```

- The default mode is enough: watching only reads a file. Do not pass
  `--mode auto` unless the same call must also write files.
- agy works in the folder the command runs in. For a video elsewhere, `cd`
  there or pass `--add-dir <folder>`.
- Tell agy to read the file directly and not to extract frames with ffmpeg;
  otherwise it may fall back to stills and lose audio and motion.
- A short clip answers in about 10-15 seconds. Give the Bash call a timeout
  and run long videos in the background.
- Each call uses the Gemini account quota (`agy usage` shows what is left).

## What it can and cannot see

Checked on 2026-12-06 with a synthetic clip whose content was known in
advance: it read the on-screen text exactly, named the colours, got the
direction of a moving object, placed the scene cut at the right second and
heard the tone change pitch at the cut.

- Timestamps come at one-second resolution and frames are sampled at about
  one per second. Anything shorter than that (a single-frame glitch, a fast
  flash, exact frame counts) can be missed. For frame-accurate questions
  extract the frames yourself: `ffmpeg -ss <t> -i FILE -frames:v 1 out.png`,
  then Read them.
- Long videos have not been measured here. If a long file fails or the answer
  turns vague, split it (`ffmpeg -i FILE -c copy -f segment -segment_time 300
  part%02d.mp4`) and ask per part.
- A video on the web has to be a local file first. Download it only when the
  user asked for that video, into a scratch folder, then run the same command.

## Writing the question

A vague question gets a vague summary. Say what to look for and what form the
answer takes: scene list with timestamps, exact on-screen text, what the
audio does and when, whether a named thing happens at all. Ask it to answer
"not visible" or "not audible" instead of guessing, and to say when it is
unsure. For QA, list the checks one per line so each gets its own verdict.

## Check before relying on it

Gemini's description is a report, not proof. Before a claim decides something
(a video ships, a bug is declared fixed), spot-check it: extract the frame at
the reported timestamp with ffmpeg and Read it. Report to the user what
Gemini said and what you verified, separately.
