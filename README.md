# DayTrace — My Day, My Moves

A mobile-first personal movement/day tracker. The app UI and app logic live in **one `index.html` file**. Supporting files provide offline shell caching, install metadata, and GitHub Pages deployment.

## Included files

- `index.html` — full app: GPS watch, Haversine distance, manual stops, timeline, places, travel costs, expenses, journal, search, weekly summary, map, exports, PIN lock.
- `sw.js` — caches the same-origin app shell for repeat visits/offline launch.
- `manifest.webmanifest` — installable web-app metadata.
- `.github/workflows/deploy.yml` — automatically deploys the repository to GitHub Pages on pushes to `main` or `master`.

## Deploy on GitHub Pages

1. Create/open your GitHub repository and upload these files while preserving the `.github/workflows/deploy.yml` path.
2. Commit to the `main` branch (or `master`).
3. In GitHub, open **Settings → Pages**. Set the source to **GitHub Actions** if it is not already selected.
4. Open the repository's **Actions** tab and wait for **Deploy DayTrace to GitHub Pages** to finish.
5. Open the Pages URL shown in the workflow deployment.

GPS requires HTTPS and location permission. GitHub Pages provides HTTPS. Keep the app open during tracking: mobile browsers may throttle or stop GPS callbacks while the screen is locked.

## Privacy and important limitations

- Records are saved in this browser's `localStorage`; they are not sent to a DayTrace backend. Anyone with access to the unlocked browser profile may be able to view them.
- GPS records are stored locally. The app requests location while tracking is active; reverse geocoding uses the public OpenStreetMap Nominatim service when internet is available. Map tiles also load from OpenStreetMap. These network requests disclose the requested coordinates/IP to those providers; use manual check-ins if you do not want reverse-geocoding requests.
- Browser storage is not an encrypted vault and may be erased by clearing site data. Export JSON backups regularly.
- The optional 4-digit PIN is a privacy screen, not strong cryptographic protection. Do not rely on it to protect highly sensitive data.
- Offline mode supports saved records and manual check-ins. Map tiles and reverse geocoding need internet. Leaflet is loaded from a CDN; if it was not cached while online, the map itself may not load offline.
- GPS distance is an estimate based on sequential samples. GPS drift can add distance, especially indoors or in poor signal. It is not a precise odometer.
- This is a static client-side app. It does not have background tracking after the browser closes, and browser/OS power management can interrupt location updates.

## Local testing

Serve the folder over localhost (not by opening `index.html` as a `file://` URL) so the service worker and geolocation APIs can work:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`. On a phone, use the HTTPS GitHub Pages deployment for GPS.

## Backups

Use **History → Export all data (JSON)**. Importing a JSON backup replaces current records, so export the current data first if needed.
