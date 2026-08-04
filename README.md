<div align="center">

# 🕷️ Spidey Tracker

### A pixel-art tribute to the *Spider-Man: Brand New Day* sighting tracker

### Vibe-coded toy app just for fun!

**One HTML file. Zero dependencies. No build step. Just open it.**

![Dependencies](https://img.shields.io/badge/dependencies-0-e03a2f?style=flat-square)
![Build step](https://img.shields.io/badge/build_step-none-2e8a52?style=flat-square)
![Vanilla JS](https://img.shields.io/badge/vanilla-JS-f5c542?style=flat-square)
![Single file](https://img.shields.io/badge/files-1-3b7fc0?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-8fd4ff?style=flat-square)

<img src="docs/screenshot.png" alt="Spidey Tracker main interface" width="100%">

</div>

---

## 🕸️ What is this?

In *Spider-Man: Brand New Day*, Ned Leeds builds an app to track Spider-Man sightings around the city. Sony and Samsung turned that idea into a real promo site — [spideytracker.com](https://spideytracker.com/) — with a pixel-art world map, sighting pins across 35 countries, and a live activity feed.

This is a **toy re-creation of that interface**. It doesn't track anything real. It just looks the part, and it's fun to click.

Everything you see is drawn in code — the map, the sprites, even the chunky pixel logo. **There are no image assets.** Every spider, every mask, every tiny Spider-Man is a handful of strings turned into pixels on a canvas.

---

## ⚡ Run it

```bash
git clone https://github.com/MythflashX/spidey-tracker.git
cd spidey-tracker
xdg-open index.html      # or just double-click the file
```

That's the whole setup. No `npm install`, no dev server, no bundler. It runs straight off `file://`.

---

## ✨ What's in it

| | |
|---|---|
| 🖥️ **Boot sequence** | A fake terminal boots the "system" line by line, with a spinning pixel spider and a loading bar. Click to skip. |
| 🗺️ **Procedural NYC** | Manhattan tapering down to the Battery, Central Park, Roosevelt Island, the Hudson and East Rivers, and gold bridges — all generated from coastline math, not a picture. |
| 📍 **Live sighting pins** | Green = confirmed, red = rumored, gold = event. They pop in over time with pulse rings. Hover one for source and confidence. |
| 🕷️ **Web-swinging** | A chibi Spider-Man swings across the map on a parametric arc, web-line and all. |
| 📡 **The HUD** | Sweeping radar with blips, scrambling GPS readout, scrolling activity log, session counters, and a "Web Watch" threat index cycling through villains. |
| 🎚️ **Buttons that do things** | Swap the map palette, fire a proximity alert, drop your own sighting pin. |
| 🔊 **Chiptune blips** | Every click makes a little square-wave beep, synthesized live with the Web Audio API. |
| 📺 **CRT feel** | Scanlines, vignette, and a subtle flicker over the map. |

---

## 🎮 Controls

| Control | What it does |
|---|---|
| **TERRAIN** | Swaps the map between the night and terrain palettes |
| **CENTER LOC** | Fires a `SIGHTING IN YOUR DIRECT VICINITY` alert and launches a swing |
| **REPORT SIGHTING** | Drops your own pin on the map and logs it |
| **🔊 (bottom right)** | Toggles sound — browsers need a click before audio can start |
| **Spider button** (left rail) | Sends Spidey swinging across |
| Everything else | Decorative toggles, faithful to the in-movie prop |

---

## 📸 More looks

**The boot sequence**

<img src="docs/boot.png" alt="Boot sequence terminal" width="100%">

**Terrain palette + proximity alert**

<img src="docs/terrain.png" alt="Terrain palette with proximity alert" width="100%">

---

## 🔧 How it works

A few things that were fun to build:

**Sprites are just strings.** Every piece of pixel art is an array of strings where each character is a palette key. A tiny renderer walks the grid and paints `fillRect` squares.

```js
const SPR_CHIBI = [
  "....KKKKK....",
  "..KKRRRRRKK..",
  ".KRWWKRKWWRK.",   // K = outline, R = red, W = white, B = blue
  // ...
];
```

Because the palette is passed in at draw time, the *same* sprite renders in different colors — the spider is dark grey in the corner button and red in the boot spinner. One sprite, two looks.

**The map is math, not an image.** Coastlines are control tables of `[row, x]` points, linearly interpolated down the grid. Then each of the 56×38 cells asks "what am I?" — water, city, park, bridge — and gets a color. Shoreline pixels are detected by checking whether any neighbor is water, so the coast outlines itself.

```js
const MAN_L = [[0,19],[8,18],[16,19],[24,21],[31,24],[37,27]];  // west coast
const MAN_R = [[0,31],[8,32],[16,33],[24,33],[31,32],[37,30]];  // east coast
```

Shift those numbers and you get a different city.

**Pins are DOM, the map is canvas.** The map redraws ~11×/sec for animated water, so the pins live in a `<div>` layer on top, positioned in percentages. That way they get CSS hover, transitions, and pulse rings for free instead of being repainted every frame.

**The logo is a real pixel font.** Text renders into a 12px-tall canvas, then upscales 4× with smoothing off — so ordinary monospace comes out as crisp chunky pixels.

---

## 📁 Structure

```
spidey-tracker/
├── index.html          ← the entire app (~850 lines)
├── docs/               ← screenshots for this README
└── README.md
```

Inside `index.html`, the JavaScript is split into numbered sections: sprites, map, FX layer, pins, feed, sound, controls, boot, and the render loop.

---

## 🌐 Browser support

Works in any modern browser — Chrome, Firefox, Edge, Safari. Uses `aspect-ratio`, `conic-gradient`, CSS custom properties, Canvas 2D, and Web Audio. Layout collapses gracefully down to phone width, and honors `prefers-reduced-motion`.

---

## ⚠️ Disclaimer

This is an **unofficial fan project**, built for fun and as a pixel-art exercise. It is **not affiliated with, endorsed by, or connected to** Marvel, Sony Pictures, or Samsung. Spider-Man and all related marks belong to their respective owners.

No real data is tracked, collected, or transmitted. Every "sighting" is randomly generated in your browser.

---

## 📄 License

MIT — take it, remix it, build your own city.

<div align="center">

**Made with 🕸️ and a lot of `fillRect`**

</div>
