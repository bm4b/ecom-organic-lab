# E-Com Organic Lab (`~/Projects/ecom-organic-lab`)

Zero-ad-spend product launch workspace: find winning products, build conversion-focused product websites on Cloudflare, and produce high-retention organic videos & copy for Instagram, TikTok, and Facebook.

## 3-Stage Product Launch Loop
Store every product test inside `products/<product-slug>/` (`brief.md`, `site/`, `videos/`, `copy.md`).

### Stage 1: Winning Product & Hook Discovery
1. Use `search_web`, `agent-reach`, `yt-dlp`, `customer-research`, and `competitor-profiling` to find products currently getting strong organic engagement or proven offer traction.
2. Document pain points, exact buyer language (VoC), winning competitor video hooks, price/margin viability, and target offer angle in `products/<slug>/brief.md`.

### Stage 2: Product Website & Offer Build (Cloudflare)
1. Define positioning, value stack, and guarantee with `product-marketing`, `offers`, `pricing`, and `marketing-psychology`.
2. Write landing page & checkout copy using `copywrite`, `copywriting`, and `cro` (mobile-first, 390px baseline).
3. Design & build the site inside `products/<slug>/site/` using `brand`, `design`, `ui-ux-pro-max`, `ui-styling`, `mobile-native`, `better-ui`, and `mobile-from-desktop`; deploy on Cloudflare (`frameworks-on-cloudflare`, `nextjs-on-cloudflare`, `wrangler`, `turnstile-spin`, `web-perf`).

### Stage 3: Organic IG / TikTok / FB Video & Copy Production
1. **Mandatory Script Framework (`story-loop-narrative`):** Every organic short-form video script MUST follow **Stakes → The Big Question → The Head Fake → The Re-Hook** with causal **"But..." / "Therefore..."** beats and a clean CTA driving traffic to the site.
2. **Platform Packaging (`social`, `content-strategy`):** Generate platform-tuned captions, hooks, and posting variants for Instagram Reels, TikTok, and Facebook Reels in `products/<slug>/copy.md`.
3. **Render & Export (`video-design` + `cue-to-animation`):** Produce 9:16 videos (`1080x1920`, 3-second visual hook, captions in safe zone, `-14 LUFS` speech) via `edit-timeline-studio`, `remotion-video`, `hyperframes`, `voice-studio`, `whisper`, and `ffmpeg` into `products/<slug>/videos/`.
