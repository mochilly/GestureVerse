<p align="right">
  <a href="./README_CN.md">简体中文</a>
</p>

# GestureVerse

Gesture-Interactive Particle Visual Universe

A collection of real-time gesture-interactive particle visual effects powered by Three.js and MediaPipe Hands.

---

## Projects

### [Hand Particle Universe](./hand-particle-universe/)

A particle formation control system with 6 switchable particle models and rich visual effects.

| Feature | Description |
|---------|-------------|
| 6 Particle Models | Nebula, Saturn, Flower, Firework, Galaxy, DNA |
| Gesture Control | Finger count triggers different text/effects |
| Hand Interaction | Open palm spread, close palm aggregate, rotate, zoom |
| Visual Effects | Firework explosion, 3D balloons, flower particles |
| Love Mode | 5 fingers open triggers full-screen "I ♥ U" effects |

### [Hand Gesture Effects](./hand-gesture-effects/)

5 full-screen particle scenes switched by finger count, with pinch-to-zoom interaction.

| Fingers | Scene | Effect |
|:---:|---------|---------|
| 1 | Vortex | Spiral particle flow |
| 2 | Aurora | Dual-layer wavy curtains |
| 3 | Tunnel | 3D depth flight |
| 4 | Constellation | Auto-connected network |
| 5 | Supernova | Explosive core expansion |

---

## Tech Stack

- [Three.js](https://threejs.org/) - 3D rendering engine
- [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html) - Hand tracking
- Custom GLSL Shaders
- Vanilla JavaScript

---

## Quick Start

1. Clone the repo

```bash
git clone https://github.com/your-username/GestureVerse.git
cd GestureVerse
```

2. Start a local server

```bash
python3 -m http.server 8080
```

3. Open in browser

```
http://localhost:8080/hand-particle-universe/
http://localhost:8080/hand-gesture-effects/
```

4. Allow camera access
5. Show your hand to interact

---

## Browser Support

| Browser | Min Version |
|:---:|:---:|
| Chrome | 90+ |
| Edge | 90+ |
| Safari | 16.4+ |
| Firefox | 110+ |

Requires WebGL 2.0 and WebRTC support.

---

## License

MIT License
