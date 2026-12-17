<p align="right">
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="SBD 2024 FORGE — Spatial Three.js campaign showcase featuring 12-layer depth parallax, 14 smoked-glass 3D slabs, and a zero-occlusion optical telemetry HUD.">
</p>

An interactive **Three.js / WebGL** spatial exhibition for the **SBD 2024 FORGE** campaign — uniting 13 industrial-luxury 3D-anime plates and 2 master key visuals into a continuous scroll-driven experience, alongside a standalone framed 3D Key Visual preview ready for portfolio embedding.

<p align="center">
  <img src="./assets/readme/section-showcase.svg" width="100%" alt="01 Spatial Proof: Light Studio Hero to Dark 3D Vault and Zero-Occlusion Optical Telemetry HUD.">
</p>

### High-Key Curved-Grid Hero → Real-Time Eclipse

The opening viewport opens directly into a high-key Sheffield studio curved fisheye grid (`FRG-10` visual DNA). A 2.5K foreground cutout of the dual athletes and mirror-chrome ribbon floats **in front of** the giant `FORGE` typography with 12-step WebGL Parallax Occlusion Mapping (POM). Scrolling smoothly eclipses the studio from bright white into deep obsidian space while flipping all navigation and peripheral UI chrome.

<p align="center">
  <img src="./assets/readme/preview-hero.jpg" width="100%" alt="Borderless 5-layer SBD 2024 FORGE Hero KV floating over a high-key white curved fisheye perspective grid with adaptive light-mode navigation chrome.">
</p>

### 14 True-Color 3D Smoked-Glass Slabs

Descending past the eclipse reveals a curved 3D strand of 14 extruded `RoundedBoxGeometry` slabs floating inside a 2,200-particle interactive point-cloud void. Custom `ShaderMaterial` pipelines pass `CanvasTexture` pixels through with 1:1 sRGB fidelity (zero gamma crushing), physical bevel rim refraction, cursor specular sweep, and a real-time 3D-to-2D projected `1px` oblique leader line.

<p align="center">
  <img src="./assets/readme/preview-strand.jpg" width="100%" alt="Dark obsidian Three.js spatial strand showing 14 extruded smoked-glass 3D campaign cards with Forge-orange bevel rim lighting and an oblique 1px pointer line.">
</p>

### Zero-Occlusion Optical Telemetry Workbench

Clicking any slab opens a case-study workbench pairing the 2K plate with a sticky side telemetry dock. On the artwork itself, only razor-thin `1px` tracking boxes, coordinate chips, and aspect-locked dashed Bézier arcs with `>` chevrons appear — keeping every SBD logo, lever buckle, and character completely unobstructed while linking product craftsmanship (`MATERIAL // CRAFT`) with creative art direction (`CONCEPT // ...`), plus a `2.4×` precision loupe.

<p align="center">
  <img src="./assets/readme/preview-workbench.jpg" width="100%" alt="Zero-occlusion two-column detail workbench with compact 1px optical tracking boxes on the left specimen plate and white ASCII-noise decoded telemetry cards docked on the right.">
</p>

### Standalone 3D Key Visual Portfolio Preview (`/kv-preview/`)

Included at [`./kv-preview/index.html`](./kv-preview/index.html): a clean, chrome-free framed 16:9 3D Key Visual monolith floating over the interactive dark point cloud — built specifically for embedding inside a personal portfolio card or `<iframe>`.

<p align="center">
  <img src="./assets/readme/preview-kv-card.jpg" width="100%" alt="Standalone framed 16:9 3D Key Visual preview with silver-and-orange optical bevel over a dark interactive 3D point cloud.">
</p>

<p align="center">
  <img src="./assets/readme/section-pipeline.svg" width="100%" alt="02 Technical Pipeline: Single-file WebGL engine with zero build dependencies.">
</p>

<p align="center">
  <img src="./assets/readme/pipeline.svg" width="100%" alt="Four-stage WebGL pipeline: 2.5K KV-A 3D layer decomposition, 12-step GLSL POM and curved-grid eclipse, 14 sRGB Three.js glass slabs, and zero-occlusion optical telemetry HUD.">
</p>

- **Zero-Build ES Modules**: Pure HTML5, CSS3, raw WebGL1 GLSL shaders, and Three.js `0.170` via native `importmap` — no bundler or build step required.
- **5-Layer Real-Time KV-A Depth**: Combines a 2.5K master plate, inpainted clean background plate, 1:1 `Z-Pass` depth map, and 2.5K neural foreground alpha matte to run real-time 12-layer POM parallax with foreground chalk particles.
- **Unified Forge Palette**: Strictly constrained to Carbon Obsidian (`#040507`), Sheffield Studio White (`#F6F7F9`), Forge Ember Orange (`#E04F16`), and Titanium Silver (`#CBD2DC`).

<p align="center">
  <img src="./assets/readme/section-start.svg" width="100%" alt="03 Quick Start and Embed: launch locally in one command or deploy statically.">
</p>

### Run Locally

Requires any static HTTP server (needed for ES module imports and WebGL texture loading):

```bash
git clone https://github.com/Lee-study154/sbd-2024-forge-spatial.git
cd sbd-2024-forge-spatial
python3 -m http.server 8765
```

- **Main Spatial Experience**: `http://localhost:8765/`
- **Standalone 3D KV Preview**: `http://localhost:8765/kv-preview/`

### Embed Standalone KV Preview

Deploy directly to Vercel, Netlify, or GitHub Pages with zero build configuration, then embed the `/kv-preview/` route:

```html
<iframe
  src="https://your-deployment-url/kv-preview/"
  width="100%"
  style="aspect-ratio: 16 / 9; border: 0; border-radius: 14px;"
  loading="lazy"
  title="SBD 2024 FORGE 3D Key Visual"
></iframe>
```

## License

[MIT](./LICENSE)
