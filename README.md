# Antigravity UI Explainer Reel Skill (`ui-explainer-reel`)

A config-driven Antigravity plugin & skill that turns a single JSON config into **9:16 animated UI explainer reels (MP4, 720x1280 @ 30 fps)** — complete with **Hinglish karaoke captions**, **voiceover + subtle UI SFX & soft bed mixing**, **High-CTR thumbnails (16:9 & 9:16)**, and a **platform-tailored Viral SEO pack**.

## Live Preview Demo

- **Watch Preview Reel (MP4):** [preview_reel.mp4](./preview_reel.mp4)
- **9:16 Shorts/Reels Cover:** [thumbnail_9x16.png](./thumbnail_9x16.png)

![High-CTR Thumbnail Preview](./thumbnail_16x9.png)

---

## Key Features

- **Config-Driven Motion Engine (`build.py` + `render.py`):** Renders crisp macOS-style window mockups, animated checklists, progress bars, countdown timers, ghost keywords, and word-by-word karaoke captions using Chromium (with automatic local Chrome fallback on Windows).
- **Hinglish Captions Mode:** Supports clean Hinglish (Hindi language written in English/Latin letters) in 1-4 word single-line pills with italic serif (`*word*`) and heavy uppercase (`#word`) emphasis.
- **Voiceover + Subtle UI SFX & Soft Bed (`audio.py`):**
  - `--detect-pauses <voiceover>` extracts exact duration and spoken pause timestamps to sync scenes and captions.
  - `--voiceover <file> --bed-vol 0.14` mixes 100% voiceover over a subtle 14% lo-fi bed + UI whooshes, clicks, and chimes.
- **High-CTR Thumbnail Generator (`thumbnail.py`):** Outputs both `16:9` (`1280x720`) and `9:16` (`1080x1920`) thumbnails matched to your reel's accent theme.
- **Post-Render Platform SEO Pack (`SKILL.md`):** Prompts for **YouTube Shorts** or **Instagram Reels** right after rendering and generates High-CTR Titles, Descriptions, Tags, Keywords, Hashtags, and Pinned Comments.

## Quick Install

Download [`ui-explainer-reel-updated.zip`](./ui-explainer-reel-updated.zip) or extract it into your Antigravity plugins folder (`~/.gemini/config/plugins/ui-explainer-reel/`).

## Requirements

- Python 3
- `playwright` + Chromium (or Google Chrome installed locally)
- `ffmpeg`
- `numpy`
- `Pillow` (optional, for contact sheets)
