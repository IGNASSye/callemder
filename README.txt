Night Routine — Home Screen Setup Package
=========================================

Files included:
- index.html             (Calendar, daily checklist, streak tracker, notes & routine editor)
- manifest.json          (Home screen standalone settings & icon references)
- sw.js                  (Offline cache service worker)
- apple-touch-icon.png   (180x180 icon for iPhone / iPad)
- icon-192.png           (192x192 icon)
- icon-512.png           (512x512 icon)
- icon-512-maskable.png  (512x512 adaptive maskable icon)
- favicon.png            (64x64 browser tab icon)

How to put it on your home screen (takes ~1 minute):
1. Upload this entire folder (or zip) to any free static host:
   - Netlify Drop: app.netlify.com/drop (drag & drop the folder or zip)
   - Cloudflare Pages: Workers & Pages -> Create -> Pages -> Upload assets
   - GitHub Pages: Upload all files to a repo -> Settings -> Pages -> Deploy from main
2. Open the HTTPS link on your phone:
   - iPhone/iPad (Safari): Share -> Add to Home Screen -> Add
   - Android (Chrome): Menu (⋮) -> Add to Home screen / Install

After the first visit, it loads offline directly from your home screen with its own dark moon icon.
All checkmarks, notes, and custom routines stay stored locally on your device.
