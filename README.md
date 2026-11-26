# Mechanical Face

Mechanical Face is a browser-based hybrid watch face with a detailed local weather dashboard. It is a static website: there is no build step or package installation.

## Pages

- `index.html` — animated analog watch with a sweeping second hand, digital time and date, local temperature, and a settings menu.
- `weather.html` — current conditions, a 24-hour forecast, a 7-day forecast, and additional weather measurements.

## Run locally

Serve the project directory from a local web server, then open `index.html` (or `weather.html`) in a modern browser. For example, with Python installed:

```sh
python -m http.server 8000
```

Then visit `http://localhost:8000`. A local server is needed for service worker/PWA support, and browsers generally require a secure context such as `localhost` to provide geolocation. Opening the HTML files directly with `file://` may prevent these features from working.

## Watch face controls

Open the gear menu to access the settings:

- Choose one of four accent themes: Rose Gold, Cyan Neon, Emerald, or Sunset.
- Switch between the mechanical face and a full-screen digital clock.
- On the mechanical face, toggle lume and synthesized tick-tock audio.
- On the digital face, choose 12-hour or 24-hour time.
- Open the detailed weather page from the menu.

The clock uses the device's local time. The watch face requests location access to show the local temperature and refreshes it every 15 minutes. The weather page requests location access when opened and refreshes its forecast every 30 minutes; use its Refresh button to fetch it sooner. Both pages use the Open-Meteo forecast API. If location access is unavailable or declined, weather data is not shown.

## Project files

- `index.html`, `index.css`, `index.js` — watch face markup, styling, and behavior.
- `weather.html`, `weather.css`, `weather.js` — weather dashboard markup, styling, and behavior.
- `manifest.json`, `sw.js` — installable web app metadata and service worker for caching same-origin app files for offline loading.
- `icon.svg` — app icon referenced by the project.
- `digital-7.ttf` — digital display typeface.
- `LICENSE` — project license.

The project has no framework, package manager, or compilation step; edit the static files and serve the directory to preview changes.

## Weather data

Forecast data is provided by [Open-Meteo](https://open-meteo.com/). The browser contacts its public forecast endpoint directly. Weather features require an internet connection and browser location permission.

## License

See [LICENSE](LICENSE).
