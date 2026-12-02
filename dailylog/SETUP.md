# Driver Daily Log — Setup

Five files, no build step: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`.

## Put it online (GitHub Pages)
1. On github.com/timothybrinkman, create a new public repo, e.g. **dailylog**.
2. Upload all five files to the top level of the repo (Add file → Upload files → Commit).
3. Settings → Pages → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save.
4. In a minute or two it's live at **https://timothybrinkman.github.io/Loadsheet/dailylog/index.html** (use the full address ending in index.html — on a phone that already has Load Sheet installed, the short address can open Load Sheet instead)

## Install on a phone or tablet
- **iPhone / iPad (Safari):** open the link → Share → *Add to Home Screen*.
- **Android (Chrome, e.g. S26 Ultra):** open the link → ⋮ menu → *Install app* (or *Add to Home screen*).

Open it once while you have signal. After that it works with no signal at all.

## Good to know
- Everything is saved **on that device only** (logs, inspections, receipt photos). Use **More → Save backup** now and then. The backup includes the photos. Use **Restore backup** to move everything to a new phone.
- **Camera:** "Snap fuel receipt" opens the rear camera. The first time, the phone asks for camera permission. Photos are shrunk to about 300 KB each, so they don't fill up the phone.
- **GPS button:** fills in the nearest town (e.g. "4 mi NW of Columbus, NE") from a built-in town list, so it works offline. To add towns, edit the `TOWNS` list in index.html.
- **Updating:** after changing any file, bump `CACHE` in `sw.js` (e.g. `dailylog-v1.0.1`) and `VERSION` in index.html so installed copies pick up the change.
- This is a paper-log replacement. It is **not a registered ELD**. Hour clocks are planning estimates.
