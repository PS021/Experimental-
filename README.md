# ClearFrame

**A video quality enhancer that runs entirely in your phone's browser.**

Upload a video that looks blurry, grainy, blocky, dark or dull. ClearFrame analyzes it, works out what is actually wrong, and produces a cleaner, sharper, more natural-looking version, with the original audio. You can leave everything on **Auto** or fine-tune every setting yourself.

Your videos never leave your device. There is no server, no account and no build step.

---

## What is in this project

All six files must sit together in the **root** of your repository (not inside a folder).

| File | Purpose |
| --- | --- |
| `index.html` | The complete app: interface, analysis, GPU enhancement pipeline and export |
| `manifest.webmanifest` | Lets the app be installed to the home screen |
| `sw.js` | Service worker that enables offline use |
| `icon.svg` | App icon, drawn as vector graphics (no image files needed) |
| `vercel.json` | Tells Vercel to serve the files as a plain static site |
| `README.md` | This guide |

## Features

- **Automatic analysis** of noise, compression blocks, blur, exposure and color.
- **Style presets:** Auto, Clean and smooth, Sharp detail, Low-light fix, Vivid.
- **Two modes:** Quick Enhance (fastest) and Natural (best quality, with temporal smoothing between frames).
- **Nine fine-tune controls** (see below), each adjustable from your phone.
- **Live before and after preview** with a draggable comparison slider.
- **Output controls:** size (original, upscale 2x, upscale to 4K, fit within 1080p or 720p), file quality (Standard, High, Maximum), clip start and length, keep or remove audio.
- **Progress display** with speed in frames per second and estimated time remaining.
- **Installable and offline-capable** as a Progressive Web App.
- **Automatic light and dark appearance.**

### Fine-tune controls

| Control | What it does |
| --- | --- |
| Denoise | Removes grain and noise while keeping edges |
| Remove compression blocks | Smooths blocky artifacts from heavily compressed video |
| Sharpness | Restores crispness without harsh halos |
| Temporal smoothing | Reduces flicker and shimmer between frames (Natural mode only) |
| Brightness | Brightens or darkens the whole picture |
| Contrast | Increases or decreases tonal separation |
| Shadow recovery | Lifts detail in dark areas |
| Highlight control | Tames overly bright areas |
| Color richness | Adds or reduces color intensity |

---

## Deploy on Vercel

You need the six files in a GitHub repository first (see "Upload to GitHub" below).

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub.
2. Select **Add New**, then **Project**.
3. Under **Import Git Repository**, choose your repository and select **Import**.
4. On the configuration screen, leave these as they are:
   - **Framework Preset:** Other
   - **Root Directory:** `./`
   - **Build Command, Output Directory, Install Command:** leave empty (`vercel.json` already sets them).
5. Select **Deploy** and wait for it to finish.
6. Open the address Vercel gives you, for example `https://your-project.vercel.app`.

### Fixing "404: NOT_FOUND" on Vercel

This error means Vercel could not find `index.html` at the top level of what it deployed. Check these in order:

1. **File location.** Open your GitHub repository. `index.html` must be visible on the first screen, next to `sw.js` and `vercel.json`. If it is inside a folder, either move all files up to the root, or in Vercel open **Project Settings > General > Root Directory**, enter that folder name, save, and redeploy.
2. **File names.** Phones often rename downloads, for example `index (1).html` or `index.html.txt`. The names must match the table above exactly, in lowercase.
3. **Project settings.** In **Settings > General**, make sure **Framework Preset** is **Other** and that no Build Command or Output Directory override is set.
4. **Check what Vercel received.** Open **Deployments**, select the latest deployment, and open the **Source** tab. `index.html` must be listed there.
5. **Redeploy.** After any change, go to **Deployments**, open the menu on the latest deployment and choose **Redeploy**.

## Upload to GitHub

1. Sign in at [github.com](https://github.com) and create a **new public repository**.
2. Select **Add file > Upload files**, choose all six files, and select **Commit changes**.
3. Confirm that all six files appear on the repository's main page.

## Alternative: GitHub Pages

1. In the repository, open **Settings > Pages**.
2. Set **Source** to **Deploy from a branch**, **Branch** to `main`, folder to `/ (root)`, and select **Save**.
3. After about a minute your site is available at `https://<username>.github.io/<repository>/`.

## Install as an app

Open your deployed address first, then:

- **Android (Chrome or Brave):** tap **Install as an app** at the bottom of the page, or open the browser menu and choose **Install app** or **Add to Home screen**.
- **iPhone and iPad (Safari):** tap **Share**, then **Add to Home Screen**.
- **Desktop (Chrome or Edge):** click the install icon in the address bar.

Installing requires HTTPS, which Vercel and GitHub Pages both provide. After the first load the app also works offline.

## Run locally

- **Quick:** open `index.html` directly in Chrome, Edge or Firefox. Installation and offline mode are not available this way.
- **With a local server:** run `python3 -m http.server 8000` in the project folder and open `http://localhost:8000`. To try it on a phone, use the same Wi-Fi and open `http://<computer-ip>:8000` (installing is not offered over plain HTTP).

---

## Using the app

1. Tap **Choose a video**. Clips are processed up to 60 seconds at a time; use **Clip start** and **Clip length** under **Output** to select the part you want.
2. Wait for the analysis. The panel shows how serious each problem is and the plan chosen.
3. Drag the slider on the preview to compare the original (left) with the enhanced result (right).
4. Pick a **Style** preset, or leave it on **Auto**.
5. Choose **Quick Enhance** or **Natural**.
6. Optionally adjust the **Fine-tune** sliders. Selecting a preset or **Reset to Auto** restores the recommended values.
7. Open **Output** to choose size, file quality, clip range and audio.
8. Tap **Enhance and save**. Keep the screen on and the browser tab open until it finishes.
9. Preview the result, then tap **Download**, or **Share / save to Photos** if your device offers it.

## How it works

1. **Analysis.** Five frames are sampled. Noise is estimated with a high-pass filter, blockiness from luminance steps on an 8-pixel grid, blur from edge gradients, and exposure and color from histograms. Resolution is never used to decide how much to process.
2. **Enhancement.** Every frame passes through a WebGL2 pipeline on the GPU: noise-matched edge-preserving denoising, grid-aware deblocking, motion-adaptive temporal smoothing, contrast-adaptive sharpening, tone and color adjustments, and optional upscaling.
3. **Export.** Frames and audio are recorded with the browser's built-in encoder: WebM on Chrome, Brave and Firefox, MP4 on Safari.

If the device cannot keep up with the video's frame rate, quality is lowered automatically. If frames are still dropped, the result message tells you.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| "This video format cannot be opened" | The browser cannot decode the file. Convert it to standard H.264 MP4 and try again. |
| Result says frames were dropped | Use Quick Enhance, choose a smaller output size, or use a lower-resolution clip. |
| Export stops or stutters | Keep the screen on and the app in the foreground. Browsers pause video processing in the background. |
| No Install button | Install only works on the HTTPS address. On iPhone use Share > Add to Home Screen. |
| Downloaded WebM has no seek bar in a gallery app | Chrome WebM files carry no duration metadata. The file plays fine in VLC or similar players. |
| An update does not appear | Change the cache name on the first line of `sw.js` (for example `clearframe-v1` to `clearframe-v2`), commit, and reload. |

## Limitations

- Export runs in real time: a one-minute clip takes about one minute.
- Upscaling uses classic interpolation with sharpening. It does not use a neural network and will not invent detail that is not in the original.
- ClearFrame improves picture quality. It does not add frames, so it does not convert 30 fps motion to 60 fps.
- Very high resolutions such as 4K are demanding on phones; expect automatic quality reduction on slower devices.

## Privacy

All processing happens locally in your browser. No video, audio or analysis data is sent anywhere.
