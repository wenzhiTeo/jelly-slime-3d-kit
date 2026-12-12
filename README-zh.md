<div align="center">

# Jelly Slime 3D Kit

**轻量级卡通半透明果冻史莱姆 3D 角色与模块化配件开源资产包** —— 专为 **WebGL、移动端、Unity、Godot、Unreal 与 Three.js** 打造，基于 **1 款通用封闭流形水滴本体 + 7 件低面数高透棱晶/悬浮流光配件** 组合出 **9 大俯视高辨识度兵种**。

[English](README.md) · [中文文档](README-zh.md)

[![Live 3D Showroom](https://img.shields.io/badge/在线%203D%20展厅-GitHub%20Pages-2563eb?style=flat-square)](https://wenzhiteo.github.io/jelly-slime-3d-kit/)
[![Download ZIP](https://img.shields.io/badge/发行包下载-v1.0.0%20(.zip)-1a1d23?style=flat-square)](https://github.com/wenzhiTeo/jelly-slime-3d-kit/releases/latest)
[![3D Assets License](https://img.shields.io/badge/3D%20资产协议-CC0%201.0-15803d?style=flat-square)](LICENSE)
[![Scripts License](https://img.shields.io/badge/脚本协议-MIT-2563eb?style=flat-square)](LICENSE)

</div>

> [!NOTE]
> 本资产包最初为俯视角波次拦截游戏《迷宫拦截者》（*Maze Interceptor*）原创制作。所有 3D 模型（`.glb`、`.fbx`、`.blend`）、贴图（`.png`）与渲染图均以 **CC0 1.0 公有领域协议** 释出 —— 全球商业与个人项目均可免费使用，无需强制署名。

![全 9 兵种 3/4 游戏视角总览](previews/preview_all_9_3d_lineup.png)
![全 9 兵种 90° 正上方俯视辨识度总览](previews/preview_all_9_3d_topdown.png)

---

## 核心特性

- **在线 360° 交互式 3D 展厅**：访问 **[wenzhiteo.github.io/jelly-slime-3d-kit](https://wenzhiteo.github.io/jelly-slime-3d-kit/)** 即可在手机或电脑浏览器中 360° 旋转检视全部 9 兵种，支持一键切换 `3/4 游戏视角` 与 `90° 正俯视`、实时测试眼神 `BlendShape`、演示肚内藏宝石与重甲破甲前后对比，以及按需下载单个模型文件。
- **极致精简的模块化网格架构**：
  - **1 款通用全封闭流形水滴本体**（`slime_base`，**1,216 身体三角面** / 总计 1,544 面，高度 `0.750 m`，原点位于底部中心 `(0, 0, 0)`），9 大兵种 100% 共用，单个 `.glb` 仅约 `60 KB`。
  - **7 件模块化棱晶与悬浮流光配件**（每件仅 **108 – 392 三角面**，严格 `≤ 500 面`），`Y` 轴朝上、`1 单位 = 1 米`，配 **512×512 无烘焙方向光影贴图**。
- **90° 正俯视与 3/4 双视角高辨识度**：专为俯视角动作、塔防与肉鸽游戏设计，仅靠头顶或周身轮廓即可在 `90°` 正上方一眼区分兵种（舒展三羽宽翼、倾斜双轨星环、`140°` 前置弧盾、公转迷你伴星+彗尾、唯一方形倒角封冻冰晶块、悬浮能量战旗、主宰金冠与八角青钻）。
- **内置眼部表情 BlendShapes（形态键）**：独立的左右眼网格（`Slime_Eye_L` / `Slime_Eye_R`）在 `.fbx` 与 `.glb` 中均完整保留 3 组表情通道：
  - `EyeFierce` —— 凶狠 / 坚毅斜眉眼（重甲、头目、盾卫默认带不同权重）
  - `EyeAlert` —— 发现目标时的瞪眼警觉态
  - `EyeHappy` —— 压扁蓄力或喜悦眯眼态
- **无嘴「飞扑包裹吞噬」设计**：半透明单面剔除（`Cull Back`）果冻身体内置微光核心 `Slime_Core`，吞入的宝石或道具可直接悬浮在透明肚内清晰可见。

---

## 九大兵种一览

| 编号 | 兵种 | 预装配即用型 `.glb` | 体型缩放 | 模块化配件 | 配件面数 | 视觉特征与玩法联动建议 |
|---|---|---|---|---|---:|---|
| 01 | **普通盗贼 (`Thief`)** | `models/glb/characters/01_thief.glb` | `0.96x` | *（纯净 `slime_base`）* | — | 翡翠薄荷绿标准水滴本体 |
| 02 | **飞毛腿 (`Sprinter`)** | `models/glb/characters/02_sprinter.glb` | `0.88x` | `acc_wings` | **360** | 荧光青柠绿 + `54°` 倾转银环风晶与三羽流光宽翼 |
| 03 | **闪现贼 (`Blinker`)** | `models/glb/characters/03_blinker.glb` | `0.90x` | `acc_blink_ring` | **296** | 高透明星界冰青（`α=0.55`）+ 倾斜双轨传送星环 |
| 04 | **盾卫 (`Shield`)** | `models/glb/characters/04_shield.glb` | `1.05x` | `acc_magic_shield` | **296** | 蔚蓝水滴体 + 头顶悬浮菱晶与中心高透 `140°` 前置魔法弧盾 |
| 05 | **分裂贼 (`Splitter`)** | `models/glb/characters/05_splitter.glb` | `1.00x` | `acc_mini_satellite` | **392** | 深宝蓝母体 + 右上方公转婴儿蓝迷你分身伴星与冰青彗尾弧 |
| 06 | **重甲 (`Tank`)** | `models/glb/characters/06_tank.glb` | `1.16x` | `acc_crystal_cube` | **108** | 日落杏橘本体封于可击碎的 `45°` 倒角高透封冻冰晶方块内 |
| 07 | **指挥官 (`Commander`)** | `models/glb/characters/07_commander.glb` | `1.15x` | `acc_flag` | **292** | 泡泡糖粉 + 头顶悬浮金色星环与半透明流光燕尾能量旗 |
| 08 | **头目 (`Boss`)** | `models/glb/characters/08_boss.glb` | `1.56x` | `acc_crown` | **390** | 皇家暗夜紫晶巨型本体 + 主宰金光环、6 尖金冠与八角切面悬浮青钻 |
| 09 | **小贼 (`Mini`)** | `models/glb/characters/09_mini.glb` | `0.56x` | *（纯净 `slime_base`）* | — | 超迷你婴儿蓝纯净水滴（分裂或召唤小怪） |

![7 件模块化配件 4 视角质检图](previews/preview_accessories_qa.png)
![无嘴三步飞扑吞噬演示](previews/preview_pounce_engulf_demo.png)

---

## 目录结构

```text
jelly-slime-3d-kit/
├── index.html                      # 在线 3D 交互展厅页面 (Three.js)
├── models/
│   ├── glb/
│   │   ├── characters/             # 01_thief.glb .. 09_mini.glb（预装配好配色与配件，即拖即用）
│   │   └── modular/                # slime_base.glb + 7 件 acc_*.glb（模块化拆分组件）
│   ├── fbx/                        # slime_base.fbx + 7 件 acc_*.fbx + 8 张 512x512 无光影贴图
│   └── blend/                      # Blender 5.x 可编辑工程源文件 (.blend)
├── previews/                       # 阵容图、90° 俯视图、配件四视图与吞噬演示渲染图
├── scripts/                        # Python + Blender bpy 程序化生成脚本 (MIT)
├── README.md                       # 英文文档
├── README-zh.md                    # 中文文档
└── LICENSE                         # CC0 1.0（3D 资产）+ MIT（生成脚本）
```

---

## 快速接入指南

### Godot 4 / Three.js / Web / Blender
直接将 `models/glb/characters/*.glb` 拖入场景即可开箱使用，半透明糖果渐变、背面剔除、发光内核、挂载配件与 `EyeFierce` / `EyeAlert` / `EyeHappy` 形态键均已内置。

### Unity (URP / Built-in) / Unreal Engine
将 `models/fbx/` 下的 `slime_base.fbx`、`acc_*.fbx` 与同名 `tex_*.png` 贴图一并导入工程。按以下局部坐标 `(X, Y, Z)`（单位：米，`Y` 轴朝上）将配件挂到史莱姆根节点下即可：

| 配件文件 | 局部挂载偏移 `(X, Y, Z)` | 推荐运行时微动效 |
|---|---|---|
| `acc_wings` | `(0, 0.43, 0)` | 沿 `Y` 轴轻微扇动缩放 |
| `acc_blink_ring` | `(0, 0.33, 0)` | 绕 `+Y` 轴匀速自转 |
| `acc_magic_shield` | `(0, 0.72, 0)` | 蓄力吞噬宝石时淡出护盾 |
| `acc_mini_satellite` | `(0, 0.00, 0)` | 绕 `+Y` 轴匀速公转 |
| `acc_crystal_cube` | `(0, 0.00, 0)` | 护甲被击破时隐藏并播碎冰粒子 |
| `acc_flag` | `(0, 0.73, 0)` | 绕 `Y` 轴微幅随风摆动 |
| `acc_crown` | `(0, 0.71, 0)` | 沿 `+Y` 轴缓慢悬浮呼吸 |

### 从源码脚本重新构建（可选）
环境要求：Python 3（`Pillow`、`numpy`）与 Blender 5.x：

```bash
python3 scripts/gen_textures.py
python3 scripts/gen_slime_face_tex.py
blender -b -P scripts/build_accessories.py
blender -b -P scripts/build_slimes.py
```

---

## 开源协议

- **3D 模型、`.blend` 工程、贴图与渲染预览图**（`models/`、`previews/`）：**[CC0 1.0 Universal（公有领域奉献）](LICENSE)**
- **程序化生成脚本与 Web 3D 展厅代码**（`scripts/`、`index.html`）：**[MIT License](LICENSE)**
