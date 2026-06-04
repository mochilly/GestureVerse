# Hand Gesture Effects

手势驱动粒子视觉特效系统 | Gesture-Driven Particle Visual Effects

通过手势控制 5 种独立的全屏粒子视觉场景，支持拇指食指缩放交互。
Control 5 distinct full-screen particle visual scenes with hand gestures. Pinch-to-zoom with thumb and index finger.

---

## 五种场景 | Five Scenes

| 手指 Fingers | 场景 Scene | 视觉描述 Description |
|:---:|---------|---------|
| 1 | Vortex 漩涡 | 粒子螺旋流，从中心向外扩散，如星系吸积盘 / Spiral particle flow expanding from center, like a galactic accretion disk |
| 2 | Aurora 极光 | 双层波浪粒子帘幕，蓝绿紫渐变飘动 / Dual-layer wavy particle curtains flowing in blue-green-purple gradients |
| 3 | Tunnel 隧道 | 3D 粒子隧道，强烈纵深飞行感 / 3D particle tunnel with intense depth and flying sensation |
| 4 | Constellation 星座 | 粒子自动连线形成网络，脉冲光流传递 / Particles auto-connect into networks with traveling pulse lights |
| 5 | Supernova 超新星 | 中心爆炸扩散，内核高亮，循环爆发 / Explosive expansion from core with bright center, looping bursts |

---

## 缩放交互 | Pinch-to-Zoom

- 拇指与食指**捏合** → 画面缩小（0.3x）/ Pinch thumb & index → Zoom out
- 拇指与食指**张开** → 画面放大（3.0x）/ Spread thumb & index → Zoom in
- 底部显示缩放指示条 / Zoom indicator bar shown at bottom

---

## 技术栈 | Tech Stack

- Three.js（ES modules via esm.sh）
- EffectComposer + UnrealBloomPass
- MediaPipe Hands（tasks-vision）
- 自定义 GLSL 着色器 / Custom GLSL shaders
- 原生 JavaScript / Vanilla JavaScript

---

## 使用方法 | Usage

1. 在浏览器中打开 `index.html`（推荐 Chrome）/ Open `index.html` in browser (Chrome recommended)
2. 允许摄像头权限 / Allow camera access
3. 伸出 1～5 根手指切换场景 / Show 1–5 fingers to switch scenes
4. 捏合/张开拇指食指控制缩放 / Pinch/spread to zoom

本地启动 | Serve locally:

```bash
python3 -m http.server 8080
# 浏览器打开 Open http://localhost:8080
```

---

## 浏览器兼容 | Browser Support

| 浏览器 Browser | 最低版本 Version |
|:---:|:---:|
| Chrome | 90+ |
| Edge | 90+ |
| Safari | 16.4+ |
| Firefox | 110+ |

需要 WebGL 2.0 和 WebRTC。
Requires WebGL 2.0 and WebRTC.
