<p align="right">
  <a href="./README.md">English</a>
</p>

# GestureVerse

手势交互粒子视觉宇宙

基于 Three.js + MediaPipe Hands 的实时手势交互粒子视觉特效合集。

---

## 项目

### [Hand Particle Universe](./hand-particle-universe/)

粒子形态控制系统，支持 6 种粒子模型切换与丰富的视觉特效。

| 特性 | 描述 |
|------|------|
| 6 种粒子模型 | 星云、土星、花朵、烟花、银河、DNA |
| 手势控制 | 手指数量触发不同文字/特效 |
| 手部交互 | 张掌扩散、收掌聚合、旋转、缩放 |
| 视觉特效 | 烟花爆炸、3D 气球、鲜花粒子 |
| 爱心模式 | 5 指张开触发 "I ♥ U" 全屏特效 |

### [Hand Gesture Effects](./hand-gesture-effects/)

5 种全屏粒子场景，通过手指数量切换，支持缩放交互。

| 手指 | 场景 | 效果 |
|:---:|---------|---------|
| 1 | Vortex 漩涡 | 螺旋粒子流 |
| 2 | Aurora 极光 | 双层波浪帘幕 |
| 3 | Tunnel 隧道 | 3D 纵深飞行 |
| 4 | Constellation 星座 | 自动连线网络 |
| 5 | Supernova 超新星 | 中心爆炸扩散 |

---

## 技术栈

- [Three.js](https://threejs.org/) - 3D 渲染引擎
- [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html) - 手势追踪
- 自定义 GLSL 着色器
- 原生 JavaScript，无框架依赖

---

## 快速开始

1. 克隆仓库

```bash
git clone https://github.com/your-username/GestureVerse.git
cd GestureVerse
```

2. 启动本地服务器

```bash
python3 -m http.server 8080
```

3. 打开浏览器

```
http://localhost:8080/hand-particle-universe/
http://localhost:8080/hand-gesture-effects/
```

4. 允许摄像头权限
5. 伸出手掌开始交互

---

## 浏览器兼容

| 浏览器 | 最低版本 |
|:---:|:---:|
| Chrome | 90+ |
| Edge | 90+ |
| Safari | 16.4+ |
| Firefox | 110+ |

需要 WebGL 2.0 和 WebRTC 支持。

---

## 许可

MIT License
