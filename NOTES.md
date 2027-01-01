# Hulma 3D – project notes

Source of truth for decisions. Update on every change.

## Basics
- App name: **Hulma 3D**. Current version: **1.1.0** (`const VERSION` in `web/index.html`; also printed on `web/qr-card.html`).
- Package name: `com.markdave.hulma3d`. Don't change it (changing it means everyone uninstalls once).
- Repo: `gnotesamsung7-hue/hulma-3d` (public). Web app: https://gnotesamsung7-hue.github.io/hulma-3d/
- Latest APK (used by every QR code): https://github.com/gnotesamsung7-hue/hulma-3d/releases/latest/download/hulma-3d.apk

## How it's built
- The APK is a **Trusted Web Activity** (Google's androidbrowserhelper): it opens the web app inside Chrome. Chosen because a plain WebView can't run web AR or the depth scanner. Side effect: app data lives in Chrome's storage for the site, and the app needs Chrome.
- App code lives in `web/` (not `www/` like other projects). The workflow deploys `web/` to GitHub Pages and builds the APK on every push to `main`.
- `index.html` and `sw.js` in the repo's top folder are old copies from an upload. They aren't used by anything. Safe to delete when convenient.

## Signing key (GitHub Secrets)
The old key `app/hulma-signing.keystore` and its password were in this public repo until v1.1.0, so they count as exposed. v1.1.0 switches to a new key kept only in GitHub Secrets. The old key may still be visible in the git history. That's fine once nothing uses it.

One-time setup (do this before uploading v1.1.0 files, or the build stops):
1. Save the two files Claude sent, `hulma-3d.jks` and `secrets.txt`, in `Documents/Secrets/hulma-3d/` on your personal laptop.
2. Add a line to `Documents/Secrets/README.txt`: `hulma-3d – signing key v2 – 2027-01-01`. Copy the Secrets folder to the USB backup.
3. On GitHub open the repo, then **Settings → Secrets and variables → Actions → New repository secret**.
4. Make four secrets. Name each exactly as in `secrets.txt` and paste the value after the `=` sign:
   `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
5. Because the key changed, **uninstall Hulma 3D once** on any phone that has it, then install the new APK. Scans aren't lost: they aren't kept in the app.

Lose the key = everyone must uninstall to update. Keep the USB backup.

## Full-screen mode (optional, not set up yet)
Without it the app shows a slim Chrome address bar. To turn it on, create repo `gnotesamsung7-hue.github.io` with the two files in `github-io-site/` (`.nojekyll` and `.well-known/assetlinks.json`). The JSON already holds the **new** key's fingerprint. Steps are in README step 6.

## Features and what's verified
| Feature | Status |
|---|---|
| Object scan from photos (silhouette carving, auto camera height and turn direction) | Tested in headless browser with synthetic photos |
| Object scan from video / Continuous shoot (finds one full turn, sharpest of 5 frames per spot) | Tested with synthetic MP4 and Chrome's test camera |
| Photo checks: blur, too bright/dark, repeats, lens mismatch; skips keep their angle; never skips more than 20% | Tested (v1.1.0) |
| QA sheet PNG, mesh checks (sealed, loose pieces, pinched edges), size from any known side, qa-report.json in zips | Tested (v1.1.0) |
| Picture mode: Puff up | Tested |
| Picture mode: AI depth (transformers.js 3.8.1, depth-anything-v2-small) | **Not tested**: sandbox can't download the model |
| AR view, Place scan (WebXR hit-test, depth-sensing, camera-access) | **Not tested**: needs a real ARCore phone |
| APK build | Builds via GitHub Actions only |

## Decisions
- Photo checks skip bad photos automatically only while they're 20% of the set or less; above that nothing is skipped and the user is told to retake. Based on the photogrammetry pipeline prompt's "never silently drop >20%" rule.
- Skipped photos keep their slot in the turn (angles stay right). Tested better than renumbering: fit 0.995 vs 0.986.
- Units: OBJ/PLY/STL in centimetres, GLB in metres, place scans in metres.
- Not added from the pipeline prompt: COLMAP/Meshroom/RealityCapture, texture atlases, SolidWorks handoff. Those need a desktop engine.
