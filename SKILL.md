---
name: ui-explainer-reel
description: Builds 9:16 animated "UI explainer" reels as MP4 from a JSON config. The look is a clean light grid background with soft glow blobs, a pill label plus heavy-sans headline with a serif-italic accent word, macOS-style window mockups (folders, typing prompts, checklists, progress bars, storyboards), karaoke caption pills where the spoken word lights up, blurred ghost keywords, ribbon tapes, ring timer, old-vs-new phones and a dark brand card with a Follow button. Re-themes to any single accent color. Use this skill whenever the user wants a reel, short, Instagram/YouTube Short, TikTok-style step-by-step tutorial, how-to explainer or "N steps to do X" video in this style, wants to copy or recreate a reference reel's style/animation/UI with new content, wants to change its color, brand, text or scenes, or asks for a reusable template of it. Trigger even if they only say "make a video like this reference" for a clean tutorial reel. Not for slide decks, real footage editing, or voice-over generation.
compatibility: Python 3, playwright + Chromium (or local Chrome), ffmpeg, numpy, Pillow (optional, for contact sheets). Fonts used if installed - Archivo Black, Inter, Crimson Text, DejaVu Sans Mono, Nirmala UI (fallbacks exist).
---

# UI Explainer Reel

A config-driven generator. One JSON file describes the whole video (brand, accent color, scenes, captions, optional `thumbnail` block).
`build.py` turns it into an HTML page where every frame is a pure function of time, `render.py`
screenshots it frame by frame with Chromium and encodes an MP4, `audio.py` synthesizes a soft
lo-fi bed with whoosh/pop sounds timed to the cuts (and can mix a real voiceover at 100% over a subtle 14% bed + UI SFX),
and `thumbnail.py` renders impression-driving High-CTR `16:9` and `9:16` thumbnails. Output: 720x1280, 30 fps.

The look came from analysing a reference reel (scene by scene) and rebuilding it with new content. The
bundled `assets/example.config.json` is that exact 90-second video (green accent). Start from it.

## Workflow

1. **Gather** (ask only what is missing, in one short message): topic, brand name + handle, accent
   color (any hex, default green `#1fcd7b`; electric blue `#2563eb` works great on white backgrounds; the template's native purple is `#793de2`), number of
   steps, rough length (default about 60-90 s, or exact duration of the user's voiceover), language (English or **Hinglish**). If the user supplied a reference video,
   analyse it first (see "Copying a reference" below) and mirror its scene order.
2. **Sync to voiceover (if the user supplied an audio file):**
   Run `python scripts/audio.py --detect-pauses voiceover.mp3` to inspect the exact duration and speech-pause timestamps (`silence_start` / `silence_end`). Align every scene `dur`, visual reveal, and `caps` timestamp to those pauses so total video length matches the audio.
3. **Write the config**: copy `assets/example.config.json` to the work folder and replace the text.
   Scene and beat types, and every field, are in `references/scene-types.md` (read it before
   editing). Keep headlines short; use `*word*` for the serif-italic accent word.
   Add an optional `"thumbnail"` block for High-CTR thumbnails (`badge`, `before`, `after`, `after_tag`, `headline`, `chips`, `cta`, `sub`, `shots`).
4. **Build**: `python scripts/build.py my.config.json --out-dir work/`
   (writes `work/reel.html` and `work/timeline.json`; total duration = sum of scene durations).
5. **Preview stills** and look at them before the long render:
   `python scripts/render.py test work/ 4 22.5 41 60` then view `work/test/*.png`
   (make a contact sheet with Pillow if there are many). Fix overlaps, long text, bad timings.
6. **Audio (Voiceover + Subtle UI Sound Effects & Soft Bed)**:
   - With user voiceover (recommended mix: 100% voiceover + 14% lo-fi bed & UI whooshes/pops/chimes):
     `python scripts/audio.py work/timeline.json work/audio.wav --voiceover voiceover.mp3 --bed-vol 0.14`
   - Without voiceover (pure synthesized bed + UI SFX):
     `python scripts/audio.py work/timeline.json work/audio.wav`
7. **Render frames in resumable chunks.** About 16 fps on one CPU, so 2,700 frames is about 3 minutes.
   Run in the foreground in chunks of at most about 900-1,200 frames per call, because background
   processes are killed when a tool call returns:
   `python scripts/render.py frames work/ --start 0 --end 1000` then `--start 1000` (it skips frames
   that already exist, so re-running is safe).
8. **Encode**: `python scripts/render.py encode work/ out.mp4 --audio work/audio.wav`
   (Optionally also export a pure voiceover-only copy with `ffmpeg -y -i out.mp4 -i voiceover.mp3 -map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k -shortest out_voice_only.mp4`).
9. **High-CTR Thumbnails**:
   Generate both `16:9` (`1280x720`) and `9:16` (`1080x1920`) High-CTR thumbnails designed to earn clicks from the very first impression:
   `python scripts/thumbnail.py my.config.json --out-dir work/`
   View `work/thumb_16x9.png` and `work/thumb_9x16.png` via `read_file` to verify zero text wrapping/overlap, crisp contrast (`before` strikethrough -> `after`, bold urgency pill, real proof/UI cards, red highlight arrow pointing at the payoff).
10. **Verify**: `ffprobe` the duration/size, contact-sheet the output (`ffmpeg -i out.mp4 -vf
    "fps=1/3,scale=240:-1,tile=6x5" -frames:v 1 sheet.png`) and view it. Deliver the MP4, both thumbnails (`thumb_16x9.png`, `thumb_9x16.png`), and the config.
11. **Post-Render Platform Prompt -> High-CTR / Viral SEO Pack (REQUIRED)**:
    Right after delivering the video and thumbnails, **ask the user which platform they are uploading to** (`YouTube Shorts`, `Instagram Reels`, or `Both`). Once the user replies, generate a tailored **High-CTR / High-Viral Metadata Pack** for that platform:
    - **YouTube Shorts**: 3 High-CTR curiosity/proof Titles, Full SEO Description (or <=100-char version if requested), comma-separated Tags (<500 chars), Target Keywords, Hashtags, and a Pinned Comment driving profile/link clicks.
    - **Instagram Reels**: Scroll-stopping Hook Caption (first 125 chars above "more"), Value Breakdown + Bio/DM CTA, Niche Keywords, targeted Hashtags (mix of high-volume + niche), and a Pinned Comment.

## Theming

`"accent": "#hex"` in the config re-maps every purple in the template (pills, headline italics,
buttons, folders, ticks, bars, glow blobs, dark brand card) to that color's hue, saturation and
lightness. Greys, blacks and the blue Follow button are left alone. Pick a mid-lightness, saturated
accent (L about 0.4-0.6) so white text on pills stays readable (e.g., `#1fcd7b`, `#2563eb`, `#dc2626`). Light accents (yellow, pale pink)
need dark pill text, which the template does not do, so avoid them or warn the user.

## Design rules that keep the look

- 9:16 only. Stack layout: pill label, headline, one window mockup, ghost word, caption pill.
- One idea per beat. A `step` scene holds 2-4 beats (windows) that swap with a small pop and fade.
- Captions are chunks of 1-4 words. Time them at about 2.5 words per second; each chunk lights its
  words one by one (spoken = dark, current = accent, upcoming = grey). Word markup: `*word*` = serif
  italic, `#word` = uppercase heavy. Mark single words only, never `*two words*`.
- **Hinglish Captions**: When the script/audio is Hindi or Hinglish, write captions in **Hinglish** (Hindi words in clean English/Latin letters, e.g., `"₹7,938 ka"`, `"Funded *Account...*"`, `"sirf *₹0* mein!"`, `"*live* *proof* dekho!"`, `"Der mat kijiye —"`, `"abhi *Join* karein!"`) unless the user explicitly asks for Devanagari script. Keep chunks to 1-4 short words so every pill stays crisp and single-line.
- Place a ghost keyword (`"ghost": ["Word", from, to]`, seconds relative to the beat) in the empty
  band between the window and the caption, once every beat or two.
- Use the dark brand card (`ring_brand`, `ribbons_brand`, `comments_brand`) 2-3 times for the
  Follow button, and end with an `end` scene. (If the user asks for a pure white background throughout, avoid dark brand cards and keep all panels white.)
- Keep window rows short (about 22 characters) and prompt text to about 70 characters.

## High-CTR Thumbnail Rules (`thumbnail.py`)

A great thumbnail drives impressions and clicks before a single frame plays:
- **3-Element Rule**: (1) Top urgency pill (`🔥 ...`), (2) Big contrast payoff (`before` strikethrough -> huge `after` value, or 2-3 word bold outcome), (3) 1-2 tilted proof/UI frames with a bright red circle + curved arrow pointing straight to the payoff.
- Always use the same `"accent"` color and light grid background as the video so the click feels seamless.
- Always render both `16:9` (`1280x720`) and `9:16` (`1080x1920`) and inspect them before delivering.

## Copying a reference video

When the user shares a reference and says "copy the style but not the content":
1. `ffprobe` it, then build contact sheets (`ffmpeg -ss S -t 15 -i ref.mp4 -vf
   "fps=8/15,scale=300:-1,tile=4x2"`) per 15 s and view every sheet; also view one full-resolution frame.
2. Write down per scene: layout, elements, animation in/out, caption style, colors (sample pixels),
   fonts, timing. Map each to a scene/beat type here. If a needed UI element does not exist, add a
   renderer to `assets/template.html` (`R.<name>` or `B.<beat>`; copy a nearby one).
3. Never reuse the reference's wording, brand, handle or logos. Invent new content.

## Known limits (tell the user)

- No TTS voice-over generation inside the skill: if no voiceover file is provided, `audio.py` generates an original synthesized bed + UI SFX. When the user provides their own voiceover (`.mp3`/`.wav`), use `--detect-pauses` to sync captions and `--voiceover` to mix it cleanly over the subtle 14% bed + UI SFX.
- Fonts: Crimson Text, Archivo Black, Inter, DejaVu Sans Mono (with Windows local fallbacks `Arial Black`, `Georgia`, `Segoe UI`, `Nirmala UI`).
- Visuals are code-drawn (shapes, gradients, text icons). User images/screenshots can be inlined via data URIs when needed (and are directly supported in `thumbnail.py` via `thumbnail.shots`).

## Troubleshooting

- `playwright` error about the browser: `render.py` and `thumbnail.py` automatically fall back to local Chrome if Playwright's bundled Chromium is absent; otherwise run `python -m playwright install chromium`.
- Text clipped or overlapping in a still or thumbnail: shorten it; headlines are single-line (47 px) and wrap-free.
- A beat looks empty at the end: lengthen its `dur` or shorten the caption chunks.
- Page errors printed by `render.py`: a config field is missing; compare with the example config.
- Frames render but video has no audio: run `audio.py` first and pass `--audio` to `encode`.
