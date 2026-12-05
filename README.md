# The Job Hunt Ledger

A job application tracker that runs as a home-screen web app. It works offline and saves your data on your device.

## Put it on GitHub Pages (free, no coding)

1. Open `make-icons.html` in your browser and click **Download icons**. Move the 3 PNG files into this folder.
2. On github.com, create a new **public** repository, e.g. `job-tracker`.
3. Click **Add file → Upload files**. Drag in everything in this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, the 3 PNGs and this README. Click **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main**, folder **/(root)**, then click **Save**.
5. After about a minute, your app is live at `https://<your-username>.github.io/job-tracker/`.

## Add it to your home screen

- **iPhone/iPad (Safari):** open the link, tap **Share**, then **Add to Home Screen**.
- **Android (Chrome):** open the link, tap **⋮**, then **Install app** (or **Add to Home screen**).
- **Mac (Safari):** **File → Add to Dock**.
- **Mac/PC (Chrome or Edge):** click the install icon in the address bar.

## About your data

- Your data is saved on each device and is never uploaded anywhere. It doesn't sync between devices.
- On iPhone, the home-screen app keeps its data separately from Safari tabs.
- Use **Export CSV** regularly as a backup. To move your data to another device, export it there and **Import** it on the new one.
- A public repo makes the app's code visible, but not your applications.

## Updating

If you edit the files, change `VERSION` in `sw.js` (e.g. to `ledger-v2`) so devices pick up the new version.
