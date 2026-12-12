<div align="center">

# Jelly Slime 3D Kit

**Low-poly stylized translucent 3D Jelly Slime character & modular accessory pack** — built for **WebGL, mobile, Unity, Godot, Unreal, and Three.js**, featuring **9 top-down readable classes** assembled from a single closed-manifold droplet body and 7 lightweight arcane/crystal accessories.

[English](README.md) · [中文文档](README-zh.md)

[![Live 3D Showroom](https://img.shields.io/badge/Live%203D%20Showroom-GitHub%20Pages-2563eb?style=flat-square)](https://wenzhiteo.github.io/jelly-slime-3d-kit/)
[![Download ZIP](https://img.shields.io/badge/Release-v1.0.0%20(.zip)-1a1d23?style=flat-square)](https://github.com/wenzhiTeo/jelly-slime-3d-kit/releases/latest)
[![3D Assets License](https://img.shields.io/badge/3D%20Assets-CC0%201.0-15803d?style=flat-square)](LICENSE)
[![Scripts License](https://img.shields.io/badge/Scripts-MIT-2563eb?style=flat-square)](LICENSE)

</div>

> [!NOTE]
> Originally created for the top-down defense game ***Maze Interceptor***. All 3D meshes (`.glb`, `.fbx`, `.blend`), textures (`.png`), and preview renders are dedicated to the public domain under **CC0 1.0** — free for commercial and personal projects worldwide with no attribution required.

![All 9 Jelly Slime Classes — 3/4 Game Camera Lineup](previews/preview_all_9_3d_lineup.png)
![All 9 Jelly Slime Classes — 90° Top-Down Silhouette Readability](previews/preview_all_9_3d_topdown.png)

---

## Highlights

- **Interactive 360° Web Showroom**: Preview all 9 classes in real time, switch between `3/4 Game View` and `90° Top-Down`, test eye expressions, toggle the swallowed belly gem or shatterable tank crystal armor, and download individual files at **[wenzhiteo.github.io/jelly-slime-3d-kit](https://wenzhiteo.github.io/jelly-slime-3d-kit/)**.
- **Ultra-Compact Modular Architecture**:
  - **1 Universal Watertight Manifold Body** (`slime_base`, **1,216 body triangles** / `1,544 total`, height `0.750 m`, bottom-center pivot `(0, 0, 0)`) shared across all 9 classes (`~60 KB` per `.glb`).
  - **7 Modular Arcane & Crystal Accessories** (**108 – 392 triangles each**, strictly `≤ 500 tris`), `Y-up`, `1 unit = 1 meter`, paired with **512×512 PNG textures with zero baked directional lighting**.
- **90° Top-Down & 3/4 Dual-Angle Readability**: Every class reads instantly from dead-on `90°` overhead by silhouette alone — fanned aero-wings, dual-track Saturn star-ring, `140°` front barrier, orbiting binary twin + comet arc, square chamfered crystal-ice cube, floating energy banner, and sovereign gold crown.
- **Built-in Eye Expression BlendShapes**: Separate `Slime_Eye_L` and `Slime_Eye_R` meshes ship with 3 morph targets preserved in both `.fbx` and `.glb`:
  - `EyeFierce` — determined or boss brow slant
  - `EyeAlert` — wide startled detection eyes
  - `EyeHappy` — cheerful squinted pounce/charge eyes
- **Mouthless "Pounce & Engulf" Jelly Design**: Translucent `Cull Back` dome reveals an inner glowing `Slime_Core` and allows swallowed gems, coins, or pickups to float visibly inside the slime's belly.

---

## Character Classes

| # | Class | Pre-Assembled `.glb` | Scale | Modular Accessory | Accessory Tris | Visual & Gameplay Hook |
|---|---|---|---|---|---:|---|
| 01 | **Thief** | `models/glb/characters/01_thief.glb` | `0.96x` | *(Unadorned `slime_base`)* | — | Standard emerald mint-green droplet |
| 02 | **Sprinter** | `models/glb/characters/02_sprinter.glb` | `0.88x` | `acc_wings` | **360** | Neon lime + `54°` silver-ring wind crystals & fanned 3-feather blades |
| 03 | **Blinker** | `models/glb/characters/03_blinker.glb` | `0.90x` | `acc_blink_ring` | **296** | High-transparency ice-cyan (`α=0.55`) + tilted dual-track star-ring |
| 04 | **Shield** | `models/glb/characters/04_shield.glb` | `1.05x` | `acc_magic_shield` | **296** | Cerulean blue + floating crown crystal & clear-center `140°` front barrier |
| 05 | **Splitter** | `models/glb/characters/05_splitter.glb` | `1.00x` | `acc_mini_satellite` | **392** | Cobalt mother slime + orbiting baby-blue twin droplet & cyan comet arc |
| 06 | **Tank** | `models/glb/characters/06_tank.glb` | `1.16x` | `acc_crystal_cube` | **108** | Sunset-tangerine slime encased in shatterable `45°` crystal-ice cube armor |
| 07 | **Commander** | `models/glb/characters/07_commander.glb` | `1.15x` | `acc_flag` | **292** | Bubblegum pink + floating gold star-halo & translucent energy banner |
| 08 | **Boss** | `models/glb/characters/08_boss.glb` | `1.56x` | `acc_crown` | **390** | Royal amethyst purple + sovereign halo, 6-point gold crown & 8-cut cyan diamond |
| 09 | **Mini** | `models/glb/characters/09_mini.glb` | `0.56x` | *(Unadorned `slime_base`)* | — | Miniature pastel baby-blue droplet |

![7 Modular Accessories QA Sheet](previews/preview_accessories_qa.png)
![Mouthless Pounce & Engulf Sequence](previews/preview_pounce_engulf_demo.png)

---

## Repository Structure

```text
jelly-slime-3d-kit/
├── index.html                      # Interactive 3D web showroom (Three.js)
├── models/
│   ├── glb/
│   │   ├── characters/             # 01_thief.glb .. 09_mini.glb (pre-assembled & pre-tinted)
│   │   └── modular/                # slime_base.glb + 7 acc_*.glb (modular building blocks)
│   ├── fbx/                        # slime_base.fbx + 7 acc_*.fbx + 8 unlit 512x512 tex_*.png
│   └── blend/                      # Editable Blender 5.x source files (.blend)
├── previews/                       # Lineup, 90° top-down, 7-accessory QA & engulf demo sheets
├── scripts/                        # Procedural Python + Blender bpy generator scripts (MIT)
├── README.md                       # English documentation
├── README-zh.md                    # Chinese documentation
└── LICENSE                         # CC0 1.0 (3D Assets) + MIT (Scripts)
```

---

## Quick Start

### Godot 4 / Three.js / Web / Blender
Drop any file from `models/glb/characters/*.glb` directly into your scene. Translucent candy gradients, backface culling, inner cores, mounted accessories, and `EyeFierce` / `EyeAlert` / `EyeHappy` morph targets work out of the box.

### Unity (URP / Built-in) / Unreal Engine
Import `models/fbx/slime_base.fbx` and `acc_*.fbx` alongside the `512×512` `tex_*.png` textures in `models/fbx/`. Mount accessories to the slime root using these local `(X, Y, Z)` offsets (meters, `Y-up`):

| Accessory | Local Offset `(X, Y, Z)` | Recommended Runtime Motion |
|---|---|---|
| `acc_wings` | `(0, 0.43, 0)` | Gentle scale/pitch flutter on `Y` |
| `acc_blink_ring` | `(0, 0.33, 0)` | Continuous spin around `+Y` |
| `acc_magic_shield` | `(0, 0.72, 0)` | Fade barrier during pounce/steal |
| `acc_mini_satellite` | `(0, 0.00, 0)` | Continuous orbit around `+Y` |
| `acc_crystal_cube` | `(0, 0.00, 0)` | Shatter & hide when armor breaks |
| `acc_flag` | `(0, 0.73, 0)` | Subtle breeze sway around `Y` |
| `acc_crown` | `(0, 0.71, 0)` | Slow hover bob along `+Y` |

### Rebuild From Procedural Source (Optional)
Requires Python 3 (`Pillow`, `numpy`) and Blender 5.x:

```bash
python3 scripts/gen_textures.py
python3 scripts/gen_slime_face_tex.py
blender -b -P scripts/build_accessories.py
blender -b -P scripts/build_slimes.py
```

---

## License

- **3D Models, `.blend` Files, Textures & Preview Renders** (`models/`, `previews/`): **[CC0 1.0 Universal (Public Domain)](LICENSE)**
- **Procedural Generator Scripts & Web Showroom** (`scripts/`, `index.html`): **[MIT License](LICENSE)**
