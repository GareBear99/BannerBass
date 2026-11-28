# Banner Bass Pro — $5 Lifetime Tier

**Status: scaffolding staged, NOT applied to the repo yet. Not live for purchase.**

Banner Bass Pro is a **$5 USD one-time lifetime tier** for BannerBass. Pay once, keep it forever — no subscription. BannerBass itself stays free and no-server; Pro is a paid tier on top of it. (This matches the README's backend expansion path, which lists "Stripe free/pro tiers" as the monetization step.)

## What Banner Bass is (resolved)

Banner Bass is **this repo** — the no-server static banner maker for music release banners, cover-art promo cards, logo-driven artist posts, SoundCloud-style banners, YouTube thumbnails, square posts, and story/reel layouts. (See README.md.)

An earlier build put a "Banner Bass" add-on inside Voxel Audio (v1.8.17) on the assumption that Banner Bass was a Voxel Audio feature. That was the wrong repo — Banner Bass is its own product. The Voxel Audio scaffolding is left as-is in that repo; the scaffolding here is the same mechanics, moved and re-framed as a Pro tier of BannerBass itself. Do not present the Voxel Audio copy as the home of Banner Bass Pro.

## ⚠️ Open question — what Pro unlocks is NOT defined

Gary has not defined what the $5 Pro tier actually unlocks. The scaffolding deliberately does **not** gate any existing free feature (no preset, template, or export is locked behind Pro), so the free product does not get worse. What this build ships is the **scaffolding around the Pro tier**: a purchase flow, a license-key unlock, and Google sign-in, plus Pro status recorded in the exported project JSON. Gary still needs to define:

1. What Banner Bass Pro actually unlocks (extra presets/templates? brand kits? asset library? server-side rendering? video export?).
2. The public copy for the Pro page (the page currently says the feature set is still being defined).

## What is staged (in `~/workspace/BannerBass-move/`, to be applied to the repo)

### In-app (`index.html` — see `index-patch.md`)
- **Banner Bass Pro section in the sidebar**, after the Export / Data group: "Get Banner Bass Pro — $5 Lifetime" button, Pro license-key input + "Unlock with License Key" / "Lock Pro" buttons, live locked/unlocked state, Google sign-in / sign-out row.
- **License-key entitlement** (`bannerBassProUnlocked`, localStorage `bannerbass_pro_unlocked_v1`), same pattern as the Voxel Audio admin unlock. Dev key: `BANNERBASS-PRO-LIFETIME`. The key check is a **development scaffold only** — production license verification must happen server-side.
- **Stripe-ready checkout stub** (`openBannerBassProCheckout`, `STRIPE_CHECKOUT_ENABLED=false`, `BANNERBASS_PRO_STRIPE_PRICE_ID=''`). The Buy button is live in the UI but checkout is disabled until Stripe is connected; it shows a "not live yet — no payment is taken" message in the status line.
- **Google Auth scaffold**: Google Identity Services script loaded in `<head>`; "Sign in with Google" / "Sign out" row in the Pro section; `GOOGLE_OAUTH_CLIENT_ID=''` (placeholder — no client ID yet). Sign-in decodes the ID token payload client-side for display only; production must verify the ID token server-side.
- **Entitlement flows into exports**: `bannerBassPro` is recorded in `getState()` and therefore in the saved project JSON (`bannerbass_project.json`), next to the canvas fields. Loading a JSON does **not** restore the entitlement — Pro lives in localStorage only, so a project file cannot forge Pro.
- **CSS**: `input[type=password]` added to the form-control selector so the license-key input is styled like the other inputs.

### Public GitHub.io page (`pro.html`)
- Standalone static landing page for the Pro tier: $5 one-time lifetime price, Google sign-in, Buy button (Stripe stub), license-key unlock. Served at `https://garebear99.github.io/BannerBass/pro.html` once GitHub Pages is enabled.
- The page shares the app's localStorage keys (`bannerbass_pro_unlocked_v1`, `bannerbass_google_user_v1`), so unlocking on the page also unlocks the app on the same site/origin.
- `.nojekyll` at repo root so GitHub Pages serves the site as-is.

### Schema (`bannerbass.schema.json` — see `schema-patch.md`)
- New field `"bannerBassPro": "boolean"` — whether Pro was active when the project was saved.

### README (`README.md` — see `README-patch.md`)
- New "Banner Bass Pro" section: $5 one-time lifetime tier, scaffolding status, link to `pro.html`.

## What is NOT done (needs Gary)

1. **Define Pro** — what the $5 buyer actually gets (see open question above).
2. **Execution-risk go for this clone** — the BannerBass clone was flagged by an execution-risk check. The staged files above were prepared without editing, running, or testing inside the repo. Applying them (copying `pro.html`, `docs/BANNER_BASS.md`, `.nojekyll` into the repo and applying the `index.html` / schema / README patches) needs Gary's plain-words go for this clone.
3. **Stripe** — create the Stripe product + Price for the $5 one-time Pro tier, then set `STRIPE_CHECKOUT_ENABLED=true` and `BANNERBASS_PRO_STRIPE_PRICE_ID` in `index.html` and `pro.html`. No live charges were made; nothing here takes a payment.
4. **Google OAuth client ID** — create a Google Cloud OAuth 2.0 client ID (authorized origin `https://garebear99.github.io`) and paste it into `GOOGLE_OAUTH_CLIENT_ID` in `index.html` and `pro.html`. Until then sign-in shows "not configured yet".
5. **Server-side license verification** — the local key check is a dev scaffold. Production needs a server endpoint that verifies the Stripe purchase and issues/validates license keys.
6. **Push + deploy** — nothing was pushed to GitHub and nothing deployed. To go live: apply the staged files, commit, push to `main`, enable GitHub Pages (Settings → Pages → Deploy from branch `main`, root `/`), then open `https://garebear99.github.io/BannerBass/` and `https://garebear99.github.io/BannerBass/pro.html`.

## Verification (staged files only — the repo itself was NOT run)

- `node --check` on the staged `pro.html` inline script — parses clean.
- Node unit test (`/tmp` — not shipped) runs the staged Pro + Google Auth logic against DOM/localStorage stubs: valid dev key unlocks and persists, wrong key rejects, lock clears storage, state restore on load works, checkout stub refuses with Stripe disabled, Google credential JWT decodes to name/email, sign-out clears. All cases pass.
- The integrated app (BannerBass `index.html` with the patch applied) was **not** served or run — the clone is flagged, so that verification happens after Gary gives the go and the patch is applied.
