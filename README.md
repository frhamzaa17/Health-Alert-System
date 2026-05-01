# Health Alert System

A browser-based health and environmental risk dashboard that combines user profile data, health metrics, live location context, weather, air quality, elevation, and wearable inputs to generate practical health alerts.

Live demo: https://frhamzaa17.github.io/Health-Alert-System/

Repository: https://github.com/frhamzaa17/Health-Alert-System

## Overview

Health Alert System is a client-side web application built for monitoring health risk in changing environmental conditions. The application lets users maintain a basic health profile, enter or simulate vitals, connect compatible heart-rate wearables, and evaluate location-specific risk using environmental APIs.

The dashboard is designed around a "Doctor Mode" workflow: collect patient context, fetch local environmental data, calculate risk signals, explain alert triggers, and provide precautionary recommendations. It is intended for educational, demonstration, and prototype use, not clinical diagnosis.

## Preview

![Health Alert System home screen](images/Screenshot%202026-04-20%20001837.png)

![Doctor Mode tactical map](images/Screenshot%202026-04-20%20122625.png)

![Clinical alerts and health inputs](images/Screenshot%202026-04-20%20122756.png)

## Core Features

- Location-based risk assessment using map selection, manual coordinates, browser geolocation, and place search.
- Environmental intelligence from air quality, weather, short-range forecast, and elevation data.
- Health profile management for age, medical conditions, risk tags, baseline SpO2, smoking status, acclimatization, and personal context.
- Vitals capture for oxygen saturation, heart rate, blood pressure, temperature, respiratory rate, hydration, sleep, steps, stress, symptoms, and activity state.
- Clinical alert scoring with severity levels, primary concern, explanations, insights, and recommended precautions.
- Web Bluetooth heart-rate support for compatible devices exposing the standard Bluetooth Heart Rate service.
- Built-in smartwatch simulator and auto-test scenarios for validating workflows without physical hardware.
- Companion payload sync for richer wearable data from an external bridge or pasted JSON payload.
- Local browser persistence using `localStorage` for profile, health data, baseline samples, timeline entries, and bridge settings.
- Doctor summary export for generating a text report of the current assessment.
- Responsive interface for desktop and mobile use.

## Technical Architecture

The project is a static front-end application. It does not require a backend server for normal use.

```text
Browser UI
|-- index.html                 Landing page and entry point
|-- heatmap.html               Main dashboard, map, forms, alerts, and application logic
|-- style.css                  Shared styling
|-- localStorage               User profile, vitals, baseline learning, timeline data
|
|-- External APIs
|   |-- OpenWeatherMap         Air quality, weather, and forecast data
|   |-- Open-Meteo             Elevation lookup
|   `-- Nominatim              Forward and reverse geocoding
|
`-- Device / Data Inputs
    |-- Web Bluetooth          Heart-rate service integration
    |-- Smartwatch simulator   Test vitals and scenarios
    `-- Companion payloads     Optional JSON-based wearable sync
```

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Leaflet.js for interactive mapping
- Chart.js for pollutant charts
- Axios and Fetch API for remote API calls
- Web Bluetooth API for wearable heart-rate data
- OpenWeatherMap Air Pollution, Weather, and Forecast APIs
- Open-Meteo Elevation API
- Nominatim geocoding
- GitHub Actions and GitHub Pages for deployment

## Project Structure

```text
Health-Alert-System/
|-- .github/
|   `-- workflows/
|       `-- pages.yml
|-- images/
|   |-- Screenshot 2026-04-20 001837.png
|   |-- Screenshot 2026-04-20 122625.png
|   `-- Screenshot 2026-04-20 122756.png
|-- HOW_TO_CONNECT.md
|-- SMARTWATCH_INTEGRATION.md
|-- heatmap.html
|-- index.html
|-- README.md
`-- style.css
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/frhamzaa17/Health-Alert-System.git
cd Health-Alert-System
```

Run with any static file server:

```bash
python -m http.server 8000
```

Open:

```text
http://localhost:8000
```

You can also open `index.html` directly in a browser, but a local server is recommended for consistent browser API behavior.

## Configuration

The dashboard currently uses an OpenWeatherMap API key inside `heatmap.html`.

For production or public reuse, replace the key with your own OpenWeatherMap key and avoid committing private credentials. A static-only GitHub Pages deployment cannot securely hide client-side API keys, so restrict API keys by domain where the provider supports it.

## Usage Workflow

1. Open the live site or local server.
2. Select `Doctor Mode`.
3. Fill in the health profile and known risk factors.
4. Add vitals manually, connect a compatible smartwatch, use the simulator, or apply a companion payload.
5. Select a location through the map, search box, geolocation, or manual coordinates.
6. Run the assessment and review the risk score, alerts, trigger explanations, environmental context, and precautions.
7. Export the doctor summary if a text report is needed.

## Smartwatch Integration

The application supports browser-based Bluetooth connections for devices that expose the standard Heart Rate service. Browser and device support varies, and advanced metrics such as SpO2, sleep, blood pressure, stress, and steps are usually not available through the standard heart-rate profile.

Supported input paths:

- Direct Web Bluetooth heart-rate readings.
- Smartwatch simulation for manual testing.
- Auto-test scenarios for repeatable demo cases.
- Companion bridge polling from a local or external JSON endpoint.
- Manual JSON payload ingestion through the dashboard.

See [HOW_TO_CONNECT.md](HOW_TO_CONNECT.md) and [SMARTWATCH_INTEGRATION.md](SMARTWATCH_INTEGRATION.md) for connection details and payload examples.

## Deployment

The repository includes a GitHub Pages workflow at `.github/workflows/pages.yml`.

The expected production URL is:

```text
https://frhamzaa17.github.io/Health-Alert-System/
```

Recommended GitHub Pages settings:

- Source: GitHub Actions, or deploy from the `gh-pages` branch if using branch-based Pages.
- Branch deployment option: `gh-pages` / `/root`.

## Limitations

- This is a client-side prototype and does not provide server-side authentication, audit logging, or protected medical record storage.
- API availability, browser permissions, and device support can affect results.
- Web Bluetooth requires a compatible browser, device, and user permission.
- Alerts are rule-based and should not be interpreted as medical diagnosis.
- Client-side API keys are visible to users; use provider restrictions for public deployments.

## Medical Disclaimer

This project is for educational and demonstration purposes only. It is not a medical device, diagnostic system, or replacement for professional medical advice. If symptoms are severe or urgent, contact a qualified healthcare professional or emergency services immediately.

## Author

Built by Hamza.
