# 自由陀螺的 Poinsot 构造（一种理解自由陀螺的直观化方法）

**Poinsot's Construction of the Free Top (an intuitive way to understand it)**

![Poinsot 构造页面预览](preview.png)

> 深色主题效果见 [preview-dark.png](preview-dark.png)；页面会随系统设置自动切换明暗。

> **在线访问**：<https://liuk-08.github.io/poinsot_construction/>（GitHub Pages）

## 中文

**无外力矩刚体（自由陀螺）的交互式可视化**

1834 年，Louis Poinsot 给出了一幅纯几何的图像：无外力矩的刚体，等价于一只固定在刚体上的惯量椭球，在一个不动的平面上无滑滚动。同一个接触点，在空间系和本体系里描出两条不同的曲线。

这个网页先用四张卡片简述读懂图像所需的前置知识——惯量张量与主轴、惯量椭球、角动量沿法向且切平面固定、无滑滚动——再用两个并排的视角展示同一只椭球：

- **空间系（左）**：不变平面固定，椭球在它上面滚动，接触点在平面上画出 **herpolhode**。
- **本体系（右）**：椭球固定不动，角速度矢量在椭球面上移动，画出 **polhode**（能量椭球与角动量椭球的交线）。

### 页面功能

- **双语**：右上角一键切换中文 / English，选择会被记住；也支持 `?lang=zh` 或 `?lang=en`。
- **时间轴**：播放 / 暂停 / 重播、拖动滑块或按重置键；`?t=3.6` 可直接定位到第 3.6 秒。
- **明暗主题**：自动跟随系统的浅色 / 深色模式。
- **单文件、零依赖**：样式、脚本、数据（801 个采样状态）、公式渲染引擎 KaTeX 与字体全部内嵌在 `index.html` 中，不加载任何外部资源，离线可用。
- **公式与字体**：公式以 LaTeX 书写、由 KaTeX 渲染；中文用思源宋体（Noto Serif SC），英文与数字用 CMU Serif（Computer Modern，与视频所用字体一致）。两套字体都按页面实际用字裁剪成子集并内嵌，中文约 240 KB、英文约 90 KB。
- **响应式与无障碍**：桌面双栏、手机单栏；提供中英文 `aria-label`，并尊重“减少动态效果”的系统设置。

### 模型与数值

- 主转动惯量 $(I_1, I_2, I_3) = (3,\ 2.55,\ 0.65)$（任意单位，三轴取为惯量主轴），初始本体角速度 $\boldsymbol{\omega}(0) = (0.65,\ 0.12,\ 1.35)\ \mathrm{rad/s}$。
- 对无外力矩欧拉方程与本体轴的运动学方程作数值积分：步长 $0.02\ \mathrm{s}$，总时长 $16\ \mathrm{s}$，共 801 个状态（50 帧/秒）。
- 椭球坐标即角速度的三个分量，半轴为 $\sqrt{2T/I_i} = (0.911,\ 0.988,\ 1.957)$。
- 两幅图都是正交投影，不保持角度；蓝色虚线箭头只表示 $\boldsymbol{L}$ 的方向，长度不按比例。

### 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 整个网站（单文件，约 1.2 MB，含内嵌字体与 KaTeX） |
| `preview.png` / `preview-dark.png` | 浅色 / 深色主题预览图 |
| `.nojekyll` | 告诉 GitHub Pages 不要用 Jekyll 处理，原样发布 |
| `README.md` | 本说明 |

### 本地查看

直接双击 `index.html` 即可，无需构建或联网。也可以起一个本地服务器：

```bash
python -m http.server 8000
# 然后打开 http://localhost:8000/
```

### 在线访问与更新

本站通过 GitHub Pages 从仓库 `main` 分支的根目录直接发布（`.nojekyll` 使页面原样托管、不经 Jekyll 处理），地址为 <https://liuk-08.github.io/poinsot_construction/>。

修改页面后，在本目录提交并推送即可更新线上版本：

```bash
git add index.html README.md preview.png preview-dark.png .nojekyll
git commit -m "Update the page"
git push
```

### 参考与许可

- Louis Poinsot, *Théorie nouvelle de la rotation des corps* (1834).
- H. Goldstein, *Classical Mechanics*, Ch. 5.
- L. D. Landau & E. M. Lifshitz, *Mechanics*, §35–36.
- 公式渲染：[KaTeX](https://katex.org) 0.16.47（MIT License）。
- 内嵌字体子集：CMU Serif（Computer Modern Unicode）、Noto Serif SC（思源宋体）、KaTeX 字体，均为 SIL Open Font License 1.1。

## English

**An interactive visualization of torque-free rotation (the free top)**

In 1834 Louis Poinsot gave a purely geometric picture of torque-free rotation: a rigid body moves exactly as an inertia ellipsoid — a shell attached to the body — rolling without slipping on a fixed plane. Four short cards introduce the prerequisites (inertia tensor and principal axes, the inertia ellipsoid, angular momentum along the normal, rolling without slipping), and then two side-by-side views show the same ellipsoid:

- **Space frame (left):** the invariable plane is fixed; the contact point traces the **herpolhode** on it.
- **Body frame (right):** the ellipsoid is fixed; the angular-velocity vector moves over the surface and traces the **polhode**, the intersection of the energy and angular-momentum ellipsoids.

**Features**

- Chinese / English toggle in the top-right corner (remembered); also `?lang=zh` or `?lang=en`.
- Play / pause / replay, a time slider and a reset button; `?t=3.6` jumps to 3.6 s.
- Automatic light / dark theme following the system setting.
- Single file, zero dependencies: all styles, scripts, data (801 sampled states), the KaTeX renderer and the fonts are inlined in `index.html`, so the page works offline. Formulas are written in LaTeX and typeset with KaTeX; Chinese text uses Noto Serif SC (Source Han Serif) and Latin text and digits use CMU Serif (Computer Modern), both embedded as subsets.
- Responsive layout (two columns on desktop, one on mobile), bilingual `aria-label`s and support for reduced motion.

**Model:** $(I_1, I_2, I_3) = (3,\ 2.55,\ 0.65)$ (arbitrary units, principal axes), initial body-frame angular velocity $\boldsymbol{\omega}(0) = (0.65,\ 0.12,\ 1.35)\ \mathrm{rad/s}$; the torque-free Euler equations and the kinematics of the body axes are integrated with step $0.02\ \mathrm{s}$ for $16\ \mathrm{s}$ (801 states at 50 fps). The ellipsoid uses the components of $\boldsymbol{\omega}$ as coordinates, with semi-axes $\sqrt{2T/I_i} = (0.911,\ 0.988,\ 1.957)$. Both panels use orthographic projection, which does not preserve angles; the dashed blue arrow shows only the direction of $\boldsymbol{L}$, not its magnitude.

**Hosting:** live at <https://liuk-08.github.io/poinsot_construction/> (GitHub Pages, served from the root of the `main` branch with `.nojekyll`); direct double-click on `index.html` also works offline. To update the site, commit and push to `main`.

**References:** Louis Poinsot, *Théorie nouvelle de la rotation des corps* (1834); H. Goldstein, *Classical Mechanics*, Ch. 5; L. D. Landau & E. M. Lifshitz, *Mechanics*, §35–36.
