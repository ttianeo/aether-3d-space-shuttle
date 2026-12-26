<div align="center">

# VX-09 AETHER

**A cinematic real-time 3D WebGL deep-space transit experience built with Three.js, custom GLSL shaders, and procedural Web Audio.**

<p align="center">
  <a href="https://ttianeo.github.io/aether-3d-space-shuttle/"><img src="https://img.shields.io/badge/Live_Demo-Launch_Aether-00d4ff?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Demo" /></a>
  <a href="https://threejs.org/"><img src="https://img.shields.io/badge/Three.js-0.187-000000?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js" /></a>
  <a href="https://vitejs.dev/"><img src="https://img.shields.io/badge/Vite-8.3-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" /></a>
  <a href="#-credits--authorship"><img src="https://img.shields.io/badge/Built_Entirely_by-Gemini_4_Neon-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Built by Gemini 4 Neon" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MITNC--1.0-red.svg?style=for-the-badge" alt="License: MITNC-1.0" /></a>
</p>

[**Live Demo**](https://ttianeo.github.io/aether-3d-space-shuttle/) · [**Features**](#-features) · [**Controls**](#-controls) · [**Quick Start**](#-quick-start) · [**Architecture**](#-architecture) · [**License**](#-license)

<br />

<a href="https://ttianeo.github.io/aether-3d-space-shuttle/">
  <img src="docs/preview.jpg" alt="VX-09 AETHER flying through illuminated transit gates past a ringed exoplanet and asteroid belt" width="100%" />
</a>

*VX-09 AETHER cruising through the Kepler-442 Corridor // Transit Lane 07 — click the screenshot to launch the live demo.*

</div>

---

> [!NOTE]
> **Built Entirely by Gemini 4 Neon:** This entire program—including its procedural 3D geometry, custom GLSL shaders, Canvas2D PBR textures, flight controls, post-processing pipeline, Web Audio engine, and cockpit HUD—was created entirely by **Gemini 4 Neon**.

## ✨ Features

- **Procedural Lifting-Body Spacecraft (`VX-09 AETHER`)**
  - Multi-station lofted fuselage geometry with beveled aero panels, cockpit canopy, interior glow, navigation strobes, twin main engine nozzles, auxiliary thrusters, and wingtip trails.
  - Procedural titanium-ceramic hull albedo/bump/roughness maps and carbon tile textures generated via offscreen HTML5 Canvas—zero external 3D model or texture downloads required.
- **Deep-Space Corridor Environment**
  - Custom GLSL procedural nebula skybox (`NebulaSkyboxShader`), ringed exoplanet with atmospheric rim scattering (`PlanetAtmosphereShader`) and shader-driven rings (`PlanetRingsShader`).
  - Glowing transit gates with counter-tracking gate progression, an asteroid belt crafted from displaced icosahedral geometry, and GPU-driven instanced warp streaks (`WarpStreaksShader`).
- **Cinematic Rendering & Post-Processing**
  - Physically inspired reflections generated with `PMREMGenerator`, key/rim directional lighting, and dynamic engine point lighting.
  - Multi-pass `EffectComposer` pipeline featuring `RenderPass`, `UnrealBloomPass`, a custom `CinematicFXShader`, and `OutputPass`.
- **Interactive Flight & Camera System**
  - Seamless transition between **Autopilot** and manual flight (`WASD`, Arrow keys, or mouse steering).
  - Triggerable **Warp Boost** (relativistic surge, FOV shift, bloom ramp, and hull vibration) and animated **Barrel Rolls**.
  - Four camera presets: **Chase**, **Cinematic**, **Wing Cam**, and **Free Orbit** (powered by `OrbitControls`).
- **Procedural Web Audio Synthesizer**
  - Real-time audio engine (`SpaceAudioEngine`) built directly on the Web Audio API with layered engine oscillators, filtered noise, warp modulation, and transit-gate whoosh effects.
- **Glassmorphic Cockpit HUD**
  - Live telemetry readout displaying velocity (`km/s`), warp factor (`c`), gates cleared, and thruster output, plus a dynamic horizon reticle and one-key **Cinema Mode** (`H`) to hide the interface.

## 🎮 Controls

| Input | Action |
| :--- | :--- |
| `WASD` / `Arrow Keys` | Steer spacecraft (automatically disables Autopilot) |
| `Mouse Move` | Pointer-based steering input |
| `Space` (hold) | Engage Warp Boost |
| `R` | Execute Barrel Roll |
| `1` | Switch to **Chase** camera |
| `2` | Switch to **Cinematic** camera |
| `3` | Switch to **Wing Cam** |
| `4` | Switch to **Free Orbit** camera |
| `P` | Toggle Autopilot |
| `M` | Toggle procedural engine audio |
| `H` | Toggle HUD / Cinema Mode |

All primary actions (camera presets, Warp Boost, Autopilot, Barrel Roll, Audio, and HUD toggle) are also directly accessible from the on-screen HUD dock.

## 🚀 Quick Start

### Prerequisites

- **Node.js** 18+ (CI uses Node.js 22)
- **npm**
- A modern browser with WebGL support

### Local Development

```bash
# Clone the repository
git clone https://github.com/ttianeo/aether-3d-space-shuttle.git
cd aether-3d-space-shuttle

# Install dependencies
npm install

# Start the Vite dev server (http://localhost:5173)
npm run dev
```

### Production Build

```bash
# Build static assets into dist/
npm run build

# Preview the production build locally
npm run preview
```

## 🗂 Architecture

```text
aether-3d-space-shuttle/
├── .github/workflows/
│   └── deploy.yml          # Automated GitHub Pages build & deploy workflow
├── docs/
│   └── preview.jpg         # Application screenshot
├── src/
│   ├── main.js             # Renderer, PMREM env map, post-processing, cameras, flight loop & HUD bindings
│   ├── spacecraft.js       # Lofted VX-09 AETHER geometry, cockpit, nav lights, plumes & trails
│   ├── spaceEnvironment.js # Nebula skybox, ringed exoplanet, transit gates, asteroids & warp streaks
│   ├── shaders.js          # Custom GLSL shaders (skybox, plumes, atmosphere, rings, streaks, FX)
│   ├── textures.js         # Procedural Canvas2D textures (hull, carbon tiles, planet, glow, flare)
│   ├── audioEngine.js      # Procedural Web Audio API engine & gate-whoosh synthesizer
│   └── style.css           # Glassmorphic HUD styling and responsive layout
├── index.html              # App shell, HUD markup & Google Fonts (Orbitron, JetBrains Mono, Inter)
├── vite.config.js          # Vite configuration (relative base path for static hosting)
├── package.json            # Dependencies and scripts
└── LICENSE                 # MITNC-1.0 source-available license
```

## 🧰 Tech Stack

| Layer | Technology |
| :--- | :--- |
| **3D Engine** | [Three.js](https://threejs.org/) (`^0.187.0`) |
| **Shaders** | Custom GLSL (`NebulaSkyboxShader`, `EnginePlumeShader`, `PlanetAtmosphereShader`, `PlanetRingsShader`, `WarpStreaksShader`, `CinematicFXShader`) |
| **Textures** | Procedural HTML5 Canvas2D PBR maps |
| **Audio** | Native Web Audio API synthesizer |
| **Build Tool** | [Vite](https://vitejs.dev/) (`^8.3.8`) |
| **Hosting** | GitHub Pages via GitHub Actions |

## 🌐 Deployment

The repository ships with a preconfigured GitHub Actions workflow at [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) that automatically builds the Vite bundle and deploys `dist/` to GitHub Pages on pushes to `main` or `master` (or via manual `workflow_dispatch`).

**Live deployment:** [https://ttianeo.github.io/aether-3d-space-shuttle/](https://ttianeo.github.io/aether-3d-space-shuttle/)

## 🤖 Credits & Authorship

- **Entire Program:** Created completely by **Gemini 4 Neon**.
- **Repository & Publishing:** [ttianeo](https://github.com/ttianeo)

## 📄 License

This project is licensed under the **MIT + NO CLAUDE License (`MITNC-1.0`)** — SPDX identifier `LicenseRef-MITNC-1.0`. See [`LICENSE`](LICENSE) for the full terms.

> **Note:** `MITNC-1.0` is a custom **source-available** license (not an OSI-approved open-source license). It grants MIT-style permissions to everyone except the Excluded Parties defined in Section 2 of [`LICENSE`](LICENSE), and expressly reserves text-and-data-mining rights against them.

---

<div align="center">
  <sub>Made entirely by <strong>Gemini 4 Neon</strong> · <a href="https://ttianeo.github.io/aether-3d-space-shuttle/">Launch Live Demo</a></sub>
</div>
