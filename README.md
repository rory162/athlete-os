# ATHLETE OS — iPhone-ready performance journal

A static, installable Progressive Web App for logging strength training, cardio, recovery, meals/fueling notes, and height history.

## What is included

- **Overview:** weekly training sessions and cardio minutes, recent VO₂ max, sleep, height, and quick-log actions.
- **Fuel journal:** meal/snack notes, meal timing, and simple fueling tags (protein source, carbohydrate/fuel, fruit/vegetables, hydration). It intentionally does not calculate calories, net calories, macro targets, or weight-loss scores.
- **Strength:** per-exercise logging with separate load and reps for each set, category, and notes.
- **Cardio:** sport, duration, optional distance, heart rate, VO₂ max, Apple Watch exercise minutes, and notes.
- **Recovery:** sleep, resting heart rate, subjective check-in, and notes.
- **Growth:** height history only.
- **Insights:** trend graph for VO₂ max, sleep, resting heart rate, height, cardio duration, and strength load.
- **Backup/restore:** export and import a JSON backup.
- **Offline shell:** service worker caches the app after its first successful load.

## Publish free with GitHub Pages

GitHub Pages supports static HTML and provides HTTPS. On GitHub Free, the Pages source repository must be public. The site itself is publicly viewable, but Athlete OS does not send journal entries to GitHub: records are saved in local browser storage on the device.

1. Sign in to GitHub and create a **new public repository** named `athlete-os`.
2. Add the files from this folder to the repository root: `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `icon-180.png`, `icon-192.png`, and `icon-512.png`.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then Save.
6. Wait for the Pages deployment to finish. GitHub will show the published HTTPS address under Settings → Pages. A project site usually has the form `https://YOUR-USERNAME.github.io/athlete-os/`.
7. On the iPhone, open that address in **Safari**. Tap **Share → Add to Home Screen**. Enable **Open as Web App** if shown, then tap **Add**.

GitHub Pages may take a few minutes to publish after the first setup. Keep the repository limited to the app's source files: never add a personal data backup JSON file to it.

## Data and privacy notes

- No login, analytics, advertising, or cloud sync is included.
- Entries are saved locally in the browser/app on that device. They do not automatically move to another phone.
- Export a backup periodically. Keep the backup somewhere private; do not upload it to the public source repository.
- The app is a personal journal, not a medical device or coaching service. Interpret growth, recovery, and performance trends with an appropriate adult or qualified professional when needed.
- iOS web apps cannot directly read Apple Health/HealthKit. Watch values must be entered manually.
- The website's source is public when hosted with GitHub Pages on the free plan. Do not enter highly sensitive personal or medical details.

## Files

- `index.html` — app UI and local data logic
- `manifest.webmanifest` — home-screen app metadata
- `sw.js` — offline app-shell caching
- `icon-*.png` — app icons
- `.nojekyll` — tells GitHub Pages to serve the static files directly
