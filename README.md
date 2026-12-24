# Weather CRT

A retro-CRT weather terminal in a single HTML file — no build step, no dependencies
(beyond Google Fonts), no API keys.

![screenshot](screenshot.png)

## Features

- **Retro CRT presentation** — phosphor glow, scanlines, glass vignette, flicker,
  and a real barrel-distortion "glass bulge" (canvas-generated SVG displacement map),
  full-screen.
- **Live current weather** via the [Open-Meteo](https://open-meteo.com/) API:
  temperature, condition (ASCII-art icons for all 27 WMO codes), feels-like,
  wind, humidity, precipitation, pressure.
- **Location modes** — auto GPS, or by city (Open-Meteo geocoding), remembered
  between visits. Deep-link with `?city=Tokyo`.
- **Weather alerts** — EAS-style yellow scrolling crawl at the top of the screen,
  powered by the US National Weather Service API (`api.weather.gov`). Severe/extreme
  alerts make the label blink. Outside NWS coverage the bar simply stays hidden.
- **7-day outlook** — per-day glyph, min/max temperature bars scaled across the
  week, and max wind speed.
- **Press F1** to cycle phosphor color (green → amber → cyan).

## Usage

Open `weather-crt.html` in any modern browser — that's it. The favicon is embedded
as a data URI, so the single file is fully self-contained. `favicon.svg` is the
editable source of the icon.

```
xdg-open weather-crt.html
```

## Notes

- Auto-refreshes alerts and weather every 10 minutes.
- The CRT bulge strength is the `SCALE` constant near the top of the script.
- NWS alerts cover the US and its territories; elsewhere the page shows
  "no active alerts".