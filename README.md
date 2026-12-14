# Archery Scorebook

Score NFAA 300 and Vegas 300 rounds for one or more archers, save each archer's round
separately, edit saved rounds, and see your average for the week, month and year.
Works offline once installed. Scores are stored on the device in the browser's local storage.

## Put it on GitHub Pages

1. Create a new public repository on github.com (for example `archery-scorebook`).
2. Upload everything in this folder to the repository root:
   `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` and the `icons` folder.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to
   **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, then **Save**.
4. After a minute your app is live at `https://YOUR-USERNAME.github.io/archery-scorebook/`.

## Install it

- **iPhone (Safari):** open the link, tap Share, then **Add to Home Screen**.
- **Android (Chrome):** open the link, tap the menu, then **Install app**.
- **Desktop Chrome or Edge:** click the install icon in the address bar.

## Updating

Edit `index.html`, then change the `CACHE` name in `sw.js` (for example `v2`) so installed
copies pick up the new version.

Note: scores are saved per device and per address. Scores saved in the Claude version
of the app do not carry over to the GitHub version.
