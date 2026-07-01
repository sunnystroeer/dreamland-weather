# Dreamland Weather Monitor

Live at: **https://sunnystroeer.github.io/dreamland-weather/**

Self-contained HTML dashboard for monsoon-season operational decision support across all 23 Dreamland Safari Tours operating locations (day tours, backpacking, HQ). Pulls live weather + wildfire risk from three public APIs, computes 7-day severity across five categories, and surfaces a Concern Board sorted worst-first.

**Data sources (all CORS-open, no API keys):**
- `api.weather.gov` — NWS active alerts (flash flood, red flag, heat, wind, winter)
- `api.open-meteo.com` — hourly + daily forecast
- WFIGS on `services3.arcgis.com` (NIFC) — currently active wildfires

**Escalation rule.** The dashboard never auto-cancels a trip; it surfaces the call. Any Orange within 72 hr of an active tour → loop the trip lead. Any Red → escalate to Sunny / Paul / dispatch.

## How to update the deployed dashboard

The source of truth is this repo — GitHub Pages serves `index.html` from `main`.

```bash
cd ~/Claude\ Code/dreamland-weather
# edit index.html
git add index.html
git commit -m "your change"
git push
```

Pages rebuilds within ~30–60 s and the URL serves the new version.

The canonical build artifact still lives on Drive at
`DREAMLAND SAFARI TOURS - AI COMMAND/projects/2026-W27-weather-monitor-dashboard/dreamland-weather-monitor.html`
and mirrors this repo's `index.html`.

## Paperclip context
- Built: DRE-96 (dashboard) + DRE-98 (deploy)
- Owner: CTO agent
