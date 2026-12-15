---
name: whisper
description: Speech-to-text transcription, word-level timestamps, and caption generation using Whisper / whisper.cpp (github.com/ggml-org/whisper.cpp). Use for generating accurate SRT/VTT subtitles, burned-in video captions, and audio transcripts.
---

# Whisper AI Captions & Transcription

Whisper converts spoken voice into timestamped transcriptions with high accuracy.

## Capabilities
- High-accuracy speech recognition across multiple languages and accents.
- Generates `.srt`, `.vtt`, `.txt`, and `.json` outputs with millisecond timestamps.
- Runs natively on Apple Silicon (via Metal acceleration) or NVIDIA GPUs via `whisper.cpp`.

## Standard Workflow
1. Extract audio from video via FFmpeg:
   ```bash
   ffmpeg -i video.mp4 -ar 16000 -ac 1 -c:a pcm_s16le audio.wav
   ```
2. Transcribe with Whisper CLI:
   ```bash
   whisper audio.wav --model small --output_format srt
   ```
3. Import the resulting `.srt` into Remotion or burn directly with FFmpeg.
