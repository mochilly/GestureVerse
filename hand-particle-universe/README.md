# Hand Particle Universe

实时手势交互粒子视觉系统 | Real-time Gesture-Interactive Particle Visual System

基于 Three.js + MediaPipe Hands 构建的实时手势交互粒子视觉系统。
A real-time gesture-interactive particle visual system powered by Three.js and MediaPipe Hands.

---

## 概述 | Overview

单文件 Web 应用，将摄像头手势追踪与高性能 3D 粒子引擎结合。通过自然手势控制粒子形态、触发视觉特效，并与 6 种粒子模型实时交互。

A single-file web application combining webcam hand tracking with a high-performance 3D particle engine. Control particle formations, trigger visual effects, and interact with 6 different particle models using natural hand gestures.

---

## 粒子模型 | Particle Models

| 模型 Model | 描述 Description |
|------------|-----------------|
| Nebula 星云 | 螺旋臂云团形态 / Spiral arm cloud formation |
| Saturn 土星 | 星体 + 环形系统 / Planet body with ring system |
| Flower 花朵 | 六瓣花结构 / 6-petal bloom structure |
| Firework 烟花 | 多点爆炸图案 / Multi-burst explosion pattern |
| Galaxy 银河 | 四臂螺旋 + 密集核心 / 4-arm spiral with dense core |
| DNA 双螺旋 | 双链螺旋结构 / Double helix strand |

---

## 手势控制 | Gesture Control

| 手势 Gesture | 动作 Action |
|--------------|------------|
| 1 根手指 1 finger | 显示粒子数字 "1" / Display particle text "1" |
| 2 根手指 2 fingers | 显示粒子数字 "2" / Display particle text "2" |
| 3 根手指 3 fingers | 显示粒子数字 "3" / Display particle text "3" |
| 4 根手指 4 fingers | 显示粒子文字 "LOVE" / Display particle text "LOVE" |
| 5 根手指张开 5 fingers open | 触发告白模式：I ♥ U + 烟花 + 气球 + 鲜花 / Trigger love mode: I ♥ U + fireworks + balloons + flowers |
| 握拳 Fist | 清除所有特效，返回待机 / Clear all effects, return to idle |

---

## 手部交互 | Hand Interaction

| 交互 Interaction | 效果 Effect |
|-----------------|------------|
| 手掌张开 Open palm | 粒子向外扩散 / Particles spread outward |
| 手掌收拢 Close palm | 粒子聚合 / Particles aggregate |
| 手左右移动 Move hand | 旋转粒子模型 / Rotate particle model |
| 手靠近/远离镜头 Hand near/far | 模型放大/缩小 / Zoom in/out |

---

## 视觉特效 | Visual Effects

- HDR 风格辉光 Bloom（UnrealBloomPass）
- 动态 HSL 颜色循环 / Dynamic HSL color cycling
- 12,000 个深空背景粒子 / 12,000 deep space background particles
- 弹簧阻尼粒子文字动画 / Spring-damped particle text animation
- 烟花爆炸系统 / Firework explosion system
- 3D 气球漂浮系统 / 3D balloon floating system
- 3D 鲜花粒子系统 / 3D flower particle system

---

## UI 控制 | UI Controls

| 控件 Control | 位置 Position |
|-------------|--------------|
| 颜色选择器 Color picker | 顶部 / Top |
| 粒子数量滑块 Particle count slider | 顶部 / Top（1,000 – 50,000） |
| 模型选择菜单 Model selection menu | 右侧 / Right |
| 可拖拽摄像头窗口 Draggable camera preview | 左下 / Bottom-left |
| 全屏按钮 Fullscreen toggle | 右下 / Bottom-right |

---

## 技术栈 | Tech Stack

- Three.js（ES modules via esm.sh）
- EffectComposer + UnrealBloomPass
- MediaPipe Hands（tasks-vision）
- 自定义 GLSL 着色器 / Custom GLSL shaders
- 原生 JavaScript（无框架）/ Vanilla JavaScript (no frameworks)

---

## 使用方法 | Usage

1. 在现代浏览器中打开 `index.html`（推荐 Chrome）/ Open `index.html` in a modern browser (Chrome recommended)
2. 允许摄像头访问权限 / Allow camera access when prompted
3. 将手掌对准摄像头 / Show your hand to the camera
4. 使用手势与粒子系统交互 / Use gestures to interact with the particle system

本地启动 | Serve locally:

```bash
python3 -m http.server 8080
# 浏览器打开 Open http://localhost:8080
```

---

## 浏览器兼容 | Browser Support

| 浏览器 Browser | 最低版本 Minimum Version |
|---------------|------------------------|
| Chrome | 90+ |
| Edge | 90+ |
| Safari | 16.4+ |
| Firefox | 110+ |

需要 WebGL 2.0 和 WebRTC 支持。
Requires WebGL 2.0 and WebRTC support.
