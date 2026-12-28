# Puddle Map

Kid-friendly places and live weather from San Francisco to Monterey Bay.

- Map and places: OpenStreetMap (Leaflet, Overpass API)
- Weather and air quality: Open-Meteo
- Tides: NOAA CO-OPS
- Address search: Nominatim

No API keys needed. Saved places and notes stay in the browser on each device.

## Run it on your computer

```
cd kidmap-live
python3 -m http.server 8000
```

Then open http://localhost:8000. Opening index.html directly from disk leaves the map blank, because OpenStreetMap refuses tiles to pages without a web address.

## Put it online (GitHub Pages)

1. Create a repository and upload every file in this folder.
2. Settings → Pages → Source: deploy from branch `main`, folder `/ (root)`.
3. Open the link GitHub shows. On a phone, use Install (Android/Chrome) or Share → Add to Home Screen (iPhone).

## Files

- `index.html`: the whole app
- `manifest.webmanifest`, `icon.svg`, `icon-192.png`, `icon-512.png`: install as an app
- `sw.js`: keeps the app itself available offline (live data still needs a connection)
