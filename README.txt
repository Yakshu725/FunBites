FUN BITES — PUBLISHING PACKAGE

Contents:
- index.html: your original game, with PWA metadata and service-worker registration added
- manifest.webmanifest: app name, display settings and icon references
- service-worker.js: basic app-shell caching for repeat/offline loading
- icons/: Android app icons

PUBLISH ON NETLIFY:
1. Sign in at https://app.netlify.com/
2. Create a new site using manual deploy / Netlify Drop.
3. Upload the contents of this folder (or deploy this ZIP if the dashboard offers ZIP upload).
4. Wait for the deploy to finish and open the generated HTTPS website URL.
5. On Android, open that URL in Chrome, open the three-dot menu, and choose Install app or Add to Home screen if offered.

NOTES:
- Keep the folder structure intact, especially the icons folder.
- The game stores some progress in browser local storage; it is stored per browser/device.
- Mix Lab calls window.claude.use(), a Claude-hosted capability. That part will not have the same AI-powered behavior on a regular website unless it is connected to a separate backend/API. Some built-in combinations may still work.
- This package does not publish to Google Play. It creates an installable web app (PWA).
