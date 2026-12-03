# Changelog

All notable changes to Flight Sim Overlay are documented here. Versions follow
[Semantic Versioning](https://semver.org/).

## [2.1.0] - 2026-10-16

### Added

- Route-aware navigation display using imported SimBrief route data.
- Full route visualization in the overlay header.
- Active waypoint tracking and highlighting.
- Completed, active, and future waypoint route states.
- Theme-aware route progression styling synchronized with the flight phase timeline.
- SimBrief waypoint identifier preservation throughout the route-tracking pipeline.
- Enhanced telemetry payload including:
  - `route_points`
  - `next_waypoint`
  - `simbrief_ete_seconds`
  - `calculated_ete_seconds`
  - `display_ete_seconds`
  - `calculated_eta_formatted`
- Route waypoint legend support for documentation and anatomy diagrams.

### Changed

- Header layout redesigned to prioritize route awareness.
- Flight identity section expanded to include full route display.
- Connection status indicators relocated closer to the flight phase indicator.
- Callsign styling improved for visibility and readability.
- Route progression visuals now mirror flight phase progression visuals.
- Route awareness automatically honors the selected theme colors.
- Navigation display now surfaces next waypoint information directly within the route strip.

### Improved

- Active waypoint distance calculations now use imported route geometry rather than relying solely on simulator navigation variables.
- SimBrief route imports now preserve route fix names and identifiers.
- Route progression is more accurate for long and complex flight plans.
- Viewer awareness of flight routing and navigation status.
- Ground ETA and ETE reliability when simulator-provided values are unavailable or unreliable.

### Fixed

- Fixed next-waypoint distance reporting scenarios that could display incorrect or zero values.
- Fixed loss of waypoint identifiers during SimBrief route parsing.
- Fixed route progress tracking always favoring the destination airport instead of the active route fix.
- Fixed route visualization not exposing imported SimBrief waypoints.
- Fixed ETE values displaying as `0h 00m` when simulator GPS timing values were unavailable.
- Fixed ETA values displaying as `00:00Z` during gate and taxi operations.
- Fixed route-awareness data not being available to the overlay frontend.

### Navigation

- Added active waypoint awareness.
- Added distance-to-next-waypoint tracking.
- Added route progression visualization.
- Added route-aware telemetry enhancements.
- Added groundwork for future direct-to waypoint support and dynamic airborne ETA/ETE calculations.

### Documentation

- Updated README documentation for Route Awareness.
- Updated anatomy diagrams for Version 2.1.
- Added documentation for active waypoint tracking and route progression visualization.

### Credits

Route Awareness, active waypoint tracking, navigation visualization, route progression enhancements, and ETA/ETE improvements contributed by [@madamoyyc-source](https://github.com/madamoyyc-source).

## [2.0.2] - 2026-07-25

### Security

- Updated Pillow from 11.1.0 to 12.3.0 to include the latest supported security
  fixes.

## [2.0.1] - 2026-07-25

### Fixed

- Live overlay settings now refresh without duplicating animation or polling loops.
- Demo mode is enabled before telemetry services start, including when using the
  legacy mock-server launcher.
- Arrival taxi detection honors the configured taxi-speed threshold.
- SimBrief plans with missing airline or flight-number fields no longer fail to
  parse.
- Fully transparent panels no longer retain a faint gradient.

## [2.0.0] - 2026-07-25

### Added

- A native system-tray controller with connection status, overlay/settings
  shortcuts, all theme and aircraft choices, transparency presets, random theme,
  SimBrief refresh, reset-to-defaults, and quit actions.
- A responsive graphical settings studio with persistent JSON configuration and
  a live overlay preview.
- Fifteen curated theme sets and six selectable aircraft silhouettes.
- Adjustable transparency with synchronized slider and numeric input, scale,
  width, edge anchoring, offsets, motion smoothing, metric placement, visibility,
  polling, reconnection, and flight-phase thresholds.
- A ten-stage gate-to-gate flight-phase state machine with configurable
  hysteresis: at gate, departure taxi, departure, climb, cruise, descent,
  approach, arrival, arrival taxi, and final gate.
- SimBrief flight-plan integration, including a force-refresh action and parsing
  for route geometry, distance, cruise altitude, airports, aircraft, and callsign.
- Route-aware progress tracking that maps current SimConnect latitude/longitude
  onto the imported flight-plan polyline and prevents backward marker jumps.
- SayIntentions.AI `flightJSON` discovery through its supported local HTTP
  endpoint with local-file fallback. Credentials remain server-side.
- VATSIM public-feed callsign tracking.
- SimConnect, SimBrief, SayIntentions, and VATSIM status indicators.
- A built-in animated demo flight (`python server.py --demo`) for testing without
  starting Microsoft Flight Simulator.
- Health, telemetry, settings, catalog, random-theme, reset, and SimBrief-refresh
  JSON APIs.
- An anatomical overlay diagram and component reference in the README.
- Environment templates and workstation-local configuration through `.env`.

### Changed

- Rebuilt the overlay as a modern glass instrument strip with responsive metric
  banks, a corrected heading tape, route identity, phase timeline, and status rail.
- Separated application, configuration, telemetry, integrations, phase inference,
  progress tracking, and tray behavior into testable modules.
- Made all progress-bar aircraft glyphs intrinsically point right. The orientation
  is consistent across every aircraft type, the settings picker, and live preview.
- Replaced observed-maximum ETE progress with position-based route progress.
- Updated refresh behavior from one-second chained browser work to configurable,
  cached service polling and smoothly interpolated presentation.
- Reduced runtime dependencies to the packages the application actually uses.
- Refreshed setup, OBS/browser-source, customization, troubleshooting, privacy,
  and integration documentation.

### Fixed

- Distance overwriting the altitude element.
- The malformed `:middle-row` class and progress-bar alignment.
- The unexplained −10° magnetic-heading offset.
- Heading animation taking the long way around when crossing north.
- Crashes at startup when SimConnect or Microsoft Flight Simulator is unavailable.
- Null telemetry values throwing browser formatting exceptions.
- Aircraft marker drift caused by separate progress calculations.
- Phase flicker caused by single-sample altitude and ground-state changes.

### Security

- `.env`, persisted user settings, caches, and logs are excluded from version control.
- SayIntentions API credentials discovered in `flightJSON` are never exposed through
  the settings or telemetry APIs.
