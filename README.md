# OrbitWatch — 3D Satellite Tracker

A real-time 3D satellite tracker built with Vite, Vanilla JS, Three.js, and Tailwind CSS v4.

## Project Structure

```
├── CONTRACT.md           # Module contracts and API specifications
├── index.html            # Entry point with scene container and UI root
├── package.json          # Project dependencies
├── vite.config.js        # Vite configuration with Tailwind CSS plugin
├── src/
│   ├── main.js           # Lead: Integration entry point (written last)
│   ├── scene.js          # graphics-agent: 3D rendering and scene management
│   ├── ui.js             # ui-agent: User interface and interactions
│   ├── style.css         # ui-agent: Styling
│   └── data/
│       └── satellites.js  # data-agent: Satellite data and orbital computations
└── dist/                 # Build output
```

## Getting Started

### Install Dependencies

```bash
npm install
```

### Development Server

```bash
npm run dev
```

Opens at `http://localhost:5173`

### Build for Production

```bash
npm run build
```

### Preview Build

```bash
npm run preview
```

## Module Contracts

See `CONTRACT.md` for detailed API specifications for each module:

- **Data Contract** (`src/data/satellites.js`): Satellite data structures and orbital calculations
- **Scene Contract** (`src/scene.js`): 3D rendering, camera control, and satellite visualization
- **UI Contract** (`src/ui.js`): Search, filtering, details drawer, and raycasting interactions

## Shared Conventions

- **Scene Units**: Earth radius = 1 unit. Y-axis = Earth's rotation axis (poles). Equator in X-Z plane.
- **Time Scale**: 1 real second = 60 simulated seconds (`TIME_SCALE`)
- **Orbit Colors**:
  - LEO: `#22d3ee` (cyan)
  - MEO: `#a78bfa` (purple)
  - GEO: `#fbbf24` (amber)
  - Heliocentric: `#f87171` (red)

## File Ownership

**Do not edit files you don't own.**

| Owner           | Files |
| --------------- | ------ |
| Lead (you)      | `package.json`, `vite.config.js`, `src/main.js` |
| graphics-agent  | `src/scene.js` |
| data-agent      | `src/data/satellites.js` |
| ui-agent        | `src/ui.js`, `src/style.css`, overlay markup in `index.html` |

## Tech Stack

- **Vite**: Fast build tool and dev server
- **Three.js**: 3D graphics library
- **Tailwind CSS v4**: Utility-first CSS framework
- **satellite.js**: Satellite orbital calculations
- **Vanilla JS (ES modules)**: No framework dependencies
