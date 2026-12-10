# Jelly Slime 3D Kit — Low-Poly Arcane & Crystal Slimes (`CC0 1.0`)

[![License: CC0-1.0](https://img.shields.io/badge/3D_Assets-CC0_1.0_Public_Domain-10b981)](LICENSE)
[![Code License: MIT](https://img.shields.io/badge/Scripts-MIT-2563eb)](LICENSE)
[![Live 3D Preview](https://img.shields.io/badge/Interactive_3D_Showroom-GitHub_Pages-2563eb)](https://wenzhiteo.github.io/jelly-slime-3d-kit/)

A lightweight, WebGL- & mobile-ready **stylized translucent 3D Jelly Slime character & modular accessory pack** originally created for the top-down defense game ***Maze Interceptor（迷宫拦截者）***.

- **🌐 Online 360° Interactive 3D Showroom**: **[https://wenzhiteo.github.io/jelly-slime-3d-kit/](https://wenzhiteo.github.io/jelly-slime-3d-kit/)**
- **📦 One-Click Full Pack Download (`.zip`)**: **[Latest GitHub Release](https://github.com/wenzhiTeo/jelly-slime-3d-kit/releases/latest)**
- **⚖️ License**: **CC0 1.0 Public Domain** for all 3D models (`.glb`, `.fbx`, `.blend`), textures (`.png`), and renders — free for commercial & personal use worldwide, no attribution required! (**MIT** for Python/Blender generator scripts.)

![All 9 Jelly Slime Classes — 3/4 Game Camera Lineup](previews/preview_all_9_3d_lineup.png)
![All 9 Jelly Slime Classes — 90° Top-Down Silhouette Readability](previews/preview_all_9_3d_topdown.png)

---

## ✨ Highlights / 核心特性

- **1 Universal Watertight Manifold Body + 7 Modular Arcane/Crystal Accessories = 9 Distinct Classes**
  - All 9 classes share a single closed-manifold droplet body (`slime_base`, **1,216 body tris** / `H = 0.750 m`, bottom-center pivot `(0,0,0)`), keeping WebGL & mobile bundle sizes tiny (`~60 KB` per `.glb`).
  - Every accessory is **108 – 392 triangles** (strictly `≤ 500 tris`), `Y-up`, `1 unit = 1 meter`, paired with **512×512 PNG textures with zero baked directional lighting**.
- **90° Top-Down & 3/4 Dual-Angle Readability**
  - Designed for top-down action/defense/roguelike games: every class reads instantly from dead-on `90°` overhead by silhouette alone (fanned aero-wings, dual-track Saturn star-ring, 140° front barrier, orbiting binary twin + comet arc, square chamfered crystal-ice cube, floating energy banner, and sovereign gold crown).
- **Built-in Eye Expression BlendShapes (`Shape Keys`)**
  - Separate `Slime_Eye_L` & `Slime_Eye_R` meshes include 3 morph targets preserved in both `.fbx` and `.glb`:
    - `EyeFierce`: Angled determined/boss brow tilt
    - `EyeAlert`: Wide startled `"!"` detection eyes
    - `EyeHappy`: Cheerful squinted pounce/charge eyes
- **Mouthless "Pounce & Engulf" Jelly Design**
  - Translucent `Cull Back` dome reveals an inner glowing `Slime_Core` — and lets swallowed gems, coins, or items float visibly inside the slime's belly!

---

## 🧩 All 9 Character Classes / 九大兵种一览

| # | Class | Ready-to-Use `.glb` | Scale | Modular Accessory (`.fbx` / `.glb`) | Accessory Tris | Design & Gameplay Hook |
|---|---|---|---|---|---:|---|
| 01 | **Thief（普通盗贼）** | `models/glb/characters/01_thief.glb` | `0.96x` | *(Unadorned `slime_base`)* | — | Emerald mint-green standard droplet |
| 02 | **Sprinter（飞毛腿）** | `models/glb/characters/02_sprinter.glb` | `0.88x` | `acc_wings` | **360** | Neon lime + `54°` silver-ring wind crystals & fanned 3-feather blades |
| 03 | **Blinker（闪现贼）** | `models/glb/characters/03_blinker.glb` | `0.90x` | `acc_blink_ring` | **296** | High-transparency ice-cyan (`α=0.55`) + tilted dual-track star-ring |
| 04 | **Shield（盾卫）** | `models/glb/characters/04_shield.glb` | `1.05x` | `acc_magic_shield` | **296** | Cerulean blue + top crystal & clear-center `140°` front arcane barrier |
| 05 | **Splitter（分裂贼）** | `models/glb/characters/05_splitter.glb` | `1.00x` | `acc_mini_satellite` | **392** | Cobalt mother slime + orbiting baby-blue twin droplet & cyan comet arc |
| 06 | **Tank（重甲）** | `models/glb/characters/06_tank.glb` | `1.16x` | `acc_crystal_cube` | **108** | Sunset-tangerine slime encased in shatterable `45°` crystal-ice cube armor |
| 07 | **Commander（指挥官）** | `models/glb/characters/07_commander.glb` | `1.15x` | `acc_flag` | **292** | Bubblegum pink + floating gold star-halo & translucent energy banner |
| 08 | **Boss（头目）** | `models/glb/characters/08_boss.glb` | `1.56x` | `acc_crown` | **390** | Royal abyssal amethyst purple + sovereign halo, 6-point gold crown & 8-cut cyan diamond |
| 09 | **Mini（小贼）** | `models/glb/characters/09_mini.glb` | `0.56x` | *(Unadorned `slime_base`)* | — | Adorable miniature pastel baby-blue droplet |

---

## 📂 Repository Structure / 目录结构

```text
jelly-slime-3d-kit/
├── index.html                      # GitHub Pages interactive 3D showroom (Three.js)
├── models/
│   ├── glb/
│   │   ├── characters/             # 01_thief.glb .. 09_mini.glb (pre-assembled & pre-tinted!)
│   │   └── modular/                # slime_base.glb + 7 acc_*.glb (modular building blocks)
│   ├── fbx/                        # slime_base.fbx + 7 acc_*.fbx + 8 unlit 512x512 tex_*.png
│   └── blend/                      # Editable Blender 5.x source files (.blend)
├── previews/                       # Lineup, 90° top-down, 7-accessory QA & engulf demo sheets
├── scripts/                        # Procedural Python + Blender bpy generator scripts (MIT)
└── LICENSE                         # CC0 1.0 (Assets) + MIT (Scripts)
```

![7 Modular Accessories QA Sheet](previews/preview_accessories_qa.png)
![Universal Closed-Manifold Body & Pounce-Engulf Demo](previews/preview_pounce_engulf_demo.png)

---

## 🛠️ Quick Usage / 快速接入指南

- **Godot 4 / Three.js / Web / Blender**: Drop any file from `models/glb/characters/*.glb` directly into your scene — materials, candy gradients, transparency, culling, accessories, and eye morph targets (`EyeFierce`, `EyeAlert`, `EyeHappy`) work out of the box.
- **Unity (URP / Built-in) / Unreal**: Import `models/fbx/slime_base.fbx` + `acc_*.fbx` alongside the `tex_*.png` textures in `models/fbx/`. Mount accessories to the slime root using these local `(X, Y, Z)` offsets (meters, `Y-up`):
  - `acc_wings`: `(0, 0.43, 0)`
  - `acc_blink_ring`: `(0, 0.33, 0)` *(spin around `+Y`)*
  - `acc_magic_shield`: `(0, 0.72, 0)`
  - `acc_mini_satellite`: `(0, 0.00, 0)` *(orbit around `+Y`)*
  - `acc_crystal_cube`: `(0, 0.00, 0)` *(hide/shatter when armor breaks!)*
  - `acc_flag`: `(0, 0.73, 0)`
  - `acc_crown`: `(0, 0.71, 0)`
- **Rebuild from Source (Optional)**:
  ```bash
  python3 scripts/gen_textures.py
  python3 scripts/gen_slime_face_tex.py
  blender -b -P scripts/build_accessories.py
  blender -b -P scripts/build_slimes.py
  ```
