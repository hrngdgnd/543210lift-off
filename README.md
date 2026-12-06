# 12-Week Gym Tracker (PWA)

Files: index.html, manifest.webmanifest, sw.js, icons/ (192, 512, maskable 512, apple-touch 180).

## Run locally
    python3 -m http.server 8080
Open http://localhost:8080 (service workers work on localhost).

## Deploy (needs HTTPS)
- GitHub Pages: push these files to a repo, Settings > Pages > deploy from branch.
- Netlify / Cloudflare Pages / Vercel: drag the folder in.

## Install
- Android Chrome: menu > Install app.
- iPhone Safari: Share > Add to Home Screen.

## Updating
Edit index.html, then bump VERSION in sw.js (e.g. gym-tracker-v2) so phones fetch the new version.

Notes: data is saved in the browser (localStorage) on each device and does not sync.
