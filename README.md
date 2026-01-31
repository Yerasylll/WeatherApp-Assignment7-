# WeatherApp (Assignment 7 — Data & Networking)

**Author:** Yerasyl Alimbek

## Project Overview
WeatherApp is a SwiftUI iOS application that fetches and displays current weather and a short forecast for a given city. The app uses the Open-Meteo API for weather data and implements local caching to support offline display of the most recent successful response.

## Functional Requirements & Implementation Status
- Search: user can enter a city name (no suggestions or history implemented).
  - Status: Partially implemented. The app accepts a city name via a search field and a search button. No suggestions/history list is provided.

- Weather screen: show at minimum city, temperature, condition, min/max (or feels like), humidity, wind, and last update time.
  - Status: Implemented. The weather card displays the city, current temperature, condition (icon), humidity, wind speed, and last update time. The 3-day forecast shows min/max temperatures.

- Forecast: show at least a 3-day forecast (daily) OR a 24-hour forecast (hourly).
  - Status: Implemented. The app renders a 3-day daily forecast from the `daily` data returned by the API.

- Offline/Cache: save the last successful response locally and display it when the network is unavailable (with a clear offline label).
  - Status: Implemented. `CacheManager` persists the last `WeatherResponse` in `UserDefaults`. When offline or on failure, the app loads cached data and shows the label "Showing cached data".

- Settings: allow switching units (Celsius/Fahrenheit) OR switching language of labels (EN/RU/KZ).
  - Status: Implemented (units). `SettingsView` provides a segmented picker to switch between Celsius and Fahrenheit. The selection is persisted using `UserDefaults` and triggers a refresh.

- Error handling: graceful UI for empty input, city not found, network timeout, API rate limit/other errors.
  - Status: Partially implemented. The app shows a user-facing error message for empty input and a generic message on fetch failure and falls back to cached data. Known gaps:
    - Unknown city currently maps to a default coordinate (Astana) rather than returning a "city not found" error.
    - HTTP status codes (e.g. 429 for rate limiting) and `Retry-After` header handling are not explicitly implemented.

## Architecture & Important Files
- Language & Frameworks: Swift, SwiftUI, Combine.
- Networking: `WeatherService.swift` — constructs API requests for Open-Meteo and decodes JSON responses into `WeatherResponse`.
- ViewModel: `WeatherViewModel.swift` — orchestrates fetching, caching, UI state, error messages, and unit selection.
- Views: `WeatherView.swift` (main UI), `SettingsView.swift` (unit picker).
- Models: `WeatherData.swift` — `WeatherResponse`, `CurrentWeather`, `DailyForecast`, `HourlyForecast`.
- Caching: `CacheManager.swift` — saves and validates cached weather (1 hour validity).

## API Details
- Weather API: Open-Meteo (https://open-meteo.com/). The app requests current, daily, and hourly fields and sets timezone to `auto`.
- Simplified geocoding: `WeatherService.getCoordinates(for:)` maps a list of known city names to coordinates. Unknown cities return a default coordinate (current behavior) — this is a known limitation.

## How to Run
1. Open the project in Xcode (the workspace or the `.xcodeproj`).
2. Select an iOS Simulator or a connected device running a compatible iOS version.
3. Build and run (⌘R). The app shows a search field; enter a supported city name (e.g., "Astana", "Almaty", "London") and tap the search button.

## Testing
- Basic test scaffolding exists in `WeatherAppTests/WeatherAppTests.swift`. Add tests for the following cases to improve coverage:
  - Empty input validation.
  - Cache fallback when network fetch fails.
  - City-not-found behavior (if geocoding is updated to return nil for unknown cities).
  - HTTP 429 / rate-limit handling behavior (when implemented).

## Known Limitations & Future Improvements
- Replace the simplified city-to-coordinate mapping with a proper geocoding API to support arbitrary city names and avoid silently defaulting to Astana.
- Implement explicit HTTP response status handling, including 429 rate limiting and timeouts. Use `Retry-After` when available to display or retry appropriately.
- Add search suggestions and a local search history UI.
- Expand offline behavior to show the timestamp of cached data more prominently and allow manual refresh retries.
- Unit/integration tests for networking, parsing, caching, and error scenarios.

## Files of Interest
- `WeatherApp/Services/WeatherService.swift`
- `WeatherApp/ViewModels/WeatherViewModel.swift`
- `WeatherApp/Views/WeatherView.swift`
- `WeatherApp/Views/SettingsView.swift`
- `WeatherApp/Utilities/CacheManager.swift`
- `WeatherApp/Models/WeatherData.swift`

## Assignment Compliance Summary
- Search input: implemented (no suggestions/history).
- Weather screen: implemented.
- Forecast: implemented (3-day daily).
- Offline/cache: implemented (last response, 1-hour validity, visible offline label).
- Settings (units): implemented.
- Error handling: partial (empty input and generic error handled; city-not-found and 429/timeouts need improvement).

