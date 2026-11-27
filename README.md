# Seven Minutes

An installable, offline practice app for NSDA Impromptu (IMP) speaking.

- About 3,000 prompts in 23 themes (proverbs, quotations, abstract words, famous people, events, objects, myths, movie quotes, questions and more), searchable in the Prompts tab
- One 7:00 (or 6:00) clock for prep and speech, with judge-style time-card signals, sound and vibration cues, and a grace-period warning
- Prep scratchpad with the eight standard structures, and a "walk the structure" map while you speak
- Self-scored ballot after each round (organization, analysis, delivery)
- Practice tracker: daily goal, streak, 18-week calendar, prep-time chart, four-week ramp
- Example bank with category coverage, plus a backup export and import

Everything is saved on the device (browser storage). Use **Progress → Backup** to move data between devices.

## Install on a phone

1. Open the site in Safari (iPhone) or Chrome (Android).
2. iPhone: Share → **Add to Home Screen**. Android: ⋮ → **Install app**.
3. Open it once while online; after that it works offline.

## Host it on GitHub Pages

1. Push this folder to a GitHub repository (public, or private on a plan that allows Pages).
2. In the repository: **Settings → Pages → Build and deployment → Deploy from a branch**, branch `main`, folder `/ (root)`.
3. The site appears at `https://<your-username>.github.io/<repo-name>/`.

## Updating

Edit the files, then bump `VERSION` in `sw.js` (for example `v1` → `v2`) so installed copies fetch the new version. Phones pick it up the next time the app is opened online, and show it on the launch after that.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app (HTML, CSS, JavaScript) |
| `prompts.json` | The prompt library, one record per line: `th` theme, `ty` type, `t` text, `by` author or source |
| `sw.js` | Service worker for offline use |
| `manifest.webmanifest` | App name, icons and colors for installing |
| `icons/` | App icons |

---

© 2026 Ishan Bhimani. All rights reserved.
