# Magicistragic AI Avatar — auto-update website package

This package contains the existing voice-reactive avatar app plus an installable PWA wrapper and update checks. The app works on HTTPS websites (for microphone permission); it is not an Android APK or Windows EXE. Automatic voice reactions estimate states from pitch, tone, rhythm, and volume; they do not reliably read emotions. Recorded video capture and OBS use depend on your browser.

## Publish once (GitHub Pages)

1. On github.com, choose **New repository**. Name it `magicistragic-avatar`, set **Public**, and create it.
2. Upload the **contents of this ZIP** to the repository root (not inside another folder). Commit on the `main` branch.
3. Open **Settings → Pages → Build and deployment**. Select **Deploy from a branch**, `main`, folder `/(root)`, and **Save**.
4. After deployment, the permanent URL is normally `https://YOUR-USERNAME.github.io/magicistragic-avatar/` (replace YOUR-USERNAME with your GitHub username).
5. Open the URL in Chrome or Edge. On mobile use browser **Add to Home Screen / Install app**.

## Future updates without sending links

Change `index.html` when adding features and change `APP_VERSION` in `sw.js` for each release. Commit both changes to `main`. After GitHub Pages deploys, existing visitors are offered an **Update now** prompt when they revisit/focus the page or after a periodic update check. To keep offline data current, update APP_VERSION on every release. Browser caching, platform behaviour and network access can affect delivery timing; the link itself stays the same.

## Notes

- Your existing V2 avatar images are embedded inside `index.html` so you don't need to upload dozens of separate assets.
- Microphone access requires HTTPS and user permission.
- Some mobile browsers restrict background audio capture and video export; mobile streaming integrations remain limited.
