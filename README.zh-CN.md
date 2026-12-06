<br>
<br>
<br>
<br>
<p align="center">
  <img src="./assets/icon.png" alt="YiTetris Logo" width="96" height="96" onerror="this.style.display='none'"/>
</p>
<h1 align="center">YiTetris</h1>
<h3 align="center">又一个俄罗斯方块，简单，但足够正宗。</h3>

<p align="center">干净、轻量、尊重隐私的俄罗斯方块，采用 Material You 设计，由现代 Web 技术打造。</p>
<p align="center">由 <a href="https://github.com/lingyicute">lingyicute</a> 用 ❤️ 制作。</p>
<br>
<p align="center">
  <a href="README.md">🇺🇸 English</a> •
  [🇨🇳 简体中文] •
  <a href="https://github.com/lingyicute/YiTetris">🌐 源代码</a> •
  <a href="https://github.com/lingyicute/YiTetris/issues">🐛 反馈问题</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0-orange.svg" alt="License: AGPL-3.0"></a>
  <a href="index.html"><img src="https://img.shields.io/badge/Single%20File-139%20KB-blue" alt="Single File 139 KB"></a>
  <a href="https://github.com/lingyicute/YiTetris"><img src="https://img.shields.io/badge/Dependencies-Zero-brightgreen" alt="Zero Dependencies"></a>
  <a href="https://github.com/lingyicute/YiTetris"><img src="https://img.shields.io/badge/Ads%20%26%20Trackers-Zero-brightgreen" alt="No Ads No Tracking"></a>
  <a href="https://github.com/lingyicute/YiTetris"><img src="https://img.shields.io/github/stars/lingyicute/YiTetris?style=flat&color=yellow" alt="GitHub Stars"></a>
</p>
<br>

## 📖 简介

网页版俄罗斯方块大多只做对了方块本身，其他地方都不对：旋转会直接穿墙，随机器会连发四个 S 形方块，还没有暂存、没有落点提示、没有锁定延迟。玩起来是在和游戏较劲，而不是在挑战自己。

**YiTetris** 把这些细节都做对了：**带完整踢墙表的 SRS 旋转**、**7-bag 随机器**、**3 个方块的预览队列**、**暂存**、**落点投影**、**带次数上限的锁定延迟**，以及 **DAS 自动连移**。计分奖励消行、连续四消（Back-to-Back）和连击。整个游戏只有**一个独立的 HTML 文件**，画布渲染、Material You 主题和触控按键都包含在内。

<br>

## ✨ 功能特性

- **🧱 正宗的俄罗斯方块引擎**
  - **SRS 旋转**：`I` 和 `J L S T Z` 都有完整的踢墙表，贴墙、贴地的旋转手感和老玩家的预期一致。
  - **7-bag 随机器**：序列公平，不会长时间摸不到某个方块，并在 **3 格预览队列**中展示。
  - **暂存位**：遵循每个方块只能暂存一次的标准规则，并有**落点投影**标出方块落下的位置。
  - **带次数上限的锁定延迟**：落地前最后一刻的滑动和旋转依然有效，但不能无限拖延。
  - **DAS 自动连移**：按住方向键蓄力后连续移动，软降单独处理，方便精准堆叠。
  - **危险区**：棋盘顶部会有阴影提醒，按 `P` 可随时暂停和继续，进度不会丢失。

- **🏆 值得钻研的计分**
  - 消 1、2、3、4 行分别得 **100 / 300 / 500 / 800 × 等级** 分。
  - 连续四消有**加成倍率**，连击额外奖励（+50 × 连击数 × 等级），**软降每格 +1 分**，**硬降每格 +2 分**。
  - 每消除 **10 行**升一级，等级越高，方块下落越快。

- **🎚️ 四档难度**
  - **简单**从 1 级起步，**中等**从 4 级，**困难**从 7 级，**专家**从 10 级。引擎相同，速度截然不同。
  - 每档难度分别记录**最高分**和**最多消行数**，打破纪录时会弹出提示。

- **🕹️ 全平台可玩**
  - **电脑**：方向键操作，另有 `Z`（逆时针旋转）、`空格`（硬降）、`C`（暂存）、`P`（暂停）、`R`（重新开始）。
  - **手机**：内置虚拟方向键（左移、软降、右移、旋转、硬降、暂存），棋盘上也支持**滑动手势**。

- **🎨 Material You 与精致设计**
  - **动态主题**：8 种主题色，**方块配色会跟随主题色变化**，切换后整个棋盘会随之换色。
  - 日间 / 夜间模式跟随系统设置，支持“减少动态效果”偏好，升级、破纪录和状态变化都有轻提示。
  - 紧凑的 **14×14 方形棋盘**，从手机到桌面显示器都能完整显示。

- **🔒 完全隐私、离线可用、没有广告**
  - **零网络请求**：没有统计、没有 CDN、没有后端。
  - 最高分和偏好设置只保存在你浏览器的 `localStorage` 中，菜单里一键即可清除记录。
  - 采用 **AGPL-3.0** 协议开源。

- **♿ 易于使用**
  - 控件都有文字标签，提示消息支持 `aria-live` 朗读，游戏内有帮助面板列出所有按键。

<br>

## 🛠️ 为什么选择 YiTetris？（技术细节）

### 1. 还原真实机制，而不是近似模仿
旋转使用 SRS 踢墙表，而不是简单地“试四个偏移量”。方块序列是真正的 7-bag，落地锁定由有次数上限的锁定延迟控制。玩五分钟和玩一小时的 Tetris，差别就在这些细节上。它们全部用原生 JavaScript 实现，不依赖游戏引擎、框架或 WASM。

### 2. 使用主题色绘制的 Canvas 画面
棋盘绘制在 `<canvas>` 上，格子是圆角矩形。棋盘背景、空格、落点轮廓、危险区等所有颜色，都取自当前的 Material 配色。切换主题色时方块颜色也会重新生成，棋盘始终和周围的界面协调一致。

### 3. 自成一体的设计
所有图标都来自同一个内联 SVG 精灵图，网站图标是内联的 data-URI SVG，页面无需请求任何外部资源。“Nebulove”字体已裁剪到只包含页面用到的字形，并直接内嵌在 HTML 中。

<br>

## 🚀 立即开玩

无需安装，游戏本身就是一个 HTML 文件。

### 方式一：直接打开
下载 `index.html`（或克隆整个仓库），双击即可。它可以直接从本地磁盘运行，完全离线。

### 方式二：在本地启动服务
```bash
git clone https://github.com/lingyicute/YiTetris.git
cd YiTetris
python3 -m http.server 8000     # 然后打开 http://localhost:8000
```

### 方式三：发布到任何地方
把 `index.html` 放到 GitHub Pages、Cloudflare Pages、Netlify 或任意静态托管服务上即可，一个文件就是全部部署内容。

<br>

## 🔨 从源码修改

没有构建步骤：`index.html` 既是源码，也是成品。

1. **克隆仓库**：
   ```bash
   git clone https://github.com/lingyicute/YiTetris.git
   cd YiTetris
   ```

2. **修改后刷新页面即可**：脚本按注释横幅分成几个部分（图标与布局、颜色系统、方块形状与 SRS 踢墙、游戏状态与主循环、输入、渲染、对话框）。修改 `SIZE` 常量可以调整棋盘尺寸，`DIFFS` 定义了四档难度的起始等级。

3. **更新内嵌字体（可选）**：修改界面文案后，重新裁剪内嵌字体，让新增的字形也能显示：
   ```bash
   pip install fonttools brotli
   python3 scripts/subset_font.py
   ```

<br>

## 🧪 回归测试

游戏本身**没有运行时依赖，也不需要构建**。Node.js 和 Playwright 只是开发时用的工具，用来测试真实浏览器里的输入、画布和 DOM 行为：

```bash
npm ci
npx playwright install --with-deps chromium
npm test                  # 浏览器测试
npm run test:font         # 字体裁剪测试（仅用 Python 标准库）
```

浏览器测试覆盖游戏规则、键盘和指针输入、暂停与消行的状态切换、损坏的存储数据、离线 `file://` 启动、响应式布局，以及固定种子的随机操作序列。

默认使用 Chromium。CI 会在 Chromium、Firefox 和 WebKit 上运行同一套测试，你在本地也可以这样做：

```bash
npx playwright install --with-deps chromium firefox webkit
npm test
YT_BROWSER=firefox npm test
YT_BROWSER=webkit npm test
```

<br>

## 🤗 参与贡献

欢迎任何形式的贡献！
- **问题反馈与功能建议**：请到 [GitHub Issues](https://github.com/lingyicute/YiTetris/issues) 提交。
- **Pull Request**：请保持单文件、零依赖的原则，并与现有代码风格保持一致。
- **翻译**：界面目前只有简体中文，欢迎贡献多语言支持层和各语言的文案。

<br>

## 📄 许可证

本项目以 AGPL-3.0 协议许可。

```text
Copyright (C) 2026 lingyicute <li@92li.uk>

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program. If not, see <https://www.gnu.org/licenses/>.
```
