---
name: ffmpeg
description: Comprehensive audio and video processing using FFmpeg (github.com/FFmpeg/FFmpeg). Use for cutting clips, concatenating scenes, extracting audio, compressing for web, generating thumbnails, burning subtitles, and normalizing loudness.
---

# FFmpeg Video & Audio Processing

FFmpeg is the universal industry standard CLI utility for video manipulation.

## Essential Video Recipes

### 1. Web Optimization (H.264 Faststart)
Compresses video for instant web playback without buffering:
```bash
ffmpeg -i input.mov -c:v libx264 -crf 23 -preset slow -c:a aac -b:a 160k -movflags +faststart output.mp4
```

### 2. Trim / Cut Clip without Re-encoding
Instantly cuts a snippet from `START_TIME` to `DURATION`:
```bash
ffmpeg -ss 00:00:05 -to 00:00:20 -i input.mp4 -c copy trimmed.mp4
```

### 3. Extract Audio Track (for Whisper / VoiceStudio)
Extracts 16kHz mono WAV (ideal for speech AI engines):
```bash
ffmpeg -i input.mp4 -vn -acodec pcm_s16le -ar 16000 -ac 1 audio.wav
```

### 4. Burn Subtitles (.srt) into Video
Permanently burns styled captions into the video:
```bash
ffmpeg -i input.mp4 -vf "subtitles=captions.srt:force_style='Fontname=Plus Jakarta Sans,Fontsize=18,PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,BorderStyle=3,MarginV=35'" -c:a copy output_captioned.mp4
```

### 5. Crop / Convert to 9:16 Vertical
Crops a 16:9 widescreen video to center 9:16 vertical:
```bash
ffmpeg -i input_16x9.mp4 -vf "crop=ih*(9/16):ih" -c:a copy vertical_9x16.mp4
```
