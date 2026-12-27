# Puttalam 3D

An interactive map of Puttalam, Sri Lanka. Explore the lagoon, wind farm, clock tower, bus stand and other landmarks. Live lighting follows the estimated position of the sun over Puttalam.

## Run locally

Open index.html in a modern browser or run the following command from this directory.

    python -m http.server 8000 --bind 127.0.0.1

Visit [the map](http://127.0.0.1:8000/) or choose a rendering mode.

- [3D Lite](http://127.0.0.1:8000/?canvas=1) uses Canvas 2D to draw a simplified 3D view without WebGL.
- [Street map](http://127.0.0.1:8000/?map=2d) opens the flat map.

Drag to rotate and tilt, pinch or scroll to zoom, and use Shift-drag or right-drag to pan. In Lite mode, tap Pan to switch drag gestures. The full viewer has a Places menu and live, day, sunset and night lighting.

## Project files

The standalone HTML file contains the interface, rendering code, embedded Three.js library and compressed map data. No package installation, backend or API key is required. The map uses simulated traffic, approximate buildings and illustrative scenery.

## Credits

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/). Rendering uses [Three.js](https://threejs.org/).
