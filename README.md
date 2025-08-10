
# Camera → Dither (Motion / Brightness)

A single-file prototype that turns your camera feed into a live square-dither visualization. Toggle Motion-vs-Brightness, switch 4×4 or 8×8 Bayer matrices, take snapshots, and record WebM clips.

## Run locally
- Double-click `index.html` (works in many browsers)
- If camera is blocked for `file://`, run a quick server:
  - Python: `python -m http.server 8000` → http://localhost:8000/
  - Node: `npx serve`

## Deploy
### GitHub Pages
1. Create a new GitHub repo.
2. Add `index.html` to the root.
3. In repo settings → Pages → set Source to `Deploy from a branch`, branch `main`, folder `/ (root)`.
4. Your site will be at `https://<user>.github.io/<repo>/`

### Glitch
1. Go to https://glitch.com → New Project → Hello-webpage (or Import from GitHub).
2. Replace the default `index.html` with this `index.html`.
3. Click **Share** to copy your live URL.

### Netlify (drag-and-drop)
1. Sign in at https://app.netlify.com/
2. Sites → **Drag & drop** the folder containing `index.html`

## Notes
- On iOS Safari, camera access requires HTTPS or `localhost`.
- Recording uses `canvas.captureStream()` + `MediaRecorder` → WebM (Chrome/Edge/Firefox). Safari may not support recording yet.
