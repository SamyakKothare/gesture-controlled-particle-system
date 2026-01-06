# ✨ Gesture-Controlled 3D Particle System

A **real-time AI-powered 3D particle visualization** controlled using **hand gestures via webcam**.  
This project combines **Three.js**, **custom particle math**, and **MediaPipe hand tracking** to create an immersive interactive experience directly in the browser.

---

## ✨ Features

- 12,000+ real-time particles
- AI hand gesture recognition (MediaPipe)
- Gesture-based shape switching
- Dynamic particle morphing
- Real-time expansion & contraction
- Live color modulation via hand movement
- Smooth physics-based transitions
- GPU-accelerated rendering

---

## ✋ Gesture Controls

| Gesture | Action |
|------|-------|
| ✌️ Victory sign | Switch particle shape |
| 👌 Pinch | Expand / contract structure |
| ✊ Fist | Collapse particle core |
| Hand left/right | Rotate system |
| Hand up/down | Change particle color |
| No hand detected | Idle cinematic motion |

---

## 🧠 Shapes Implemented

- Sphere  
- Heart  
- Saturn (planet + rings)  
- Flower (rose curve)  
- Torus  

Particles smoothly morph between shapes using interpolation.

---

## 🧠 Technology Stack

- **Three.js** — Real-time 3D rendering
- **WebGL** — GPU-accelerated particles
- **MediaPipe Hands** — AI hand tracking
- **JavaScript Math** — Parametric geometry
- **HTML5** — Single-file deployment

---

## 🚀 How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/SamyakKothare/gesture-controlled-particle-system.git

2. Open index.html in Chrome / Edge

3. Allow camera access when prompted