---
name: listen-audio
description: Have Gemini (through the agy CLI) listen to an audio file and report what is in it, because Claude cannot take audio as input. Use whenever a task depends on the content of a recording - transcribing speech, summarizing a voice note or meeting, checking a generated voice-over or narration, describing music or sound effects, finding when something is said. Not for video files (use `watch-video`, which hears the audio track too).
---

# Listening to audio through agy (Gemini)

Claude cannot hear. Gemini takes audio natively: when agy reads an audio file
the model receives the sound itself, so it can report words, voices, tone,
music and sound events, not only a transcript. See the `agy` skill for CLI
basics.

## How to run it

```bash
cd "<folder that holds the audio>" && agy -p "<question about FILE.mp3>" --print-timeout 5m --output-format json 2>&1 | tail -c 6000
```

- The default mode is enough; listening only reads a file. For a file
  elsewhere, `cd` there or pass `--add-dir <folder>`.
- Tell agy to listen to the file directly and not to run a transcription
  tool, so the answer comes from the model's own hearing.
- If a format is refused, convert it first: `ffmpeg -i in.ext out.mp3`.
- Each call uses the Gemini account quota (`agy usage`).

## What to expect

Checked on 2026-12-06 with a generated spoken sentence whose text was known:
the words came back correct and the voice was recognised as synthetic. Two
limits showed up or remain open:

- The transcript is normalised, not verbatim: "four thirty" came back as
  "4:30" and "seventeen" as "17". When exact wording matters (quotes,
  subtitles), ask for a verbatim transcript with numbers spelled as spoken.
- Long recordings, several speakers and noisy audio have not been measured
  here. For a long file split it (`ffmpeg -i FILE -f segment -segment_time
  600 -c copy part%02d.mp3`) and ask per part.

## Writing the question

Say what you need: a transcript, a summary, who speaks when, the mood of the
music, whether a specific phrase is said and at what time. Ask it to mark
unclear words as `[unclear]` instead of filling them in, and to give
timestamps when the answer will be used to cut or sync something.

## Check before relying on it

There is no second sense to check with, so treat names, numbers and quotes as
unverified until confirmed. For a claim that decides something, ask a second
time with a narrower question (or cut that passage out with ffmpeg and ask
about it alone) and compare the answers. Tell the user what Gemini heard and
how far it was checked.
