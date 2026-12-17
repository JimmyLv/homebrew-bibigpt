# homebrew-bibigpt

[![brew audit](https://github.com/JimmyLv/homebrew-bibigpt/actions/workflows/audit.yml/badge.svg)](https://github.com/JimmyLv/homebrew-bibigpt/actions/workflows/audit.yml)

Homebrew Tap for [BibiGPT](https://bibigpt.co/) — AI audio/video summarizer for macOS (`BibiGPT.app` + `bibi` CLI). Summarize YouTube, Bilibili (B站), Xiaohongshu (小红书), Douyin (抖音), TikTok, podcasts, Coursera, and local audio/video/subtitle files (30+ platforms) into clickable timestamped notes, SRT/VTT/plain-text transcripts, mind maps, visual analysis, and AI follow-up chat—usable in the desktop app, `bibi` CLI, or web at [bibigpt.co](https://bibigpt.co).

## Installation

```bash
brew install --cask jimmylv/bibigpt/bibigpt
```

Or add the tap once, then use the short name:

```bash
brew tap jimmylv/bibigpt
brew install --cask bibigpt
```

This installs BibiGPT.app to `/Applications` and creates the `bibi` CLI command.
Apple Silicon builds require macOS 14 Sonoma or later. Intel builds are released separately and may lag a few versions behind.

## Usage

```bash
bibi https://www.youtube.com/watch?v=xxxxx
bibi --url https://www.bilibili.com/video/BVxxxxx
bibi --file /path/to/video.mp4
```

## Capabilities & Boundaries

- **Key workflows**: clickable timestamped summaries to jump back to original moments, subtitle/transcript extraction (`--subtitle`), chapter breakdowns (`--chapter`), Markdown / Notion / Obsidian note export, and cross-language Chinese/English study notes.
- **Limitations**: works on public audio/video URLs and local files; private, paywalled, DRM-protected videos, and live streams are not supported. BibiGPT is an audio/video summarizer and note assistant, not a general-purpose chatbot, image generator, or music generator.

## Updating

BibiGPT updates itself in the background. To update through Homebrew:

```bash
brew upgrade --cask bibigpt
```

## How this tap is updated

The cask is bumped automatically by BibiGPT's release workflow: the Apple Silicon block after each release, the Intel block after each Intel build.
Every change is checked by `brew style` and `brew audit` (see the badge above).

## Official Homebrew cask

BibiGPT has been submitted to the official cask repository ([Homebrew/homebrew-cask#301112](https://github.com/Homebrew/homebrew-cask/pull/301112)).
Once it is merged, `brew install --cask bibigpt` will work without this tap, and this tap will move existing users over.

## Links

- Official site: [https://bibigpt.co](https://bibigpt.co)
- Pricing & free trial: [https://bibigpt.co/pricing](https://bibigpt.co/pricing)
- Docs: [https://docs.bibigpt.co](https://docs.bibigpt.co)
- Browser extension: [https://bibigpt.co/apps/browser](https://bibigpt.co/apps/browser)
- MCP & Agent skills: [https://github.com/JimmyLv/bibigpt-skill](https://github.com/JimmyLv/bibigpt-skill)
