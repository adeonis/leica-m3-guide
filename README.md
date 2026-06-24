# Reading Light — a Leica M3 field guide

A single-page, interactive guide to mastering the exposure triangle (aperture, shutter speed, film/ISO),
tuned to a double-stroke Leica M3 with a Voigtländer Nokton 50mm f/1.2 and a KEKS meter.

Everything lives in one file: `index.html`. No build step, no dependencies (fonts load from Google Fonts).

## See it locally

Just double-click `index.html` — it opens in any browser.

## Host it free on GitHub Pages

1. Create a new repository on GitHub, e.g. `leica-m3-guide`.
2. Upload `index.html` (and this README) to the repo. Either:
   - drag the files into the repo on github.com, **or**
   - from this folder:
     ```bash
     git init
     git add .
     git commit -m "Reading Light — Leica M3 exposure guide"
     git branch -M main
     git remote add origin https://github.com/<your-username>/leica-m3-guide.git
     git push -u origin main
     ```
3. On GitHub, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Set **Branch** to `main` and folder to `/ (root)`, then **Save**.
6. Wait ~1 minute. Your guide will be live at:
   ```
   https://<your-username>.github.io/leica-m3-guide/
   ```

Share that URL with her. It works great on a phone.

## Editing

Open `index.html` in any text editor. The interactive logic and the camera-specific data
(shutter speeds, aperture range, film options, lighting presets) are in the `<script>` block near
the bottom — clearly labeled arrays at the top of the script.

## Custom domain (optional)

In **Settings → Pages → Custom domain** you can point your own domain at it (e.g. `light.yourname.com`).
