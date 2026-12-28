# Calisthenics

A personal calisthenics trainer — a small, installable web app (PWA) that helps a beginner learn bodyweight skills and advance safely over time. No account, no login, works offline, and your data stays on your device.

<img src="icon-512.png" alt="App icon: a bold white C on a coral circle" width="96">

## What it does

- **A full training week.** Full-body A/B sessions (push · pull · legs · core / L-sit) laid out across the days you choose. Each day shows its own ~20–30 min estimate.
- **Skill progressions.** Every movement is a ladder toward a milestone skill:
  - Push → Handstand Push-Up
  - Pull → First Pull-Up → Muscle-Up
  - Legs → Pistol Squat
  - Core → Dragon Flag
  - Compression → Full L-Sit
- **Safe advancement.** A movement only offers to level up after it has felt *easy* three sessions in a row at full reps — not just because it was completed once. You can also set any skill's level by hand.
- **Logging.** Tap whole moves or individual sets; rate how each felt (required before saving). Edit and back-fill previous days.
- **Progress view.** Distance to your goal, a per-skill journey, a consistency heatmap, an "is it getting easier?" effort trend, and a milestone log.
- **Editable plan.** Change your training days (the week rebuilds to keep coverage), set your goal, and flag injuries to get safe move substitutions.
- **Coming back after a break.** If you miss 14+ days, it offers to ease you back a rung to prevent soreness and setbacks.
- **Backup & restore.** Export your progress to a file and import it on a new phone (Me → Your data).

## How it works

- A single `index.html` — plain HTML, CSS, and JavaScript. No build step, no frameworks, no dependencies.
- Progress is saved on the device with `localStorage`.
- A service worker (`sw.js`) caches the app so it runs **offline** after the first load.
- A web manifest (`manifest.webmanifest`) makes it installable with its own icon, including a monochrome icon for Android's themed (minimalist) icons.

## Run it locally

From this folder:

```bash
python3 -m http.server 8765
```

Then open <http://127.0.0.1:8765> in a browser. (The service worker's offline caching only activates over `https` or `localhost`.)

## Put it on your phone

1. Host the folder (any static host works — e.g. Netlify Drop, tiiny.host, or GitHub Pages).
2. Open the live link in Chrome on Android, let it fully load.
3. **⋮ menu → Add to Home screen / Install.**
4. Tap the **C** icon — it opens full-screen and works offline.

For the minimalist monochrome icon: long-press the home screen → **Wallpaper & style → Themed icons**.

## Deploy with GitHub Pages (optional)

If this repo is public, enable **Settings → Pages → Deploy from branch → `main` / root**, and GitHub will host it at a permanent URL for free.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire app |
| `manifest.webmanifest` | Install metadata + icons |
| `sw.js` | Offline service worker |
| `icon-192.png`, `icon-512.png` | App icons (coral circle, white C) |
| `icon-512-maskable.png` | Adaptive icon (full-bleed) |
| `icon-mono-512.png` | Monochrome icon for Android themed icons |

## Notes

- This is a personal training tool. The exercises, progressions, and cues reflect standard beginner calisthenics guidance, not personalized medical or coaching advice — train sensibly and stop anything that causes pain.
- Built with [Claude Code](https://claude.com/claude-code).
