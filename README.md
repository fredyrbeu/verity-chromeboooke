# Verity Chromebook Companion

A fan-made, installable-style Progressive Web App starter for ChromeOS.

## What's included
- Floating/bouncing yellow smiley orb inspired by Verity's helper form
- Friendly mode and optional horror mode
- Offline scripted chat and browser/device text-to-speech
- Optional browser speech recognition (availability varies)
- Touch/mouse/stylus doodle pad with PNG export
- Local chat/preferences storage
- PWA manifest and offline service worker

## Run it
1. Extract this ZIP.
2. Put the folder on a static HTTPS host (GitHub Pages is one option), or run it from a local development server.
3. Open `index.html` through that host in Chrome.
4. Use Chrome's install icon in the address bar, or menu → **Install Verity** / **Create shortcut** if offered.

A service worker and PWA installation require a secure context (HTTPS, or localhost for local testing). Opening the HTML file directly may work for a quick preview, but offline caching and installation will not work correctly.

## ChromeOS limitation
A regular PWA opens in its own app window and cannot hover over all other apps like a native always-on-top desktop pet. Verity wanders around inside his app window.

## AI and voice
This first build is free and does not require API keys. Its chat is scripted and works offline. Speech uses voices available from ChromeOS/browser. Mic recognition may require internet and browser permission. A real generative AI brain or Fish Audio voice can be added later with a secure backend; do not paste secret API keys into public client-side code.

Not affiliated with ThatMob. Character inspiration and fan project only.
