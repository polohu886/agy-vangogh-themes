# AGY Van Gogh Gallery

[English](README.md) · [简体中文](README.zh-CN.md)

Ten museum-grade native UI themes (**5 Dark + 5 Light**) for **Google Antigravity App (`v2.42.0+`)**, crafted from genuine public-domain **Vincent van Gogh** masterworks.

**[Live Gallery Preview](https://polohu886.github.io/agy-vangogh-themes/)** · **[Download `v1.0.0` ZIP](https://github.com/polohu886/agy-vangogh-themes/releases/latest/download/agy-vangogh-themes-v1.0.0.zip)** · **[HD Demo MP4](https://github.com/polohu886/agy-vangogh-themes/releases/latest/download/agy-vangogh-themes-demo.mp4)** · **[GitHub Releases](https://github.com/polohu886/agy-vangogh-themes/releases)**

### Live Demo in Google Antigravity

![Live Demo in Google Antigravity](docs/demo.webp)

### All 10 Paintings

![AGY Van Gogh Gallery — 10 Themes Showcase](docs/showcase.webp)

---

## Highlights

- **100% Native Static Plugin** — Built strictly on Antigravity's official `plugin.json` + JSONC theme schema. Zero JavaScript, zero Hooks, zero Sidecars, zero CDP injection, zero network calls — completely safe for your account and app updates.
- **Genuine Museum Masterworks (Public Domain / CC0)** — High-resolution Wikimedia Commons museum scans with automatic margin trimming and seamless `1600×900` framing.
- **Silk-Soft Center-Feathered Chat Backdrops** — Every `chat.webp` uses gentle painterly Gaussian blur (`radius=4.2`) plus a horizontal bell-curve fade toward the theme background so the center stays ultra-serene for long coding sessions while the outer flanks retain Van Gogh's oil pigments.
- **Gallery-Grade `chatColumn` SVG Overlay** — 9-stop smooth Gaussian veil (`0% → 72% → 0%` Dark / `0% → 82% → 0%` Light), gilded 3-pigment double hairline rails (`non-scaling-stroke`), and breathing 4-point starlight corner filigree with full `prefers-reduced-motion` support.
- **WCAG AA Tuned Palettes** — Full core, surface, Strong Contrast, and 18-token Prism syntax palettes harmonized to each canvas.

---

## The Ten Paintings

### Dark Mode (5)

| Theme Preset | Painting | Museum & Year | Palette Mood |
| :--- | :--- | :--- | :--- |
| **星月夜 · Starry Night** | *The Starry Night* | MoMA, New York (1889) | Deep cobalt `#131C2D` · Starlight gold ↔ Cerulean blue |
| **罗纳河星夜 · Rhône Night** | *Starry Night Over the Rhône* | Musée d'Orsay, Paris (1888) | Teal-indigo `#121D25` · River cyan ↔ Lantern amber |
| **麦田群鸦 · Wheatfield with Crows** | *Wheatfield with Crows* | Van Gogh Museum (1890) | Storm slate `#151B28` · Wheat gold ↔ Dusk blue |
| **夜晚露天咖啡座 · Café Terrace at Night** | *Café Terrace at Night* | Kröller-Müller Museum (1888) | Midnight ultramarine `#161B29` · Terrace amber ↔ Cobalt |
| **夜间咖啡馆 · The Night Café** | *The Night Café* | Yale University Art Gallery (1888) | Claret-umber `#201517` · Billiard green ↔ Lamp gold |

### Light Mode (5)

| Theme Preset | Painting | Museum & Year | Palette Mood |
| :--- | :--- | :--- | :--- |
| **盛开的杏花 · Almond Blossom** | *Almond Blossom* | Van Gogh Museum (1890) | Pale verdigris `#E5EFF0` · Teal branch ↔ Warm bark |
| **麦田与柏树 · Wheatfield with Cypresses** | *Wheatfield with Cypresses* | The Met, New York (1889) | Warm linen `#EFECE1` · Sky blue ↔ Harvest gold |
| **鸢尾花 · Irises** | *Irises* | J. Paul Getty Museum (1889) | Sage canvas `#ECEEE8` · Iris violet-blue ↔ Terracotta |
| **落日橄榄树 · Olive Trees** | *Olive Trees* | Minneapolis Institute of Arts (1889) | Cream parchment `#F1ECE2` · Olive green ↔ Ochre sunset |
| **阿尔勒的卧室 · The Bedroom** | *Bedroom in Arles* | Art Institute of Chicago (1889) | Plaster ivory `#EEECE6` · Provencal blue ↔ Bedframe ochre |

---

## Installation

Copy or clone this folder directly into your Antigravity global plugins directory:

```bash
# macOS / Linux
git clone https://github.com/polohu886/agy-vangogh-themes.git ~/.gemini/config/plugins/agy-vangogh-themes
```

```powershell
# Windows (PowerShell)
git clone https://github.com/polohu886/agy-vangogh-themes.git "$env:USERPROFILE\.gemini\config\plugins\agy-vangogh-themes"
```

**Without Git (ZIP download):** Download [`agy-vangogh-themes-v1.0.0.zip`](https://github.com/polohu886/agy-vangogh-themes/releases/latest/download/agy-vangogh-themes-v1.0.0.zip) and extract it into `~/.gemini/config/plugins/` (Windows: `%USERPROFILE%\.gemini\config\plugins\`) so that `plugin.json` lives directly at `.../agy-vangogh-themes/plugin.json`.

Then open **Plugins → AGY Van Gogh Gallery** and click **Apply** on any theme card (or switch anytime under **Settings → Appearance → Preset**).

---

## License & Attribution

- **Plugin configuration, SVG overlays, and documentation:** [MIT License](LICENSE).
- **Vincent van Gogh paintings:** Public Domain (CC0 / expired copyright), sourced from Wikimedia Commons museum collections.
- **Inspiration credit:** Feathered `chatColumn` SVG layout concept inspired by [AGY Shachi Noir Themes](https://github.com/Blacstar7/agy-shachi-noir-themes) (MIT License); all paintings, palettes, 9-stop double-rail starlight SVGs, logo, and gallery showcase are independently authored.
