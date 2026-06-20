# Beeper ⏰

A tiny alarm web app that **beeps every 5 minutes for a total of 30 minutes**
(6 beeps: at 5, 10, 15, 20, 25, and 30 minutes), then stops.

No build step, no dependencies, no app store — it's a single self-contained
web page that runs on any phone or computer.

## Run it on your phone

You need to open `index.html` over a web address. Two easy options:

### Option A — GitHub Pages (recommended, gives you a permanent link)
1. In this repo on GitHub: **Settings → Pages**.
2. Under "Build and deployment", set **Source: Deploy from a branch**,
   pick the branch (`main` after merging) and `/ (root)`, then **Save**.
3. Wait ~1 minute. GitHub gives you a URL like
   `https://<your-username>.github.io/sandbox/`.
4. Open that URL on your phone's browser.
5. Tap **Share → Add to Home Screen** so it gets its own app icon.

### Option B — Just try it now on a computer
Open the folder and run a quick local server:
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000` in your browser.

## How to use
1. Tap **Start**. You'll hear a short confirmation beep so you know audio works.
2. The timer counts down and beeps at each 5-minute mark.
3. After 30 minutes (6 beeps) it stops automatically. **Stop** ends it early.

## Notes
- Keep the screen on and the tab in the foreground — phones throttle or
  silence background tabs, so a backgrounded browser may delay beeps.
- Make sure your ringer/volume is up and the phone isn't on silent.
- The beep is generated in-browser (Web Audio API) — there are no sound files.

## Files
| File | Purpose |
|------|---------|
| `index.html` | The whole app (UI + timer + beep logic) |
| `manifest.webmanifest` | Lets it install as a home-screen app |
| `sw.js` | Service worker for offline launch |
| `icon.svg` | App icon |
