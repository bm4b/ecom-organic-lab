---
name: remotion
description: Programmatic video creation and editing using React and Remotion (github.com/remotion-dev/remotion). Use when building video templates, kinetic typography, animated split-screens, dynamic video overlays, automated VSL renders, or motion graphics in code.
---

# Remotion Video Creation

Remotion allows building videos programmatically using React, HTML, CSS, and SVG. Every frame is a React render.

## Core Concepts
- **Composition:** The root component defining dimensions (`width`, `height`), `fps` (typically 30 or 60), and `durationInFrames`.
- **Sequence:** Places elements on the timeline at specific frame offsets (`from`, `durationInFrames`).
- **useCurrentFrame() & useVideoConfig():** React hooks driving frame-by-frame interpolation.
- **interpolate():** Smoothly animates values (e.g. opacity, scale, position) across frame ranges with optional clamping and easing.
- **spring():** Physics-based spring animations for natural bounces, pop-ins, and kinetic text.

## Standard Formats
- **Vertical Short-Form (Reels, TikTok, Shorts):** `1080 × 1920` (9:16), 30 fps.
- **Horizontal Landscape (VSL, YouTube):** `1920 × 1080` (16:9), 30 fps.
- **Square Ad Creative:** `1080 × 1080` (1:1), 30 fps.

## Common CLI Commands
```bash
# Initialize Remotion project
npx create-video@latest

# Start Remotion Studio local preview
npx remotion preview

# Render video composition to MP4
npx remotion render src/index.ts MainVideo output.mp4 --codec=h264
```
