---
name: voice-studio
description: Local voice cloning, text-to-speech (TTS), and audio dubbing using VoiceStudio (github.com/debpalash/VoiceStudio). Free open-source local alternative to ElevenLabs with Model Context Protocol (MCP) server support for AI coding agents.
---

# VoiceStudio Local Voice Generation

VoiceStudio runs locally on your machine with zero cloud dependencies, allowing high-fidelity voice cloning, text-to-speech, and audio design.

## Features
- **Voice Cloning:** Clone voices from 5–15 second clean audio samples (WAV/MP3).
- **Zero Cloud Costs:** Free, unlimited local inference on Apple Silicon (MPS) or NVIDIA GPUs (CUDA).
- **MCP Server Support:** Features a built-in MCP server that allows coding agents (Antigravity, Claude Code, Cursor) to drive voice generation programmatically.

## Hardware & Storage Notes
- **Storage:** Requires 2 GB to 15 GB disk space depending on installed model weights (e.g., F5-TTS, XTTS-v2, ChatterBox).
- **Acceleration:**
  - **macOS:** Native Apple Silicon Metal acceleration.
  - **Windows:** NVIDIA CUDA GPU (6 GB+ VRAM recommended) or CPU fallback.

## MCP Configuration Pattern
```json
{
  "mcpServers": {
    "voicestudio": {
      "command": "voicestudio-mcp",
      "args": ["--port", "3900"]
    }
  }
}
```
