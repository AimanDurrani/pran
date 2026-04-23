# Prāṇāyāma — Progressive Web App

A complete pranayama practice companion based on Richard Rosen's teachings.
Seven techniques from foundational witness breath to advanced retention.

## Files

```
pranayama-pwa/
├── index.html          ← Main app (open this in a browser)
├── manifest.json       ← PWA manifest
├── sw.js               ← Service worker (offline support)
└── icons/
    ├── icon-180.svg    ← Apple touch icon
    ├── icon-192.svg    ← Android home screen icon
    └── icon-512.svg    ← Maskable icon / splash
```

## How to install on your phone

### iPhone / iPad (Safari)
1. Open `index.html` in **Safari** (must be Safari, not Chrome)
2. Tap the **Share** button ⎋ at the bottom of the screen
3. Scroll down and tap **"Add to Home Screen"**
4. Tap **Add** — the flame icon appears on your home screen
5. Launch from there — it opens full-screen with no browser chrome

### Android (Chrome)
1. Open `index.html` in **Chrome**
2. Tap the **⋮ menu** in the top-right
3. Tap **"Add to Home screen"** or **"Install app"**
4. Alternatively, Chrome will show an install banner automatically after ~3 seconds

### Hosting (to share with others)
The app works as a single HTML file, but for full PWA features (service worker, icons):
- Upload the entire `pranayama-pwa/` folder to any web host
- Or use GitHub Pages, Netlify, Vercel — all free options
- The `sw.js` service worker enables complete **offline** use once installed

## PWA Features Added

- ✅ **Installable** — appears on home screen like a native app
- ✅ **Full-screen** — no browser address bar (standalone display mode)
- ✅ **Status bar** integration — black-translucent, extends behind notch
- ✅ **Safe area** insets — content clears Dynamic Island, home indicator
- ✅ **Offline** — service worker caches all assets after first load
- ✅ **Wake lock** — screen stays on during breathing sessions
- ✅ **iOS hint** — guides iPhone users to Add to Home Screen
- ✅ **Android install prompt** — native install banner for Chrome
- ✅ **App shortcuts** — long-press icon for quick access to Witness Breath or Journal
- ✅ **Launch splash** — branded flame animation on startup
- ✅ **Hash routing** — manifest shortcuts deep-link into the app

## Technical Notes

- No dependencies — pure HTML/CSS/JS, no framework
- Data persisted in `localStorage` (sessions, journal entries survive reinstall)
- Breathing engine uses `requestAnimationFrame` for smooth 60fps animation
- Dynamic viewport height (`100dvh`) handles iOS Safari toolbar correctly
- `overscroll-behavior: none` prevents bounce revealing white edges in standalone mode
