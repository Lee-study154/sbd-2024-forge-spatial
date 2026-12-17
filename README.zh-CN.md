<p align="right">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="SBD 2024 FORGE — 基于 Three.js 与 WebGL 的 3D 空间战役展示官网，搭载 12 层深度视差、14 块熏黑厚玻璃卡链与零遮挡光学遥测台。">
</p>

面向 **SBD 2024 FORGE** 系列的 **Three.js / WebGL** 交互式 3D 空间展示官网——将 13 张工业高奢 3D 动漫海报与 2 张 16:9 旗舰主视觉编排为一条滚轮连续驱动的空间体验流，并附带独立纯净版 3D 主 KV 预览页供个人作品集嵌入使用。

<p align="center">
  <img src="./assets/readme/section-showcase.svg" width="100%" alt="01 空间实景：高调白棚曲面网格首屏、深黑 3D 玻璃卡链与零遮挡光学遥测台。">
</p>

### 高调白棚畸变网格首屏 → 滚轮实时入黑蚀变

开场快门揭幕后直接落入与 `FRG-10` 卧推海报同源的纯白曲面鱼眼透视网格空间。经 2.5K 神经前景遮罩与 `Z-Pass` 深度图分离的双人与银橙金属飘带直接悬浮在巨幅 `FORGE` 大字**前方**，实时响应 12 层 WebGL 视差遮蔽映射（POM）；鼠标滚轮下滑时整屏由纯白影棚平滑蚀变为深黑空间，导航与边缘进度条自动切换深浅极性。

<p align="center">
  <img src="./assets/readme/preview-hero.jpg" width="100%" alt="SBD 2024 FORGE 无框 5 层主 KV 悬浮在纯白曲面畸变透视网格上，配合自适应浅色导航栏。">
</p>

### 14 块真 3D 熏黑厚玻璃卡链

滚轮切入暗场后承接由 14 块 `RoundedBoxGeometry` 实体厚玻璃组成的 3D 弧形卡链与 2,200 颗可交互斥力点云。自定义 `ShaderMaterial` 实现 1:1 sRGB 色彩直通（无 Gamma 压暗），搭配物理倒角边缘折射、鼠标扫光以及 3D→2D 实时投影 `1px` 斜向引线。

<p align="center">
  <img src="./assets/readme/preview-strand.jpg" width="100%" alt="深黑 Three.js 空间中的 14 块 3D 熏黑玻璃展示卡与 1px 实时投影斜向引线。">
</p>

### 零遮挡光学遥测详情工作台

点击任意图版进入详情工作台：左侧 2K 海报上仅保留极细 `1px` 追踪方框、紧凑坐标条与等比虚线贝塞尔 `>` 轨迹弧，**绝不遮挡任何 SBD Logo、杠杆扣与主体人物**；右侧悬停白底 ASCII 噪码遥测台双向联动展示每张图的「产品材质工艺」与「画面创意理念」，并内置 `2.4×` 光学放大镜。

<p align="center">
  <img src="./assets/readme/preview-workbench.jpg" width="100%" alt="左图右台零遮挡详情页：左侧 1px 光学追踪框与长跨度虚线弧，右侧停靠白底 ASCII 噪码解码卡。">
</p>

### 独立 3D 主 KV 作品集预览页（`/kv-preview/`）

位于 [`./kv-preview/index.html`](./kv-preview/index.html)：保留深黑互动点云与银/白/熔炉橙光学细边框 16:9 玻璃主 KV，无多余导航干扰，专为个人作品集封面预览或 `<iframe>` 嵌入打造。

<p align="center">
  <img src="./assets/readme/preview-kv-card.jpg" width="100%" alt="独立纯净版带框 16:9 3D 主 KV 预览页，适配个人作品集嵌入。">
</p>

<p align="center">
  <img src="./assets/readme/section-pipeline.svg" width="100%" alt="02 技术路径：零构建单文件 WebGL 引擎架构。">
</p>

<p align="center">
  <img src="./assets/readme/pipeline.svg" width="100%" alt="四阶段实时 WebGL 空间管线：KV-A 3D 拆层、POM 与曲面网格蚀变、1:1 sRGB 3D 玻璃卡链、零遮挡光学遥测 HUD。">
</p>

- **零构建纯前端架构**：原生 HTML5 / CSS3 + 底层 WebGL1 GLSL 着色器 + Three.js `0.170`（ES Module `importmap`），无需打包即可直接部署。
- **5 层真景深主视觉**：融合 2.5K 原图、去人纯净银橙飘带底板、`Z-Pass` 深度图与 2.5K 神经前景透明遮罩，实现 12 层实时 POM 视差与前景镁粉粒子。
- **统一品牌视觉色盘**：全站严格收敛于炭黑 `#040507`、谢菲尔德纯白 `#F6F7F9`、熔炉橙 `#E04F16` 与钛银 `#CBD2DC`。

<p align="center">
  <img src="./assets/readme/section-start.svg" width="100%" alt="03 快速运行与嵌入：一条命令本地启动或静态部署。">
</p>

### 本地运行

使用任意本地静态服务器启动（WebGL 纹理加载与 ES Module 需要 HTTP 环境）：

```bash
git clone https://github.com/Lee-study154/sbd-2024-forge-spatial.git
cd sbd-2024-forge-spatial
python3 -m http.server 8765
```

- **完整空间展示主站**：`http://localhost:8765/`
- **独立 3D 主 KV 预览页**：`http://localhost:8765/kv-preview/`

### 作品集 `iframe` 嵌入示例

零构建直接部署至 Vercel、Netlify 或 GitHub Pages 后，可直接嵌入 `/kv-preview/`：

```html
<iframe
  src="https://你的部署域名/kv-preview/"
  width="100%"
  style="aspect-ratio: 16 / 9; border: 0; border-radius: 14px;"
  loading="lazy"
  title="SBD 2024 FORGE 3D Key Visual"
></iframe>
```

## License

[MIT](./LICENSE)
