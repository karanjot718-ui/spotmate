# SpotMate Modern — phone-first web app

## Features
- Responsive, installable PWA interface.
- Public Spotify oEmbed previews for tracks, albums, playlists, episodes and shows.
- Open in Spotify, copy/paste links, and locally saved recent links.
- Service-worker shell caching (the Spotify preview itself requires internet).

## Publish from your phone with GitHub Pages
1. Download and extract the ZIP.
2. In Chrome, open https://github.com and create/sign in to a GitHub account.
3. Create a **public** repository named `spotmate`.
4. Choose **Add file → Upload files** and upload the contents of this folder (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`) to the repository root. Commit the upload.
5. Open repository **Settings → Pages**.
6. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
7. Wait for GitHub Pages to publish. Your address will look like `https://YOUR-USERNAME.github.io/spotmate/`.
8. Open that address in Chrome on your Android phone. Tap Chrome menu (⋮) → **Add to Home screen** or **Install app**.

## Notes
- The PWA needs HTTPS hosting for installation and service workers. GitHub Pages provides HTTPS.
- Spotify oEmbed availability and metadata are controlled by Spotify; some links/private content may not preview.
- This app does not download Spotify audio. Add downloads only for files you own or are licensed to distribute.
