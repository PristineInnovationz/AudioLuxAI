# AUDIOLUX AI — GitHub Pages Edition (PWA)

**Your World. Your Library. Your Voice.**

Built specifically for **GitHub Pages** (`https://<username>.github.io/<repo-name>/`) with 100% relative paths (`./icons/...`, `./manifest.json`, `./sw.js`) so your Apple Home Screen icon loads cleanly with no White "A" fallback.

## Files Included
```text
audiolux-github-pages/
├── index.html               # Complete AUDIOLUX AI v3 PWA (static, zero backend needed)
├── manifest.json            # Relative-path PWA manifest
├── sw.js                    # Relative-path offline shell service worker
├── .nojekyll                # Ensures GitHub Pages serves all assets directly
└── icons/
    ├── apple-touch-icon.png # 180x180 iPhone Home Screen icon
    ├── icon-192.png         # 192x192 PWA icon
    └── icon-512.png         # 512x512 PWA icon
```

## Deploy to GitHub Pages (2 Minutes)
1. Unzip `audiolux-github-pages.zip`.
2. Upload the files **inside** `audiolux-github-pages/` (`index.html`, `manifest.json`, `sw.js`, `.nojekyll`, and the `icons/` folder) directly to the **root** of your GitHub repository.
3. In your GitHub repo, go to **Settings → Pages → Build and deployment**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` · `/ (root)` → click **Save**.
4. Wait ~1 minute and open your live `https://<username>.github.io/<repo-name>/` URL in **Safari**.
5. Tap **Share → Add to Home Screen** (your custom AUDIOLUX icon will appear immediately).
6. Open the **Settings** tab inside AUDIOLUX to enter your **Gemini API Key** (and optionally your **Google Cloud TTS** and **ElevenLabs** keys). Your keys stay strictly on your own device and are never uploaded to GitHub.
