# Film Lab

Film looks, grain, date stamps and frames for photos. Runs entirely in the browser; photos never leave the device. Works offline after the first visit and can be added to the home screen like an app.

## Files

- `index.html` – the app
- `manifest.webmanifest`, `icon-*.png` – home-screen app name and icon
- `sw.js` – offline cache

## Put it online with GitHub Pages

1. Create a new public repository on GitHub, e.g. `film-lab`.
2. Upload all files in this folder to the repository root (Add file → Upload files, or use git below).
3. Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save.
4. After a minute the app is at `https://<your-username>.github.io/film-lab/`.

```bash
git init
git add .
git commit -m "Film Lab"
git branch -M main
git remote add origin https://github.com/<your-username>/film-lab.git
git push -u origin main
```

## Install on a phone

- iPhone: open the link in Safari → Share → Add to Home Screen.
- Android: open the link in Chrome → ⋮ → Add to Home screen / Install app.

## Updating

Replace `index.html`, then change `VERSION` in `sw.js` (e.g. `filmlab-v2`) so phones pick up the new version, and push again.

Live app: https://mnsmile93.github.io/film-lab/
