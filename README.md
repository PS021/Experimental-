# Clearcut

**Adaptive video quality restoration that runs entirely in your phone's browser.**

Clearcut analyzes a video, works out what is actually wrong with it (noise, compression blocks, blur, poor exposure, dull color) and applies only the corrections that are needed. It does not rely on resolution alone: a 4K clip that is noisy or heavily compressed gets restored at 4K, and a clip that is already clean is left almost untouched.

Everything happens on your device. Videos are never uploaded anywhere. There is no server, no account and no build step.

---

## Features

- **Quality analysis.** Samples five frames and measures noise, compression block artifacts, blur, exposure and color saturation.
- **Adaptive restoration.** Chooses a combination of denoising, deblocking, sharpening, shadow and highlight recovery, and gentle color correction based on the measurements.
- **Two processing modes.** Quick Enhance (lighter and faster) and Natural (higher quality, adds temporal cleanup across frames).
- **Live before/after preview.** Drag the slider to compare the original with the restored result.
- **Output size control.** Keep the original size, upscale 2x (capped at 4K), or fit within 1080p.
- **Progress reporting.** Shows percentage, processing speed (frames per second) and estimated time remaining.
- **Original audio preserved.**
- **Installable and offline-capable** as a Progressive Web App (PWA).

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | The complete application (interface, analysis, WebGL pipeline, export) |
| `manifest.webmanifest` | App name, colors and icons for installation |
| `sw.js` | Service worker that enables offline use |
| `icon-192.png`, `icon-512.png` | Standard app icons |
| `icon-maskable-512.png` | Icon for Android adaptive masks |
| `apple-touch-icon.png` | Home screen icon for iPhone and iPad |

All seven files must be in the same folder (the repository root).

---

## Deploy to GitHub Pages

You can do all of this from a phone or a computer.

1. Sign in at [github.com](https://github.com) and create a **new repository**. Choose any name, for example `clearcut`, and set it to **Public**.
2. Open the repository and select **Add file > Upload files**.
3. Select **all seven files** listed in the table above, including the four icons and `README.md`, and upload them.
4. Select **Commit changes**.
5. Open the repository **Settings**, then **Pages** in the left menu.
6. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
7. Set **Branch** to `main` and the folder to `/ (root)`, then select **Save**.
8. Wait about one minute and refresh the Pages settings screen. It will show your site address:

   `https://<your-username>.github.io/<repository-name>/`

9. Open that address on your phone to use the app.

## Install as an app

Installing gives you a home screen icon, a full-screen window and offline use. Open your GitHub Pages address first, then:

**Android (Chrome)**
1. Tap **Install as an app** at the bottom of the page, or open the browser menu and choose **Install app** or **Add to Home screen**.
2. Confirm. The Clearcut icon appears on your home screen.

**iPhone and iPad (Safari)**
1. Tap the **Share** button.
2. Choose **Add to Home Screen**, then tap **Add**.

**Desktop (Chrome or Edge)**
1. Click the install icon in the address bar, or open the browser menu and choose **Install Clearcut**.

Installation requires the site to be served over HTTPS, which GitHub Pages provides.

## Run locally

**Option A: open the file directly.** Double-click `index.html` to open it in Chrome, Edge or Firefox. The app works, but installation and offline mode are not available this way.

**Option B: run a local web server.**
1. Open a terminal in the project folder.
2. Run `python3 -m http.server 8000`.
3. Open `http://localhost:8000` on the same computer. Installation and offline mode work on `localhost`.
4. To try it on a phone, connect both devices to the same Wi-Fi and open `http://<computer-ip>:8000` on the phone. The app works, but installation is not offered because the address is not HTTPS.

---

## Using the app

1. Tap **Choose a video** and select a clip of up to one minute. Longer videos are trimmed to the first 60 seconds.
2. Wait a moment while the video is analyzed. The panel shows how severe each issue is and the plan that was chosen.
3. Drag the slider over the preview to compare the original (left) with the restored result (right).
4. Choose a mode:
   - **Quick Enhance:** lighter filtering, no temporal cleanup, fastest.
   - **Natural:** stronger restoration with temporal cleanup, best quality.
5. Adjust **Strength** if you want a gentler or stronger effect. 100% is the recommended starting point.
6. Choose an **Output size**.
7. Tap **Enhance and save**. Keep the screen on and the browser tab open until it finishes.
8. When it is done, preview the result, then tap **Download**, or **Share / save to Photos** if your device offers it.

## How it works

1. **Analysis.** Five frames are sampled. Noise is estimated from a high-pass filter, blockiness from luminance steps on an 8-pixel grid, blur from edge gradients, and exposure and color from histograms.
2. **Planning.** Strengths for each correction are derived from those measurements. Resolution is never used to decide how much to process.
3. **Per-frame GPU pipeline (WebGL2).**
   - Edge-preserving denoising matched to the measured noise level
   - Grid-aware deblocking of compression artifacts
   - Motion-adaptive temporal cleanup (Natural mode)
   - Contrast-adaptive sharpening
   - Shadow lift, highlight control and gentle vibrance
   - Optional upscaling
4. **Export.** The processed frames and the original audio are recorded with the browser's built-in encoder: WebM on Chrome and Firefox, MP4 on Safari.

If the device cannot keep up with the video's frame rate, the app lowers its processing quality automatically. If frames are still dropped, the result message tells you.

## Browser support

| Browser | Support |
| --- | --- |
| Chrome / Edge (Android and desktop) | Supported |
| Firefox | Supported |
| Safari (iOS 15 and later, macOS) | Supported |

Required features are WebGL2 and MediaRecorder. Older browsers show a clear error message.

## Updating the app

Browsers cache the installed app. After you change any file, open `sw.js` and change the cache name on the first line (for example `clearcut-v2` to `clearcut-v3`), then commit. Installed copies pick up the new version the next time they are opened online.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| "This video format cannot be opened" | The browser cannot decode that file. Convert it to standard H.264 MP4 and try again. |
| Result message says frames were dropped | Use **Quick Enhance**, choose **Same as original** or **Fit within 1080p**, or use a lower-resolution clip. |
| Export stops or stutters | Keep the screen on and the app in the foreground. Browsers pause video processing in background tabs. |
| No **Install** button | Install only works on the HTTPS GitHub Pages address, not on a local file. On iPhone, use Share > Add to Home Screen. |
| Downloaded WebM shows no seek bar in a gallery app | Chrome WebM files carry no duration metadata. The file plays correctly; use a player such as VLC or convert to MP4. |
| The update does not appear | Change the cache name in `sw.js` as described above, then reload. |

## Limitations

- Processing takes roughly as long as the video itself (a one-minute clip takes about one minute), because frames are recorded in real time.
- Upscaling uses classic interpolation with sharpening. It does not use a neural network and will not invent detail that is not in the original.
- Very high resolutions such as 4K are demanding on phones; expect automatic quality reduction on slower devices.
- Maximum clip length is 60 seconds.

## Privacy

All processing happens locally in your browser. No video, audio or analysis data leaves your device.
