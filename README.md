# Hitomi Ayanami // 1-Bit DMG-01 Personal Digital Garden

一个基于初代 Game Boy（DMG-01）四阶豆绿色盘与 1-bit 像素图鉴美学构建的个人数字花园，用于记录生活轨迹、旅行足迹与日常志趣。

## 特性概览

- **1-Bit 像素与 DMG-01 视觉规范**：采用经典的 `#9bbc0f` / `#8bac0f` / `#306230` / `#0f380f` 四阶豆绿配色与宝可梦双线对话框边框；1-bit 棋盘格抖动点阵仅用于外投影与分割线，保证正文的清晰度与高对比度阅读体验。
- **零依赖单文件架构**：全部 HTML、CSS 与原生 JavaScript 均内聚于单个 `index.html` 中，无需构建工具或第三方依赖，开箱即用。
- **双模交互体验**：
  - 支持鼠标点击与移动端触控交互。
  - 支持键盘方向键操作（`←` / `→` 切换一级目录，`↑` / `↓` 移动条目聚焦，`Enter` / `Space` 展开详情或切换底部随笔）。
  - 右上角内置默认静音的 `SFX` 8-bit 方波反馈音效开关。

## 内容结构

1. **01. 轨迹 (`TRAJECTORY`)**：以垂直 1-bit 时间轴串联从天津、新西兰怀卡托到上海的生活与研究阶段，点击任意节点可展开阶段注脚。
2. **02. 足迹 (`MAP LOGS`)**：基于个人地图标记整理的低密度旅行档案（涵盖关西、濑户内与九州、新西兰及长三角），支持按地区标签筛选。
3. **03. 志趣 (`ABOUT ME`)**：以宝可梦图鉴条目形式归纳日常实验研究、地方铁道慢步调漫游与桌面微缩观察。

## 部署与自定义

### 部署到 GitHub Pages

1. 将仓库中的 `index.html` 推送至你的 GitHub Pages 仓库（例如 `<username>.github.io`）的 `main` 分支根目录。
2. 进入仓库的 **Settings → Pages**，在 **Build and deployment** 下选择 **Deploy from a branch**，分支选 `main`、目录选 `/ (root)` 并保存。
3. 等待片刻即可通过 `https://<username>.github.io` 访问。

### 日常修改内容

所有文案与数据均集中在 `index.html` 内部，直接编辑即可：

- **个人名片与时间轴**：修改 HTML 中的 `.trainer-card` 与 `#timeline-list` 节点内容。
- **旅行足迹 (`MAP_LOGS`)**：在 `<script>` 标签顶部的 `MAP_LOGS` 数组中添加或编辑地点、地标标签（`pins`）与游记（`note`）。
- **个人志趣 (`ABOUT_ENTRIES`) & 底部随笔 (`FIELD_NOTES`)**：在对应的 `ABOUT_ENTRIES` 与 `FIELD_NOTES` 数组中增删条目即可。
