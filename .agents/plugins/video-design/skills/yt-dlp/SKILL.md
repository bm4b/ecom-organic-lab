---
name: yt-dlp
description: Media extraction and video downloading CLI tool using yt-dlp (github.com/yt-dlp/yt-dlp). Use for downloading reference ads, competitor video benchmarks, extracting audio tracks, and analyzing visual hook timings.
---

# yt-dlp Reference Video Downloader

yt-dlp extracts videos, audio, and metadata from video platforms for creative analysis and reference studying.

## Common Operations

### 1. Download Video in Best MP4 Format
```bash
yt-dlp -f "bv*[ext=mp4]+ba[ext=m4a]/b[ext=mp4]" "<URL>" -o "reference_video.%(ext)s"
```

### 2. Extract Audio Directly to MP3 / WAV
```bash
yt-dlp -x --audio-format mp3 "<URL>" -o "reference_audio.%(ext)s"
```

### 3. Download Subtitles / Closed Captions Only
```bash
yt-dlp --write-auto-sub --sub-lang en --skip-download "<URL>"
```
