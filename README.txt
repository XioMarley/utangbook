UTANG — GitHub Pages PWA

Files:
- index.html: app
- manifest.json: install metadata
- sw.js: offline service worker
- icons/: app icons

GitHub deployment:
1. Create a GitHub repository.
2. Upload the CONTENTS of this folder (index.html, manifest.json, sw.js, icons folder) to the repository root.
3. Open Settings > Pages.
4. Set Deploy from a branch, choose main and /(root), then Save.
5. Open the published HTTPS GitHub Pages URL in Chrome on Android.
6. Use browser menu > Install app / Add to Home screen.

Notes:
- App records are stored in this device/browser local storage. They do not automatically sync between devices.
- The service worker caches the app shell for offline opening after the first successful online load.
