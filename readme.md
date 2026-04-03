# 🌙 Simple Parallax Scrolling Effect

<p align="center">
  <img src="assets/images/project-demo.gif" alt="Project Demo" width="600" style="border-radius: 15px; box-shadow: 0 10px 30px rgba(0,0,0,0.5);">
</p>

---

### 🌟 Overview
Welcome to the **Simple Parallax Scrolling Effect** project! This project demonstrates a beautiful, cinematic nighttime scene where various layers (moon, mountains, road, and text) move at different speeds as the user scrolls. It creates an immersive 3D feeling using pure CSS and Vanilla JavaScript.

[📺 Watch Live Demo](https://juniordevelopper.github.io/Simple-Parallax-Scrolling-Effect/)

---

### 🎨 Visual Preview


| 🖼️ Default View | 🌀 Scrolled View |
| :---: | :---: |
| <img src="assets/images/initial-view.jpg" width="350" alt="Default State"> | <img src="assets/images/scrolled-view.jpg" width="350" alt="Scrolled State"> |
| *Initial scene at the top* | *Elements shifting during scroll* |

---

### 🚀 Key Features
- ✨ **Multi-Layered Depth:** 4 different image layers moving at independent speeds for a realistic Parallax effect.
- 🎨 **Creative Blending:** Uses `mix-blend-mode: color` to unify all images into a professional nighttime blue theme.
- 📜 **Smooth JS Interaction:** Listens to `window.scrollY` to dynamically update element positions in real-time.
- 🌫️ **Gradient Transitions:** Uses CSS pseudo-elements (`:before`) to create a smooth fade-to-bottom transition.

---

### 🛠️ How it Works
The scroll position (`window.scrollY`) is captured and multiplied by different factors to move each element:
- **Moon:** Moves horizontally to the left.
- **Text:** Moves downwards faster than the background.
- **Mountains & Road:** Move subtly to maintain perspective.

---

### 📂 File Structure
```bash
├── index.html   # Layered structure (bg, moon, mountain, road, text)
├── main.css     # Layer positioning and blending modes
├── main.js      # Scroll event logic and speed calculation
└── assets/images/      # Project images and demo GIF
