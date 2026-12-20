# 伤寒六经 · 天穹观时 / Skywatch

**用一座会随太阳起落的 3D 天穹，把《伤寒论》六经欲解时写成可运行、可观看、可聆听的时序状态机。**

**A real-time 3D sky that turns the Six-Channel (Liu Jing) time theory of *Shanghan Lun* into a runnable, watchable and audible state machine.**

[中文](#中文) · [English](#english)

![正午 · 太阳经](screenshots/noon.png)

---

## 中文

### 这是什么

「天人相应」听起来玄，但剥掉隐喻，它其实是一套非常工程化的模型：把一天 24 小时分成六个相位，描述"阳"在其中的六种动作——**生、盛、降、始藏、盛藏、交接**，再给每个相位配上宜忌。

本项目把这套模型拆成状态、参数和插值函数：

- 用**太阳高度角**驱动整片天空的昼夜变化；
- 用**六经区间状态机**判定当前相位，给出病机、条文与养生建议；
- 用**Web Audio 程序化合成**让风声、鸟鸣、蝉鸣、蟋蟀随相位渐变，而不是到点硬切；
- 用一段**圆运动动画**串起一日六步的循环。

它不是医疗诊断工具，而是一次「领域建模 + 交互叙事」的实验：帮助现代人（尤其是久坐熬夜的程序员）直观理解自己此刻处在哪个相位、当下适合做什么。

### 功能特性

- **3D 天穹**：自定义 GLSL 天空球 + 18 帧昼夜色板插值；5800 点星空、6000 点银河；太阳 / 月亮 / 启明星；程序化山脊剪影。
- **真实太阳轨迹**：6:00 日出、12:00 最高、18:00 落山，镜头带死区柔和跟随，15:00–18:30 可完整看到太阳滑落。
- **六经状态机**：支持跨零点区间与三阴重叠消解（取"最晚进入"为主场）。
- **主页面六经圆环图**：右下角展示六经圆运动圆环（`assets/liujing-ring.png`，太阳居上、少阳在左、阳明在右），点击可放大查看；左上小钟表表盘保留顺时针六等分逐段画出的动态圆环。
- **时钟系统**：真实时间 / 模拟时间切换；对数刻度速度滑动条 1×–1800×；暂停与调时。
- **环境声渐变**：底层风噪 + 上层事件声（鸟、蝉、蟋蟀、溪流、市集、低频厚底），13 个参数按小时关键帧插值，2.2 秒一阶平滑。
- **右上角解析面板**：当前经的主导动作、圆运动位置、病机偏差、伤寒条文、宜与忌。
- **圆运动动画**：点击右上角按钮全屏播放（`assets/yuan.mp4`）。
- **零构建**：无 npm、无打包器，纯原生 ES Module + 本地 vendored three.js r180。

### 截图

| 正午 · 太阳经 | 黄昏 · 阳明经 | 夜间 · 少阴 |
| --- | --- | --- |
| ![noon](screenshots/noon.png) | ![dusk](screenshots/dusk.png) | ![night](screenshots/night.png) |

### 快速开始

**方式一：直接部署到 GitHub Pages（推荐）**

1. 将本仓库推送到 GitHub；
2. 进入仓库 `Settings → Pages`，Source 选择 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`；
3. 访问 `https://<你的用户名>.github.io/<仓库名>/`。

**方式二：本地运行**

```bash
# 在仓库根目录执行
python -m http.server 8123
# 浏览器打开 http://127.0.0.1:8123/
```

> ⚠️ 不要直接双击 `index.html` 以 `file://` 打开：浏览器会拦截 ES Module，页面会停在启动遮罩。请通过 HTTP 服务访问。

### 操作说明

| 操作 | 说明 |
| --- | --- |
| 点击 `真实时间 / 模拟时间` | 切换时间来源 |
| 拖动速度滑动条 | 调整模拟倍速 1×–1800×，自动进入模拟并继续走时 |
| 点击 `暂停 / 继续` | 暂停或继续模拟时间 |
| 拖动调时滑动条 | 手动拨动到一天中的任意时刻 |
| 点击 `静音` 标签 | 开关环境声，并显示当前主导声部（如 `蝉·风`） |
| 点击右上角 `XX · 解析` | 展开 / 收起当前经的解析面板 |
| 点击右上角 `圆运动 · 动画` | 全屏播放圆运动动画 |
| 拖动画面 | 环视天穹（8 秒无操作后恢复自动跟随太阳） |
| `空格` | 暂停 / 继续 |
| `← / →` | 时间前后拨动 10 分钟 |
| `1`–`6` | 跳到对应经（少阳 / 太阳 / 阳明 / 太阴 / 少阴 / 厥阴） |
| `R` | 回到真实时间 |
| `Esc` | 关闭解析面板或动画弹层 |

### 六经欲解时模型

| 相位 | 欲解时 | 时辰 | 阳气动作 | 养生要点 |
| --- | --- | --- | --- | --- |
| 少阳 | 03–09 | 寅卯辰 | 生 · 初升，枢机启动 | 轻启动，不宜一上来拉满；初升被郁易口苦 |
| 太阳 | 09–15 | 巳午未 | 盛 · 大盛，向外展开 | 安排主要工作与运动；盛而能出，忌暴晒大汗耗散 |
| 阳明 | 15–21 | 申酉戌 | 降 · 由升转降 | 饮食清淡润降，节奏慢下来；忌辛辣燥热与硬顶 |
| 太阴 | 21–03 | 亥子丑 | 始藏 · 由用转体，承接收储 | 晚餐提前清淡，准备收纳；忌宵夜与重脑力 |
| 少阴 | 23–05 | 子丑寅 | 盛藏 · 养阴藏精，阳归根 | 熟睡藏精，护腹护脚；忌熬夜与夜间刺激 |
| 厥阴 | 01–07 | 丑寅卯 | 交接 · 阴退阳进 | 醒后缓起、平稳交接；忌起太猛、强光催阳 |

> 三阴时段互相重叠。代码中取"距本经起点最近（最晚进入）"者为本经主场，详见 `index.html` 中 `jingState()`。

### 它是怎么工作的

- **太阳方向**：`alt = 62° · sin(π(h−6)/12)`，`az = 90° + 15°(h−6)`，再由高度角与方位角合成三维方向。
- **天穹配色**：18 个按小时排序的关键帧（天顶、地平线、辉光、星量、曝光），相邻帧插值。
- **环境声**：13 个参数（风量/风频/Q、蝉量/脉率、鸟量与出现率、虫量、低频、溪流、远处、低通截止）按小时关键帧插值，时间常数 2.2 秒；事件声用泊松过程控制间隔。
- **全程序化合成**：不含任何外部音频素材，无版权顾虑、无额外体积。

### 技术栈

- [Three.js](https://github.com/mrdoob/three.js) r180（WebGL，本地 vendored）
- 自定义 GLSL 天空 Shader
- Web Audio API 程序化环境声
- 原生 ES Module、SVG 表盘、CSS `backdrop-filter`
- 零构建、零依赖安装

### 仓库结构

```text
.
├── index.html            # 单页应用（HTML + CSS + JS + 内联 GLSL）
├── assets/
│   ├── yuan.mp4          # 圆运动动画（剪映制作）
│   └── liujing-ring.png  # 六经圆运动圆环图
├── screenshots/          # README 截图
├── vendor/
│   ├── three.core.js     # three.js r180
│   └── three.module.js
├── .gitignore
├── .nojekyll             # GitHub Pages：按原样发布，不做 Jekyll 处理
├── LICENSE
└── README.md
```

### 自定义与扩展

- **替换视频**：把新视频命名为 `yuan.mp4` 覆盖 `assets/yuan.mp4` 即可；若只想发单文件，可用 base64 把视频内嵌进 HTML。
- **调整六经时段**：修改 `index.html` 中的 `JING` 常量（单位为分钟）。
- **调整天空配色**：修改 `SKY_KEYS` 关键帧。
- **调整环境声**：修改 `SND_KEYS` 参数表。

### 说明与边界

- 本项目是**领域建模与交互叙事**的尝试，**不是医疗诊断或治疗工具**；面板内容仅供养生参考，有疾请就医。
- 太阳轨迹为教学近似模型，并非严格天文算法；六经判定只取"时间—相位—养生"这一层，真正的六经辨证为症状级。
- 首次加载包含约 14MB 视频，移动端建议在 Wi-Fi 下访问。

### 致谢与许可

- 天空与渲染：[Three.js](https://github.com/mrdoob/three.js)（MIT）。
- 分层环境声思路参考：[remvze/moodist](https://github.com/remvze/moodist)（MIT，本项目未使用其音频素材）；相关数据集与框架：[karolpiczak/ESC-50](https://github.com/karolpiczak/ESC-50)、[Tone.js](https://github.com/Tonejs/Tone.js)（MIT）。
- 本项目代码以 MIT 许可开源，详见 [LICENSE](LICENSE)；`assets/yuan.mp4` 与 `screenshots/` 中的视觉内容仅用于个人学习与分享，未经许可请勿商用。

---

## English

### What is this?

"Human–Heaven correspondence" (天人相应) sounds mystical, but strip away the metaphor and it is a remarkably engineering-like model: divide the 24-hour day into six phases describing six actions of Yang — **birth (生), fullness (盛), descent (降), beginning of storage (始藏), deep storage (盛藏), and handover (交接)** — and attach guidance to each phase.

This project decomposes that model into states, parameters and interpolation functions:

- **Sun altitude** drives the day/night cycle of the entire sky.
- A **six-phase state machine** determines the current phase and presents its pathology logic, classical text and health guidance.
- **Web Audio procedural synthesis** keeps wind, birds, cicadas and crickets morphing smoothly across phases instead of hard-cutting.
- A short **circular-motion animation** illustrates the daily loop of six steps.

It is not a medical tool. It is an experiment in **domain modeling and interactive storytelling**, helping modern people — especially programmers who sit late and sleep less — intuitively see which phase they are in and what fits that moment.

### Features

- **3D sky**: custom GLSL sky dome with an 18-keyframe day/night palette; 5,800 stars and 6,000 Milky Way points; sun, moon and morning star; procedurally generated ridge silhouettes.
- **Real sun path**: sunrise at 6:00, zenith at 12:00, sunset at 18:00. A dead-zone camera follow lets you watch the sun sink from 15:00 to 18:30.
- **Six-channel state machine**: handles midnight-crossing intervals and overlapping Yin phases (the most recently entered phase wins).
- **On-page six-phase ring image**: the bottom-right corner shows the six-channel circular-motion diagram (`assets/liujing-ring.png`, Taiyang on top, Shaoyang on the left, Yangming on the right); click to enlarge. The compact dial in the clock card keeps the animated six-arc ring that draws in sequence.
- **Clock system**: real/simulated time, logarithmic speed slider 1×–1800×, pause and time scrubbing.
- **Evolving ambience**: a persistent wind bed plus event voices (birds, cicadas, crickets, stream, distant market, low drone), driven by 13 parameters interpolated across hourly keyframes with a 2.2-second smoothing constant.
- **Top-right analysis panel**: dominant action, position in the circular motion, pathology deviation, classical clause, dos and don'ts.
- **Circular-motion animation**: click the top-right button to play `assets/yuan.mp4` in a fullscreen modal.
- **Zero build**: no npm, no bundler — native ES modules plus a locally vendored Three.js r180.

### Screenshots

| Noon · Taiyang | Dusk · Yangming | Night · Shaoyin |
| --- | --- | --- |
| ![noon](screenshots/noon.png) | ![dusk](screenshots/dusk.png) | ![night](screenshots/night.png) |

### Quick Start

**Option 1: Deploy to GitHub Pages (recommended)**

1. Push this repository to GitHub.
2. Go to `Settings → Pages`, choose `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. Open `https://<your-name>.github.io/<repo>/`.

**Option 2: Run locally**

```bash
# from the repository root
python -m http.server 8123
# open http://127.0.0.1:8123/
```

> ⚠️ Do not open `index.html` directly via `file://`: browsers block ES modules and the page will stay on the boot overlay. Serve it over HTTP.

### Controls

| Action | Description |
| --- | --- |
| `真实时间 / 模拟时间` | Switch between real time and simulated time |
| Speed slider | Set simulated speed from 1× to 1800× (auto-switches to simulation and resumes) |
| `暂停 / 继续` | Pause or resume simulated time |
| Time scrubber | Jump to any minute of the day |
| `静音` badge | Toggle ambience; shows the dominant voices once on (e.g. `蝉·风`) |
| Top-right `XX · 解析` | Open/close the analysis panel for the current phase |
| Top-right `圆运动 · 动画` | Play the circular-motion animation |
| Drag the scene | Look around (auto-follow resumes after 8s idle) |
| `Space` | Pause / resume |
| `← / →` | Step 10 minutes backward / forward |
| `1`–`6` | Jump to a phase (Shaoyang, Taiyang, Yangming, Taiyin, Shaoyin, Jueyin) |
| `R` | Return to real time |
| `Esc` | Close the panel or animation modal |

### The Six-Phase Model

| Phase | Hours | Yang action | Health guidance |
| --- | --- | --- | --- |
| Shaoyang 少阳 | 03–09 | Birth · rising, the pivot starts | Start gently; a blocked rising Yang relates to a bitter taste |
| Taiyang 太阳 | 09–15 | Fullness · expanding outward | Main work and exercise; expand without over-dissipating |
| Yangming 阳明 | 15–21 | Descent · from rising to settling | Light, moistening food; slow down; avoid spicy heat and overdrive |
| Taiyin 太阴 | 21–03 | Beginning of storage · from output to intake | Early light dinner; avoid late-night snacks and heavy thinking |
| Shaoyin 少阴 | 23–05 | Deep storage · nourish Yin, return Yang to the root | Sleep deeply; keep warm; avoid late nights |
| Jueyin 厥阴 | 01–07 | Handover · Yin recedes, Yang advances | Rise gently; avoid abrupt waking and harsh light |

> The three Yin windows overlap. The implementation picks the most recently entered phase; see `jingState()` in `index.html`.

### How It Works

- **Sun direction**: `alt = 62° · sin(π(h−6)/12)`, `az = 90° + 15°(h−6)`, converted to a 3D vector by altitude and azimuth.
- **Sky palette**: 18 hourly keyframes (zenith, horizon, glow, star opacity, exposure) interpolated between neighbors.
- **Ambience**: 13 parameters (wind gain/frequency/Q, cicada gain/pulse rate, bird gain/spawn rate, cricket gain, low drone, stream, distant murmur, low-pass cutoff) interpolated across hourly keyframes with a 2.2s time constant; event timing follows a Poisson process.
- **Fully procedural audio**: no bundled audio files, no licensing concerns, no extra payload.

### Tech Stack

- [Three.js](https://github.com/mrdoob/three.js) r180 (WebGL, vendored locally)
- Custom GLSL sky shader
- Web Audio API procedural ambience
- Native ES modules, SVG clock dial, CSS `backdrop-filter`
- Zero build, zero installation

### Repository Structure

```text
.
├── index.html            # Single-page app (HTML + CSS + JS + inline GLSL)
├── assets/
│   ├── yuan.mp4          # Circular-motion animation
│   └── liujing-ring.png  # Six-channel circular-motion ring diagram
├── screenshots/          # README screenshots
├── vendor/
│   ├── three.core.js     # Three.js r180
│   └── three.module.js
├── .gitignore
├── .nojekyll             # GitHub Pages: publish as-is without Jekyll
├── LICENSE
└── README.md
```

### Customization

- **Replace the video**: overwrite `assets/yuan.mp4` with your own clip (keep the same filename), or inline it as base64 for a single-file distribution.
- **Adjust phase windows**: edit the `JING` constant in `index.html` (values are minutes).
- **Adjust sky palette**: edit the `SKY_KEYS` keyframes.
- **Adjust ambience**: edit the `SND_KEYS` parameter table.

### Disclaimer

- This is an experiment in **domain modeling and interactive storytelling**, **not a medical device**. The panel content is for general wellness reference only; consult a physician if unwell.
- The sun path is a pedagogical approximation, not an astronomical ephemeris. The six phases only model the "time–phase–wellness" layer, not clinical pattern differentiation.
- The first load includes a ~14 MB video; mobile users may prefer Wi-Fi.

### Credits & License

- Sky and rendering: [Three.js](https://github.com/mrdoob/three.js) (MIT).
- Layered ambience inspired by [remvze/moodist](https://github.com/remvze/moodist) (MIT; no audio assets were used); related dataset and framework: [karolpiczak/ESC-50](https://github.com/karolpiczak/ESC-50), [Tone.js](https://github.com/Tonejs/Tone.js) (MIT).
- Code is open-sourced under the MIT License, see [LICENSE](LICENSE). Visual content in `assets/yuan.mp4` and `screenshots/` is for personal learning and sharing only; do not use commercially without permission.
