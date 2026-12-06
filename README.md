# JALNETRA AI — Smart Groundwater Intelligence

**Predict. Protect. Preserve.** Frontend-only SIH prototype for exploring groundwater monitoring, analysis and conservation concepts in Andhra Pradesh.

## Run locally

```sh
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`). Build with `npm run build`.

## Prototype scope
- Responsive workspace with 13 navigation pages
- Leaflet map with clickable markers at approximate locations for all 26 districts; risk, groundwater and rainfall layer controls
- District-aware monitoring charts and filters, forecasting simulation horizon, stress and explainability views
- Scenario sliders, conservation recommendations, browser-local intervention registration, data hub and alerts
- Sample CSV export and print-to-PDF workflow

## Data caveat
All groundwater levels, rainfall values, trends, risk labels, alerts and forecast curves are generated **illustrative sample data**. They are not official, verified, live, or decision-grade. The map shows approximate point markers, not district boundary polygons. OpenStreetMap tiles need internet access. No backend, database, live API, or trained ML model is connected; forecasts are simulations and MAE/RMSE are unavailable. Conservation records use this browser's local storage.

Before operational use, integrate validated CGWB/India-WRIS/IMD/state data and reviewed administrative boundaries, document provenance, and obtain domain-expert approval.
