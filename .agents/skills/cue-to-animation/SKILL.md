---
name: cue-to-animation
description: Pre-production script-to-visual router for explainer and whiteboard videos. Use BEFORE writing animation code whenever translating spoken narration into visuals alongside explainer-video, whiteboard-animation, diagram-animation, isometric-animation, or motion-art-direction. Maps spoken script cues to the exact visual archetype and blocks incongruent style mixing (such as 3D isometric blocks inside 2D marker scenes).
---

# Skill: Cue-to-Animation Router

## 1. Role & Non-Conflict Boundaries
This skill runs **before** scene code generation and **adds cleanly on top of** installed motion and explainer skills without overriding them:
- **Defer timing, easing, and motion feel** to `animation-principles`.
- **Defer layout grids, safe areas, and camera framing** to `shot-composition`.
- **Defer palette harmony and color math** to `color-motion`.
- **Defer overall pacing, focal hierarchy, and subtraction** to `motion-art-direction`.
- **Defer stroke/draw-on mechanics and rendering** to `whiteboard-animation`, `diagram-animation`, or `isometric-animation`.

Your job under this skill is strictly **semantic congruence**: ensuring the visual medium chosen for every spoken beat matches the *meaning* of the words—and preventing the agent from forcing every installed skill into one frame.

---

## 2. Core Congruence Laws (Hard Rules)

1. **One Visual World Per Scene (Never Mix 2D + 2.5D):**
   - Never drop shaded 2.5D/3D isometric polygons onto a flat 2D dry-erase whiteboard alongside stick figures or hand-drawn line art.
   - A scene is either **2D Whiteboard World** or **2.5D Isometric Cutaway**—never both in the same composition.

2. **Isometric Quarantine (Default: OFF):**
   - Installing `isometric-animation` does **not** mean it must be used.
   - `isometric-animation` is **blocked by default** on narrative, emotional, comparison, and checklist beats.
   - Only unlock `isometric-animation` when the script explicitly describes **physical layer stacking, exploded architecture, or a 3D spatial/territory map**—and render it as an isolated, intentional cutaway scene, never glued onto a 2D sketch.

3. **Diagram Style Inheritance:**
   - When `diagram-animation` is paired with `whiteboard-animation`, every diagram element (nodes, arrows, split dividers, count-up numbers, bar growths, loop dots) **must inherit the 2D dry-erase marker aesthetic**: clean uniform ink strokes, handwritten typography, and flat unshaded geometry. No glossy UI cards, drop-shadowed SaaS boxes, or 3D fills.

4. **Grounded Camera Discipline:**
   - On a flat 2D whiteboard, disable continuous ambient floating/bobbing camera drift (`sin`/`cos` idle sway). Move the camera **only** for deliberate beat-to-beat pans, zooms, or final mural zoom-outs.

5. **Label Compression & Font-Safe Rendering:**
   - Translate spoken sentences into **2–5 word visual anchors** on the board; never transcribe full sentences onto the canvas.
   - Always await `document.fonts.ready` before measuring SVG text lengths or building clip-path reveal timelines.

---

## 3. Script Cue → Visual Archetype Routing Table

Before coding any beat, classify each spoken phrase using this table:

| Spoken Script Cue / Intent | Cognitive Job | Visual Archetype | Allowed Skills | Explicitly Blocked |
| :--- | :--- | :--- | :--- | :--- |
| **Emotion, Stress, Pain, Identity, People** *(e.g., "60-hour weeks", "stress on your chest", "burnt out", "order-taker")* | Empathy & recognition | Iconic 2D hand-drawn metaphor, character pose, or simple object (house, clock, empty calendar, weight) | `whiteboard-animation` + `motion-art-direction` | `isometric-animation`, complex charts, 3D fills |
| **Parity, Contrast, Myth-Busting** *(e.g., "90% vs. Top 10%", "same trade/zip/quality", "not harder work")* | Side-by-side clarity | Flat 2D split layout, divider line, checkmark list, or bold red X / strikethrough | `whiteboard-animation` + `diagram-animation` (2D marker style) | `isometric-animation` (do NOT turn flat bullet points into 3D stacked slabs) |
| **Numbers, Ranges, Ratios, Time Pressure** *(e.g., "60 hrs/wk", "90% vs 10%", "$15–$100+", "1–5 min race")* | Instant magnitude | Handwritten count-up ticker, simple 2D meter/gauge, or clean 2D bar comparison | `diagram-animation` (rendered in whiteboard ink/font) | 3D extruded bars, isometric cubes |
| **Processes, Funnels, Cycles, Cause → Effect** *(e.g., "roller coaster cycle", "4-gate filter", "click → response → call", "flywheel")* | Mechanics & sequence | Progressive 2D node-and-arrow flow, dashed loop path with a single traveling dot, or 2D step progression | `whiteboard-animation` + `diagram-animation` (2D marker style) | 3D floating cubes/blocks for abstract steps |
| **Metaphors & Mental Models** *(e.g., "The Garden vs. The Faucet", "chasm/bridge", "digital showroom")* | Conceptual anchor | Clean 2D illustrative analogy split into two halves; bridge/path drawn as flat 2D strokes matching the cliffs | `whiteboard-animation` | Mixing 2D cliffs with 3D CAD bridge planks |
| **Physical Stacking, System Layers, or Spatial Territory** *(e.g., "stacking 4 broken channels on top of each other", "global feed vs. isolated local zip codes")* | Spatial/structural depth | Exploded 2.5D layer stack or isometric map grid | `isometric-animation` **(full-frame cutaway ONLY)** + `shot-composition` | Mixing 2D stick figures or hand-drawn whiteboard marker hand on the same frame |

---

## 4. Mandatory Pre-Code Workflow (Two-Step Gate)

Never jump straight into HTML, SVG, or Remotion code. Follow these two steps in order:

### Step 1: Output the Beat Routing Sheet
Break the script into beats and write a compact table first:
- **Beat # & Spoken Cue** (exact trigger phrase)
- **Category** (from Section 3)
- **Visual Metaphor / On-Board Anchor** (2–5 words max)
- **Active Skills** (pick ONLY what the cue requires)
- **Blocked Skills / Elements** (explicitly name what stays OFF)

### Step 2: Build & Run the Congruence Audit
Generate the scene following `motion-art-direction`, `animation-principles`, and `shot-composition`. Before finalizing, verify all five checks:
1. **World Check:** Are all elements on the canvas in the exact same dimensional world (pure 2D ink OR pure 2.5D isometric)?
2. **Subtraction Check:** Was any skill forced in just because it is installed? If yes, remove it.
3. **Clarity Check:** Would a muted viewer understand each beat from the board alone within 2 seconds?
4. **Motion Check:** Does only one focal element animate at a time, with a brief 0.3s–0.5s hold after key concepts land and zero idle board wobble?
5. **Sync & Font Check:** Do text reveal widths wait for `document.fonts.ready`, and do beat wipes/pans align to the spoken transitions?
