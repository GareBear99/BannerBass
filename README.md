# BannerBass — Static .io Music Banner Maker

BannerBass is a no-server static banner maker for music release banners, cover-art promo cards, logo-driven artist posts, SoundCloud-style banners, YouTube thumbnails, square posts, and story/reel layouts.

## What it does

- Upload cover art locally
- Upload logo / artist mark locally
- Type release title, artist, genre, platform, badge, and URL
- Switch banner presets:
  - 3000×1000 wide banner
  - 1920×1080 video thumbnail
  - 1600×900 social landscape
  - 1080×1080 square post
  - 1080×1920 story / reel
- Tune accent color, glow color, blur, radius, and text scale
- Export PNG directly from the browser
- Save / load project JSON

## Static deployment

This folder can be deployed directly to:

- GitHub Pages
- Cloudflare Pages
- Netlify
- Vercel static hosting
- Any `.io` static site host

No backend is required for the MVP.

## Banner Bass Pro — $5 lifetime tier

Banner Bass Pro is a **$5 USD one-time lifetime tier** for BannerBass. Pay once, keep it forever — no subscription. BannerBass itself stays free and no-server.

The Pro scaffolding is live in the app (`index.html`) and on the public page ([pro.html](pro.html)): a purchase flow, a license-key unlock, and Google sign-in. Checkout is disabled until Stripe is connected — no payment is taken yet. The Pro feature set is still being defined; see [docs/BANNER_BASS.md](docs/BANNER_BASS.md) for the open questions and the finish steps.

## Backend expansion path

The static canvas schema is ready to become a platform later:

- Accounts / saved brand kits
- Template marketplace
- Cover/logo asset library
- Stripe free/pro tiers
- Server-side image rendering
- FFmpeg video banner/motion export
- CDN export vault
- Social auto-posting integrations

## Repo positioning

BannerBass should be described as:

> A static-first music banner maker that turns covers, logos, release text, and platform metadata into social-ready promo graphics.

## Suggested tagline

**Drop cover. Add logo. Type release text. Export the banner.**

## More from TizWildin Entertainment

- [Universal Audio Analyzer](https://garebear99.github.io/Universal-Audio-Analyzer/) — free local browser audio analyzer and lightweight stem splitter: BPM, key, Camelot, energy scores, and downloadable WAV stems, no uploads and no account. ([source](https://github.com/GareBear99/Universal-Audio-Analyzer))
