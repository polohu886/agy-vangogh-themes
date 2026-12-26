# AGY Van Gogh Gallery — 梵高画廊原生主题插件

[English](README.md) · **简体中文**

专为 **Google Antigravity App（`v2.42.0+`）** 打造的 **10 套梵高博物馆名画原生主题**（**5 深色 + 5 浅色**）。

**[在线交互预览站](https://polohu886.github.io/agy-vangogh-themes/)** · **[下载 `v1.0.0` 免 Git 安装包 (ZIP)](https://github.com/polohu886/agy-vangogh-themes/releases/latest/download/agy-vangogh-themes-v1.0.0.zip)** · **[高清演示视频 (MP4)](https://github.com/polohu886/agy-vangogh-themes/releases/latest/download/agy-vangogh-themes-demo.mp4)** · **[版本发布页](https://github.com/polohu886/agy-vangogh-themes/releases)**

### 实机切换演示

![Google Antigravity 实机切换演示](docs/demo.webp)

### 10 套名画总览

![AGY Van Gogh Gallery — 10 套主题总览](docs/showcase.webp)

---

## 设计亮点

- **100% 纯原生静态插件**：严格遵循官方 `plugin.json` + JSONC 主题规范；零脚本、零 Hooks、零 Sidecar、零 CDP 注入、零联网请求，完全不影响账号与客户端升级。
- **公有领域博物馆真迹**：精选 10 幅 Wikimedia Commons 高清梵高名画馆藏，自动裁除原画白边并按 `1600×900` 黄金构图重构。
- **丝柔中心羽化聊天背景**：`chat.webp` 采用柔和油画模糊（`radius=4.2`）叠加**水平钟形渐变羽化**，让中央阅读区宁静护眼，两侧依然保留辨识度极高的梵高油画笔触与色彩氛围。
- **升级版画廊 `chatColumn` SVG 轨道**：**9 阶高斯羽化遮罩**（深色 `0% → 72% → 0%`，浅色 `0% → 82% → 0%`）+ **三色渐变双细线画框轨道**（`non-scaling-stroke`）+ **微光四角星芒呼吸装饰**（完整支持 `prefers-reduced-motion`）。
- **WCAG AA 护眼配色**：每套主题均独立调校核心色、卡片/边框、`Strong Contrast` 增强对比度与 18 色语法高亮。

---

## 收录名画（5 深色 + 5 浅色）

### 深色主题（Dark Mode）

| 主题预设 | 画作 | 馆藏与年份 | 配色氛围 |
| :--- | :--- | :--- | :--- |
| **星月夜 · Starry Night** | 《星月夜》 | 纽约 MoMA（1889） | 深群青底 `#131C2D` · 星光金 ↔ 天青蓝 |
| **罗纳河星夜 · Rhône Night** | 《罗纳河上的星夜》 | 巴黎奥赛博物馆（1888） | 青靛夜底 `#121D25` · 湖水青 ↔ 暖灯金 |
| **麦田群鸦 · Wheatfield with Crows** | 《麦田群鸦》 | 梵高博物馆（1890） | 雷云灰蓝 `#151B28` · 麦穗金 ↔ 暮蓝 |
| **夜晚露天咖啡座 · Café Terrace at Night** | 《夜晚露天咖啡座》 | 库勒-慕勒博物馆（1888） | 钴蓝夜色 `#161B29` · 暖琥珀灯火 ↔ 钴蓝 |
| **夜间咖啡馆 · The Night Café** | 《夜间咖啡馆》 | 耶鲁大学美术馆（1888） | 绛棕暗底 `#201517` · 台球绿 ↔ 暖黄吊灯 |

### 浅色主题（Light Mode）

| 主题预设 | 画作 | 馆藏与年份 | 配色氛围 |
| :--- | :--- | :--- | :--- |
| **盛开的杏花 · Almond Blossom** | 《盛开的杏花》 | 梵高博物馆（1890） | 淡青画布 `#E5EFF0` · 杏枝青 ↔ 暖褐 |
| **麦田与柏树 · Wheatfield with Cypresses** | 《麦田与柏树》 | 纽约大都会博物馆（1889） | 暖亚麻底 `#EFECE1` · 天空蓝 ↔ 丰收金 |
| **鸢尾花 · Irises** | 《鸢尾花》 | 盖蒂博物馆（1889） | 鼠尾草白 `#ECEEE8` · 鸢尾紫蓝 ↔ 陶土棕 |
| **落日橄榄树 · Olive Trees** | 《落日橄榄树》 | 明尼阿波利斯美术馆（1889） | 米黄宣麻 `#F1ECE2` · 橄榄绿 ↔ 落日赭橙 |
| **阿尔勒的卧室 · The Bedroom** | 《阿尔勒的卧室》 | 芝加哥艺术学院（1889） | 灰白粉墙 `#EEECE6` · 普罗旺斯蓝 ↔ 床架金赭 |

---

## 安装与使用

将本仓库克隆或复制到 Antigravity 全局插件目录：

```bash
# macOS / Linux
git clone https://github.com/polohu886/agy-vangogh-themes.git ~/.gemini/config/plugins/agy-vangogh-themes
```

```powershell
# Windows (PowerShell)
git clone https://github.com/polohu886/agy-vangogh-themes.git "$env:USERPROFILE\.gemini\config\plugins\agy-vangogh-themes"
```

**未安装 Git（ZIP 手动安装）：** 下载 [`agy-vangogh-themes-v1.0.0.zip`](https://github.com/polohu886/agy-vangogh-themes/releases/latest/download/agy-vangogh-themes-v1.0.0.zip)，解压到 `~/.gemini/config/plugins/`（Windows 为 `%USERPROFILE%\.gemini\config\plugins\`），确保 `plugin.json` 直接位于 `.../agy-vangogh-themes/plugin.json`。

启用方式：
1. 在 **Plugins → AGY Van Gogh Gallery** 中找到喜欢的主题卡片，点击 **Apply** 即可应用。
2. 随时可在 **Settings → Appearance → Preset** 中切换其他画作或恢复 `Default`（深色模式显示 5 套夜景主题，浅色模式显示 5 套日间主题）。

---

## 许可与致谢

- **插件配置、SVG 装饰与文档**：[MIT License](LICENSE)。
- **梵高画作原图**：公有领域（Public Domain / CC0），源自 Wikimedia Commons 博物馆馆藏扫描。
- **设计灵感致谢**：阅读列羽化遮罩与双轨布局思路受开源项目 [AGY Shachi Noir Themes](https://github.com/Blacstar7/agy-shachi-noir-themes)（MIT 协议）启发致谢；本项目所有梵高原画筛选裁切、10 套配色、9 阶羽化三色双轨星芒 SVG、徽标与展墙均独立制作。
