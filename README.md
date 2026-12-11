<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/showroom/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/showroom/banner-light.svg" />
  <img src="docs/showroom/banner-light.svg" width="100%" alt="Baxi — Ride-Hailing and Cargo Mobility App" />
</picture>

<p align="center">
  <a href="#academic-origin--initiative"><b>ACADEMIC ORIGIN ↓</b></a> &nbsp;·&nbsp;
  <a href="#visual-tour"><b>VISUAL TOUR ↓</b></a> &nbsp;·&nbsp;
  <a href="#tech-stack--structure"><b>TECH STACK ↓</b></a> &nbsp;·&nbsp;
  <a href="#run-locally"><b>RUN LOCALLY ↓</b></a>
</p>

## Academic Origin & Initiative

**Baxi** started in my university **Database Systems** course (Bu-Ali Sina University), where the graded requirement covered only the **relational SQL schema** for a multi-modal ride-hailing and freight platform (passengers, drivers, vehicles, multi-stop trips, cargo manifests, and post-trip ratings).

To see the data model come alive in a real mobile product, **I independently built this full Flutter client** as an extra personal initiative—pairing OpenStreetMap vector/tile rendering (`flutter_map` + `flutter_osm_plugin`), multi-tier fare selection, cargo logistics options, and driver rating flows.

```mermaid
erDiagram
    PASSENGER ||--o{ TRIP : books
    DRIVER ||--o{ TRIP : fulfills
    VEHICLE_TIER ||--o{ TRIP : prices
    TRIP ||--o| CARGO_MANIFEST : attaches
    TRIP ||--o| DRIVER_RATING : receives
```

---

## Visual Tour

Actual captures from the running Flutter application (high-contrast outdoor palette with native RTL layout):

<p align="center">
  <img src="docs/showroom/splash.jpg" width="30%" alt="Baxi brand splash screen" />
  <img src="docs/showroom/login.jpg" width="30%" alt="Mobile number OTP sign-in screen" />
  <img src="docs/showroom/options.jpg" width="30%" alt="Trip configuration toggles for round-trip, multi-stop, and scheduled wait time" />
</p>

<p align="center">
  <img src="docs/showroom/map.jpg" width="30%" alt="Live OpenStreetMap booking view with route polyline and four selectable service tiers" />
  <img src="docs/showroom/cargo.jpg" width="30%" alt="Cargo and light-truck logistics form with driver-assist, fragile flag, and declared value" />
  <img src="docs/showroom/rating.jpg" width="30%" alt="Post-trip five-star driver rating and written feedback sheet" />
</p>

<p align="center">
  <sub>Top: Brand splash · OTP sign-in · Round-trip &amp; multi-stop options<br/>Bottom: Live OpenStreetMap with 4 service tiers · Cargo freight booking · Post-trip 5-star driver review</sub>
</p>

---

## Core Capabilities

- **Live OpenStreetMap Routing:** Interactive map canvas (`flutter_map 6.1`, `latlong2`, `flutter_map_geojson`, `flutter_osm_plugin`) with route polylines and external navigation handoff (`url_launcher`)—requiring zero proprietary map API keys.
- **Four-Tier Mobility & Freight Selection:** Bottom-sheet fare selector across economy taxi, classic ride, premium tier, and light-truck cargo.
- **Trip Modifiers & Cargo Manifests:** Toggles for round-trip journeys, multi-destination stops, waiting time, fragile cargo handling, driver loading assistance, and declared shipment value.
- **Post-Trip Driver Feedback:** Five-star rating selector and comment submission controller.

---

## Tech Stack & Structure

| Area | Stack |
| :--- | :--- |
| **Core & State** | Flutter 3.2+ · Dart · `GetX 4.6` + `GetStorage` local session persistence |
| **Maps & Geolocation** | `flutter_map 6.1`, `latlong2`, `flutter_map_geojson`, `flutter_osm_plugin` |
| **Backend & Telemetry** | `dio 5.4` REST client · Firebase (`core`, `analytics`, `crashlytics`, `messaging` wired and optional for offline runs) |

```text
lib/
├── controller/          # Auth, map state, ride/cargo booking, and driver rating controllers
├── services/            # Dio HTTP transport, OpenStreetMap helpers, optional Firebase hooks
├── view/                # Map booking sheet, ride options, cargo manifest, and rating screens
├── splash-screen.dart
└── main.dart            # GetStorage bootstrap & RTL Locale('fa') configuration
```

---

## Run Locally

OpenStreetMap tiles work out of the box without API keys (Firebase initialization is optional for local demo runs):

```bash
git clone https://github.com/Muhammad1831/Baxi.git
cd Baxi
flutter pub get
flutter run -d chrome
flutter run -d android
```

---

## License & Contact

Released under the [MIT License](LICENSE).  
**Muhammad Saleh** — [Email](mailto:Muhammadsaleh1831@gmail.com) · [LinkedIn](https://www.linkedin.com/in/muhammad-saleh-95a80427b) · [GitHub](https://github.com/Muhammad1831)
