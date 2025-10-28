# 🌌 Interactive 3D Galaxy Animation

A **real-time 3D galaxy simulation** built with **Three.js** and **custom GLSL shaders**, featuring dynamic planets, orbital systems, and theme switching.  
Experience a glowing, futuristic orrery (planetary system) that reacts to user input — complete with **resonance effects**, **light arcs**, and **bloom post-processing**.  

> 🎨 Built with WebGL, Three.js, and pure creativity.

---

## 🚀 Features

✨ **Interactive Controls**
- 🎛 Reset the camera view  
- ⏱ Adjust time acceleration (`1x`, `3x`, `0.5x`)  
- 🔥 Activate “Resonance Mode” for stunning visual bursts  
- 🌈 Switch between multiple dynamic themes (`Inferno`, `Veridian`, `Celestial`)  

🪐 **Dynamic 3D Orrery System**
- Realistic orbiting planets with trails  
- Procedural materials using **custom vertex & fragment shaders**  
- Smooth camera controls with **OrbitControls**  

💡 **Advanced Lighting & Effects**
- Directional, ambient, and point lights with dynamic color transitions  
- **Unreal Bloom Post-Processing** for cinematic glow  
- Animated **energy arcs** connecting celestial bodies  

🎇 **Immersive Starfield**
- Layered parallax galaxy background  
- Thousands of particles for depth and immersion  

---

## 🧩 Tech Stack

| Technology | Description |
|-------------|-------------|
| 🧱 **Three.js** | 3D rendering and scene management |
| 💡 **GLSL Shaders** | Custom vertex & fragment shaders for star, planet, and arc materials |
| 🎥 **OrbitControls** | Smooth user navigation |
| 🌟 **UnrealBloomPass** | Post-processing glow and bloom effects |
| ⚙️ **HTML / CSS / JS (ES Modules)** | Lightweight and framework-free |

---

## 🖥️ Live Demo

👉 **[Try the Live Demo](#)** *(Upload your project to GitHub Pages or Vercel and add the link here)*

To host via GitHub Pages:
1. Push your project to a GitHub repository.
2. Go to **Settings → Pages → Source → main branch**.
3. Visit `https://<username>.github.io/<repository-name>/`.

---

## 🧠 How It Works

1. The core 3D scene is initialized using `THREE.Scene()`, `THREE.Camera()`, and `THREE.WebGLRenderer()`.
2. Custom **shader materials** power the stars, planets, and arcs with animated noise patterns.
3. **Planetary orbits** are simulated using `Group` objects with unique orbital speeds.
4. The **Resonance Activation** temporarily amplifies light, energy, and orbit speed, creating a stunning pulse.
5. **Themes** dynamically recolor the entire system (lighting, planets, trails, and arcs).

---

## 🕹️ Controls Overview

| Button | Function |
|--------|-----------|
| 🔁 **Reset View** | Reset camera position |
| ⚡ **Activate Resonance** | Trigger energy pulse animation |
| ⏳ **Time: 1x / 3x / 0.5x** | Speed up or slow down the simulation |
| 🎨 **Theme: Inferno / Veridian / Celestial** | Switch galaxy color schemes |

---

## 🛠️ Installation & Setup

### 📦 Clone the Repository
```bash
git clone https://github.com/<your-username>/3d-galaxy-animation.git
cd 3d-galaxy-animation
