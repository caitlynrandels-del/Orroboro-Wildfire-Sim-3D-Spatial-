# Oroboro Wildfire 3D — Ember Ecology

**Live app:** <https://caitlynrandels-del.github.io/Orroboro-Wildfire-Sim-3D-Spatial-/>


A real-time 3D visualization of wildfire spread, modeled as a predator/prey
ecology rather than literal fire physics.

## What it is

A single self-contained HTML file (`Oroboro-Wildfire-3D-Spatial.html`) — a
compiled React app with Three.js and Tailwind CSS bundled inside. No install,
no build step: open the file in any modern browser and it runs.

**Not a Vision Pro / WebXR experience.** Despite "3D Spatial" in the name,
this is a flat, on-screen 3D scene you orbit with a mouse or touch — like an
interactive screensaver, not something you step inside.

## The metaphor

Instead of simulating fire with heat/fuel physics directly, the system maps
wildfire behavior onto predator/prey ecology:

| Fire concept   | Ecology role      |
|-----------------|--------------------|
| Flame front     | Predator           |
| Embers          | Prey               |
| Fuel            | Resource           |
| Wind            | Vortex field        |
| Fire whirls     | Emergent spinning behavior |

## How to run it

Just double-click the file, or open it directly in a browser:
```
open Oroboro-Wildfire-3D-Spatial.html
```
(On Windows, double-clicking it opens it in your default browser.)

## Controls

| Input          | Action              |
|-----------------|---------------------|
| Drag            | Orbit camera        |
| Scroll / pinch  | Zoom                |
| `F`             | (spawns/triggers fire — confirm in-app) |
| `SPACE`         | (secondary trigger — confirm in-app) |

## HUD

The on-screen readout shows live stats:
- **FR** — frame rate
- **FLAME** — active flame count
- **FUEL** — remaining fuel

## Relationship to the rest of the OASIS project

Shares the "Oroboro" name and salience-engine concept with the other
Sky-Ari OASIS files (`OroboroSalienceEngine.cs`, `bridge_server.py`, etc.),
but this is a **separate, standalone demo** — it does not connect to
`bridge_server.py` or the WebXR Vision Pro room.

## Known limitations

- No WebXR/immersive session — desktop-style orbit view only.
- Minified/compiled output — not hand-editable the way the other plain
  HTML/JS files in this project are; changes would need to come from
  re-exporting the original React source, if available.

## Copyright / License
Copyright (c) 2026 Caitlyn Connor Randels. All rights reserved.

Viewing and interacting with the site at https://ccrandels.com/ is permitted. Copying, modifying, redistributing, or reusing the code, design, data, or concepts (including Oroboro, Orb logic, Unified System, and RMF) without written permission is prohibited.
