# hook-lab

A Claude Code skill that breaks down why a TikTok / Instagram Reels / YouTube Shorts video works — hook, script structure, style tags, viral factors, and rewrite angles for Chinese platforms (小红书 / 视频号).

## What it does

Run `/analyze <video-url>` in Claude Code and get:

1. **Data panel** — views, likes, comments, shares, engagement rate
2. **Hook breakdown** — hook type (curiosity gap / shocking stat / bold claim / ...), why it works, optimization ideas
3. **Script structure** — segment-by-segment breakdown of the narrative arc
4. **Style tags** — presentation format, content type, emotional tone
5. **Why it went viral** — 2-3 concrete, specific reasons
6. **Rewrite angles** — 3 ways to adapt the idea for 小红书 / 视频号 / TikTok

Each analysis also gets appended as a short record to `results/analyzed-videos.md`, so you can build up a library of analyzed videos and ask Claude to compare patterns across them later.

## How it works

`scripts/analyze-video.py` extracts metadata and (when available) subtitles using [yt-dlp](https://github.com/yt-dlp/yt-dlp), with a fallback chain:

1. `yt-dlp --dump-json` (with `--cookies-from-browser chrome` for Instagram/TikTok if needed)
2. For TikTok, parse the page's embedded JSON (`__UNIVERSAL_DATA_FOR_REHYDRATION__`) directly if yt-dlp fails
3. If both fail, Claude falls back to WebFetch on the URL
4. If that also fails, Claude asks you to paste the transcript/data manually

`SKILL.md` defines the analysis workflow Claude follows on top of the extracted data.

## Installation

Copy this folder into your Claude Code skills directory, keeping the folder name `hook-lab` (the internal script paths assume this):

```bash
cp -r hook-lab ~/.claude/skills/hook-lab
```

Requires `yt-dlp` (`pip3 install yt-dlp`).

## Usage

```
/analyze https://www.tiktok.com/@someone/video/1234567890
/analyze https://www.instagram.com/reel/abcDEF123/
/analyze https://www.youtube.com/shorts/abcdefg
```

## Limitations

- Videos without auto-generated subtitles fall back to analyzing the title/description text — lower confidence, noted explicitly in the output
- Instagram/TikTok extraction may need a logged-in Chrome session (`--cookies-from-browser chrome`) for some private/region-locked content
- The TikTok HTML-parsing fallback depends on TikTok's current page structure and may break if they change it

## License

MIT
