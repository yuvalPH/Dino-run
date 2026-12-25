# Dino Run

An offline-ready, mobile-friendly pixel-art dinosaur runner game inspired by the classic no-internet game.

## Features
- **Continuous Day/Night Cycle**: Smooth multi-stop sky gradient from sunrise through noon, golden hour, sunset, blue hour, and starry midnight, with the sun and moon arcing edge-to-edge across the sky.
- **Hard Mode**: Faster acceleration with no top speed cap and a separate saved high score.
- **Achievements**: 5 unlockable milestones across Normal and Hard modes with live dropdown tracking, pause-on-open, and in-game toast alerts.
- **Responsive Controls**: Variable-height jump (`Space` / `↑` / `W` / tap), duck & fast-fall (`↓` / `S`), mute (`M`), restart (`R`), and spacious vertically stacked thumb controls for phones.
- **Installable Offline PWA**: Includes `manifest.json`, custom pixel-art icons, and a service worker (`sw.js`) so you can add it to your phone's home screen and play completely offline.

## Deploy & Install on Your Phone
- **GitHub Pages**: Go to **Settings → Pages → Build and deployment → Deploy from a branch**, select `main` and `/ (root)`, then open the published HTTPS URL on your phone.
- **Netlify**: Connect this repository in Netlify (no build command required; publish directory is `/`).
- **Add to Home Screen**:
  - **iPhone (Safari):** Share → **Add to Home Screen**
  - **Android (Chrome):** Menu (`⋮`) → **Install app**
