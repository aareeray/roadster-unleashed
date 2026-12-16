# Roadster — Unleashed

**Roadster — Unleashed** is a fan-made interactive 3D driving & thruster-stunt playground built with Three.js, featuring a cold-gas thruster physics system, suction fans, stunt flips, camera switching, and a standalone **3D Viewer** (`viewer.html`).

---

## Screenshots

### Main Playground (`ROADSTER UNLEASHED`)
![Roadster Unleashed Home](screenshots/roadster-unleashed-home.png)

### 3D Viewer (`viewer.html`)
![Roadster 3D Viewer](screenshots/roadster-3d-viewer.png)

---

## Key Features & Controls

- **Specs:** `0–60 <0.9 s` · `V-MAX 230 mph` · `THRUSTERS 10 × cold gas` · `SUCTION multi-mode fans`
- **Driving & Stunt Controls:**
  - `W A S D` — Drive / Steer
  - `SPACE` — Thrusters up (jump & hover)
  - `SHIFT` — Rear thrust boost
  - `A / D` (in air) — Kickflip
  - `W / S` (in air) — Front / Back flip
  - `Q` — Drift
  - `C` — Switch Camera
  - `T` — Teleport
- **3D Viewer (`viewer.html`):** Dedicated model inspection view.

---

## Project Structure

```text
roadster-unleashed/
├── index.html          # Main 3D playground & HUD
├── viewer.html         # Standalone 3D model viewer
├── assets/             # Three.js bundles, shaders & styles
├── favicon.svg         # Site icon
├── og.jpg              # Social preview image
├── server.py           # Python local HTTP server (optional port arg)
├── start.bat           # Windows quick launcher
└── screenshots/        # Desktop (1440x900) screenshots
```

---

## Run Locally

### Prerequisites
- **Python 3.8+**
- A WebGL-enabled browser

### Start the Server
```bash
python server.py 3230
```
*(Or omit the port argument to default to `http://localhost:3000`.)*

Then open **[http://localhost:3230](http://localhost:3230)** in your browser.
