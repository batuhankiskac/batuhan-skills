---
name: gorsel-uret
description: Generate images (article covers, illustrations, icons, social posts) through Antigravity's Gemini image model, because Claude cannot produce raster images itself. Use whenever a task needs a picture file - "görsel üret", "resim oluştur", "kapak görseli", "800x800 görsel", "illüstrasyon" - including batches for many articles. Not for charts or diagrams that code can draw (SVG, matplotlib).
---

# Image generation via Antigravity (Gemini)

Batuhan's standing preference (2026-11-28): every image Claude needs is generated with Antigravity's Gemini models, not drawn with code or faked. Claude writes the prompt, agy generates, Claude checks the result.

## How it works

`agy` (see the `agy` skill for CLI basics) has an `image-generator` subagent with a `generate_image` tool. Asking agy in print mode to generate and save an image works:

```bash
cd "<output folder>" && agy -p "<task>" --print-timeout 10m --output-format json 2>&1 | tail -c 3000
```

- Do not pass `--mode auto`: this account does not have it; the default mode already lets agy save files and run `sips`.
- The raw image lands in `~/.gemini/antigravity-cli/brain/<conversation_id>/` as JPG at about 1024x1024; ask agy to convert/copy it into the target folder with the exact file name. Then resize yourself to be sure: `sips -s format png -z 800 800 in.png --out out.png` (or `-s format jpeg` for jpg).
- One image takes about 30-40 seconds. Several images per agy call work (state each file name and prompt as a numbered list); for large batches run a few agy calls in parallel in separate folders, in the background, rather than one huge call that might time out.

## Writing the prompt

Gemini is good at clean editorial illustrations. Say the subject, style, palette, composition and what must not appear. For a consistent set (one website, one series) fix a shared style line and reuse it in every prompt so the images look like a family. Defaults that usually work for health/editorial content: no text or letters in the image (models misspell, especially Turkish), no real people's faces or logos, no gore, needles or blood unless the user wants them, square composition with a clear central subject.

## Check before handing over

agy saying "done" is not proof. Open every image with Read: right subject, no garbled text, no anatomical errors, nothing that contradicts the article (for medical sites: no before/after imagery, nothing implying a guaranteed cure). Regenerate the bad ones with a corrected prompt. Verify size with `sips -g pixelWidth -g pixelHeight`.
