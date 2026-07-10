# Asad Software Master — Sales Dashboard (PWA)

A group-wise sales dashboard: customer, product, area and discount/return analysis — installable as an app on your phone (Progressive Web App).

## Files

```
index.html          the app itself
manifest.json        app name, icons, theme colors (needed for "Install App")
sw.js                 service worker (enables offline use)
icons/icon-192.png    app icon (192x192)
icons/icon-512.png    app icon (512x512)
```

All five are required together — the app will still open with just `index.html`, but the browser won't offer a proper "Install App" option without `manifest.json`, `sw.js`, and `icons/`.

## Deploy (GitHub Pages)

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Source**, select the branch (usually `main`) and root folder `/`.
4. Save. GitHub gives you a URL like `https://<username>.github.io/<repo>/`.
5. Wait 1–2 minutes for the first deploy, then open that URL.

## Deploy (Netlify — alternative)

1. Go to [netlify.com/drop](https://app.netlify.com/drop).
2. Drag the **whole folder** (not individual files one by one) — all 5 items above must go together.
3. Netlify gives you a live URL.

## Verify it worked

Open these two URLs directly in your browser:

- `<your-url>/manifest.json` → should show JSON, not "Page not found"
- `<your-url>/icons/icon-192.png` → should show the app icon

If either 404s, the upload is incomplete — redeploy with all files included.

## Install on phone

1. Open the live URL in Chrome (Android) or Safari (iOS).
2. Tap the menu (⋮ on Chrome, Share on Safari).
3. Tap **"Add to Home Screen"** / **"Install App"**.
4. If Chrome only offers a plain "Create Shortcut" with a generic icon, `manifest.json` isn't loading — recheck the step above.

Once installed, the app opens full-screen like a native app and keeps working offline (data is stored locally in the browser via `localStorage`).

## Data

No backend — you upload your own sales files (INV, CUST, STOK) directly in the app. The product→group mapping is preloaded and stored locally; everything stays on your device.
