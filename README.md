# Happy Pages — a diary for the good moments

A little installable diary for screenshots of wins: tape them onto paper pages, give each one its day, pick cute stickers, and flip through them like a real book.

**Live app:** https://mohamed-rashwan-bonus.github.io/happy-pages/

## What's inside

- `index.html` — the whole app in one self-contained file (UI, logic and the 7 built-in fonts are embedded, so it works fully offline).
- `manifest.webmanifest` — PWA metadata (name, icons, standalone display, screenshots).
- `sw.js` — service worker that precaches the app shell and serves it instantly, online or offline.
- `icons/` — app icons (192, 512, maskable 512, Apple touch icon) + `icon.svg`.
- `screenshots/` — screenshots used by the install dialog.

## Install it as an app

- **iPhone / iPad (Safari):** open the live link → Share → **Add to Home Screen**.
- **Android (Chrome / Edge):** open the live link → menu ⋮ → **Install app** / **Add to Home screen**.
- **Desktop (Chrome / Edge):** open the live link → install icon in the address bar (or menu ⋮ → Install Happy Pages). It opens in its own fullscreen window.
- The single `index.html` file still works on its own on a computer (double-click) with the same features.

## Your data

Everything you tape in (photos, dates, captions, stickers, settings) is stored **only on your device** in IndexedDB / localStorage. Nothing is uploaded to this repository or any server. Use **back up** inside the app to save a file and **restore** it on another device or browser.

## Hosting it yourself

This repo is published with GitHub Pages from the `main` branch root. To host it elsewhere (Netlify, Cloudflare Pages, any static server), serve this folder over **HTTPS** — that's all a PWA needs.
