---
name: voice-isolation
description: Isolates human speech and removes background noise, hum, and room reverb from audio or video files using local open-source AI (DeepFilterNet3 and FFmpeg).
---

# Voice Isolation Workflow

When asked to isolate voice, clean audio, or remove background noise from an audio or video file:

1. **Check input type**:
   - If the input is a video file (`.mp4`, `.mov`, `.mkv`), extract a 48 kHz mono WAV track first:
     `ffmpeg -y -i "<input_video>" -vn -acodec pcm_s16le -ar 48000 -ac 1 /tmp/raw_voice.wav`
   - If the input is already audio (`.mp3`, `.m4a`, `.wav`), convert to 48 kHz WAV if needed:
     `ffmpeg -y -i "<input_audio>" -acodec pcm_s16le -ar 48000 -ac 1 /tmp/raw_voice.wav`

2. **Run AI Voice Isolation**:
   - Execute DeepFilterNet3 with delay compensation so audio stays frame-accurate with video:
     `deepFilter /tmp/raw_voice.wav -D --output-dir /tmp/cleaned`
   - *(If the user explicitly asks for studio enhancement or heavy reverb removal and `resemble-enhance` is installed, run `resemble-enhance /tmp/input_dir /tmp/cleaned` instead.)*

3. **Export or Re-mux**:
   - For audio-only requests, convert `/tmp/cleaned/raw_voice.wav` to the requested output format (or save as `<original_name>_isolated.wav`).
   - For video requests, mux the isolated audio back onto the original video stream without re-encoding video:
     `ffmpeg -y -i "<input_video>" -i /tmp/cleaned/raw_voice.wav -c:v copy -c:a aac -b:a 192k -map 0:v:0 -map 1:a:0 "<original_name>_isolated.mp4"`

4. **Clean up** temporary files in `/tmp` and report the output file path.
