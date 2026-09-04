# Flight replay and maps

## Interactive map

The flight map displays the recorded route and important analysis markers. Available base layers depend on deployment configuration. Long tracks are simplified for display without replacing the stored source track.

## Replay controls

For tracks with at least two points, use play, pause, reset, direct timeline seeking, and speeds from 0.5x to 8x. The map marker and altitude-chart cursor remain synchronized. Thermal ranges receive a visual highlight.

## 3D replay

The 3D view normalizes longitude, latitude, and altitude into a local scene. A route line, ground projection, and moving marker show the flight. If WebGL is unavailable, SimSoar falls back to a synchronized top-down 2D canvas. The normal map remains available.

## Airspace overlay

When active airspace data overlaps the route bounds, it can be enabled as a map layer. SimSoar checks track points and connecting segments against stored two-dimensional polygons and lists possible crossings.

Airspace floor and ceiling labels are displayed but are not evaluated against flight altitude. Imported data can be incomplete or outdated. Never use this feature for real-world navigation or clearance decisions.
