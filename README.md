# Tadka

A pantry-first cooking PWA. The interface and recipe suggestion engine are based on the supplied `tadka.html`.

## Deploy to GitHub Pages

1. Upload the **contents** of this folder to the root of your GitHub repository (not the folder itself).
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then Save.
5. Wait for the Pages deployment workflow to finish. Open the published URL over HTTPS.

The app is installable from supported browsers and caches its app shell for offline use. User pantry, recipes, shopping list and cooking history are saved on that device in browser storage. Use **Manage → Export backup** before clearing browser data or moving devices.

## Files
- `index.html`: app UI and logic
- `manifest.webmanifest`: install metadata
- `sw.js`: offline app-shell cache
- `icons/`: launcher icons
