# OrbitWatch — Module Contract

**Project:** 3D satellite tracker — Vite + Vanilla JS (ES modules) + Three.js + Tailwind CSS v4 (via `@tailwindcss/vite`).

**Shared conventions**

- Scene units: Earth radius = `1`. Y axis = Earth's rotation axis (poles). Equator lies in the X-Z plane.
- Simulation clock: `TIME_SCALE` (1 real second = 60 simulated seconds).
- Orbit-type colors (shared by scene + UI): `LEO #22d3ee`, `MEO #a78bfa`, `GEO #fbbf24`, `Heliocentric #f87171`.

## File ownership (do not edit files you don't own)

| Owner           | Files                                                          |
| --------------- | -------------------------------------------------------------- |
| Lead (me)       | `package.json`, `vite.config.js`, `src/main.js`                 |
| graphics-agent  | `src/scene.js` **only**                                        |
| data-agent      | `src/data/satellites.js` **only**                              |
| ui-agent        | `src/ui.js`, `src/style.css`, overlay markup in `index.html`   |

`index.html` currently contains `#scene-container`, `#ui-root` (pointer-events-none overlay root), and the module script `/src/main.js` — these must survive ui-agent edits.

## Data contract — `src/data/satellites.js` (frozen API)

```js
export const EARTH_RADIUS_KM;                    // 6371
export const TIME_SCALE;                         // 60
export const SATELLITES;                         // Satellite[] (see below)
export function altitudeToOrbitRadiusUnits(altitudeKm);        // -> scene units
export function orbitalPeriodSeconds(altitudeKm);              // Kepler period, seconds
export function computeSatellitePosition(sat, simTimeSeconds, target = new THREE.Vector3()); // -> THREE.Vector3
export function createOrbitLinePoints(sat, segments = 200);    // -> THREE.Vector3[]
```

Satellite record fields: `id`, `name`, `noradId` (number or `null`), `altitudeKm`, `speedKms`, `country`, `launchDate` (`'YYYY-MM-DD'`), `mission`, `orbitType` (`'LEO' | 'MEO' | 'GEO' | 'Heliocentric'`), `inclinationDeg`, `raanDeg`, `phaseDeg`. Optional: `heliocentric: true`, `renderDistanceUnits`, `haloAmplitudeUnits`, `periodSeconds`.

## Scene contract — `src/scene.js` (frozen API)

```js
export function initScene(container, satellites); // starts its own render loop + resize handling
```

Returns handles:

```js
{
  scene, camera, renderer, controls,
  satelliteObjects: Map<satId, { sat, group, hitMesh, orbitLine }>,
  setHighlight(satId | null),      // enlarge selected satellite + brighten its orbit line
  setOrbitTypeFilter(type | null), // hide satellites whose orbitType !== type (null = show all)
  focusOn(satId),                  // smooth camera flight toward the satellite; no-op if unknown
  dispose(),
}
```

- `hitMesh` is an invisible-to-the-eye but raycastable sphere around each satellite (larger than the visible dot) — the UI raycasts against these.
- `group.userData.satId` is set for reverse lookup.
- Per-frame satellite positions come from `computeSatellitePosition(sat, simTime)` where `simTime = elapsedRealSeconds * TIME_SCALE`.

## UI contract — `src/ui.js` (frozen API)

```js
export function initUI({ sceneHandles, satellites, onSelect });
```

- Implements search + orbit-type filter, the sliding details drawer, and click/hover raycasting against `sceneHandles.satelliteObjects` hit meshes.
- Calls `onSelect(sat)` when a satellite is selected (lead wires it to `sceneHandles.focusOn`).
- Uses `sceneHandles.renderer.domElement` for pointer events and `sceneHandles.camera` for raycasting.

## Integration — `src/main.js` (lead-owned, written last)

```js
import './style.css';
import { initScene } from './scene.js';
import { SATELLITES } from './data/satellites.js';
import { initUI } from './ui.js';

const sceneHandles = initScene(document.getElementById('scene-container'), SATELLITES);
initUI({ sceneHandles, satellites: SATELLITES, onSelect: (sat) => sceneHandles.focusOn(sat.id) });
```