# Health Alert System

Health Alert System is a browser-based health alert and environmental risk dashboard. It combines user health details, live or simulated vitals, location, weather, air quality, and map data to help surface context-aware health alerts.

Live demo: https://frhamzaa17.github.io/Health-Alert-System/

Repository: https://github.com/frhamzaa17/Health-Alert-System

## Preview

![Health Alert System home screen](images/Screenshot%202026-04-20%20001837.png)

![Doctor Mode tactical map](images/Screenshot%202026-04-20%20122625.png)

![Clinical alerts and health inputs](images/Screenshot%202026-04-20%20122756.png)

## Overview

The project is designed as a health alert companion for monitoring how environmental conditions may affect a user's health. It supports manual health inputs, browser-based smartwatch heart-rate integration, simulated smartwatch data, and location-aware environmental analysis.

Users can save profile details, enter vitals, search or select a location, and receive alerts based on combinations such as low oxygen, high heart rate, poor air quality, heat sensitivity, altitude risk, stress, hydration, and respiratory conditions.

## Features

- Interactive map for exploring location-specific risk.
- Air quality and weather data using OpenWeatherMap APIs.
- Health profile setup for conditions, risk tags, age, and personal context.
- Vitals tracking for oxygen, heart rate, blood pressure, temperature, respiratory rate, hydration, sleep, steps, stress, symptoms, and activity.
- Clinical alert panel with risk score, primary concern, recommendations, and trigger explanations.
- Smartwatch connection support through Web Bluetooth for compatible heart-rate devices.
- Built-in smartwatch simulator for testing without hardware.
- Companion payload sync support for expanded wearable data.
- Local browser storage for profile and health data.
- Responsive design for desktop and mobile screens.

## Tech Stack

- HTML5
- CSS3
- JavaScript
- Leaflet.js
- Chart.js
- Axios
- OpenWeatherMap API
- Nominatim geocoding
- GitHub Pages

## Project Structure

```text
Health-Alert-System/
|-- index.html
|-- heatmap.html
|-- style.css
|-- images/
|   |-- Screenshot 2026-04-20 001837.png
|   |-- Screenshot 2026-04-20 122625.png
|   `-- Screenshot 2026-04-20 122756.png
|-- HOW_TO_CONNECT.md
`-- SMARTWATCH_INTEGRATION.md
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/frhamzaa17/Health-Alert-System.git
cd Health-Alert-System
```

Open `index.html` in a browser, or run the project with a simple local server:

```bash
python -m http.server 8000
```

Then visit:

```text
http://localhost:8000
```

## Usage

1. Open the live demo or local `index.html`.
2. Click `Doctor Mode`.
3. Enter profile details and known health conditions.
4. Add health metrics manually, connect a compatible smartwatch, or use the simulator.
5. Allow location access, search for a location, or set coordinates manually.
6. Review clinical alerts, risk score, environmental data, and recommendations.

## Smartwatch Support

The app supports direct browser Bluetooth for compatible devices that expose the standard Heart Rate Bluetooth service. Some metrics, such as SpO2, sleep, blood pressure, steps, stress, and temperature, usually require manual entry, simulator data, or a companion sync source.

See [HOW_TO_CONNECT.md](HOW_TO_CONNECT.md) and [SMARTWATCH_INTEGRATION.md](SMARTWATCH_INTEGRATION.md) for setup and integration details.

## Deployment

The project is deployed with GitHub Pages.

Live site:

```text
https://frhamzaa17.github.io/Health-Alert-System/
```

## Important Note

This project is for educational and demonstration purposes only. It is not a medical device, diagnostic tool, or replacement for professional medical advice. In an emergency or if symptoms are serious, contact a qualified healthcare professional or emergency services immediately.

## Author

Built by Hamza.
