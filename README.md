<div align="center">

<img src="./assets/logo.png" width="96" alt="Skillkit" />

# Skillkit — AI Agent 工具的 Skills，一处搞定

macOS 桌面应用 · 统一管理 Claude Code / Codex / Cursor / Trae 的 skills

</div>

> 把散落在各工具目录里的 skill 统一管起来：发现、安装、分享，全部在本地完成。

![我的 Skill](./assets/skillkit-my.png)

## 它解决什么问题

每个 AI 编程工具都有自己的 skills 目录，路径各不相同；装一个 skill 要翻路径、git clone、手动复制；装多了根本记不清哪个在哪、什么版本。Skillkit 把这些事一次解决：

- 🔍 **统一查看** —— 自动扫描所有工具的全部 skills 目录，跨工具筛选、搜索
- 📦 **一键安装** —— 分享短链 / GitHub 仓库 / 本地 zip，三种方式
- 🔗 **短链分享** —— 把任意 skill 打包成一条短链，他人点开即可安装

## 下载安装

1. 前往 [Releases](https://github.com/robotbird/skillkit/releases) 下载最新版 `.dmg`
2. 打开 dmg，把 **Skillkit** 拖到「应用程序」
3. 首次启动：因未签名，**右键 → 「打开」** 放行 Gatekeeper（之后双击即可）

> 目前仅提供 macOS（Apple Silicon）版本。数据全部存在本地，Skillkit 不复制、不上传你的 skills。

## 支持的 AI 工具

| 工具 | skills 目录 |
|---|---|
| Claude Code | `~/.claude/skills` |
| Codex | `~/.codex/skills` |
| Cursor | `~/.cursor/skills` |
| Trae | `~/.trae/skills` |

Skillkit 会自动识别这些目录并管理其中的 skill（Trae 的内置 skill 会标记为不可卸载）。

## 核心功能

### 1. 我的 Skill

自动扫描全部工具的 skills 目录，统一呈现：

- 按工具筛选（Claude / Codex / Cursor / Trae）、关键词搜索
- 网格 / 列表视图切换
- 单个**卸载**、**复制到其他工具**、**在 Finder 中显示**
- 一键**生成分享短链**

### 2. 个性化推荐

收录海量 skill，按你使用的工具筛选、关键词搜索，把合用的 skill 推到你面前。官方来源（`anthropics` / `vercel-labs` / `microsoft`）会有标记，点「安装」即可。

### 3. 安装 Skill

![安装 Skill](./assets/skillkit-install.png)

三种安装方式：

- **分享链接** —— 粘贴 `https://skillkit.net/share/xxxxxx` 或裸短链 ID
- **GitHub** —— `owner/repo`、完整仓库链接、或 `tree` 子目录链接均可
- **上传压缩包** —— 选择本地 `.zip`（zip 内需含一个带 `SKILL.md` 的目录）

安装时会弹窗选择要安装到哪些工具，可多选；某个工具失败不影响其他工具。

### 4. 分享 Skill

在「我的 Skill」里对任意已装 skill 点「分享」，会把它打包上传，得到一条短链：

```
https://skillkit.net/share/xxxxxx
```

- **6 位**短链、单个 skill ≤ **4MB**、**7 天**自动过期
- 任何人凭链接即可安装，无需账号

**分享页**（打开短链看到）提供：

- **从 Skillkit 打开** —— 点击唤起本地 Skillkit 客户端，选择目标工具后直接安装（需已安装客户端）
- **下载压缩包** —— 直接下载该 skill 的 zip
- **分享到 X / Twitter** —— 一键发推，链接附带预填文案
- **复制链接** —— 复制短链到剪贴板

> 分享页支持深 / 浅主题（跟随系统）；链接在 X / Slack / iMessage / 微信 里会渲染成**带图卡片预览**（Open Graph + Twitter Card）。

### 5. skillkit:// 深链一键安装

在浏览器打开任意分享页，点「**从 Skillkit 打开**」：

1. 系统唤起 Skillkit 客户端并聚焦
2. 自动切到「安装 Skill」、预填短链、弹出工具选择器
3. 选好目标工具 → 安装完成，「我的 Skill」自动刷新

未安装客户端时，可改用「下载压缩包」或「复制链接」手动安装。

## 数据与隐私

- **skills 仍在各工具自己的目录**（`~/.claude/skills` 等），Skillkit 不搬迁、不复制
- 应用数据存在 `~/Library/Application Support/skillkit/`（SQLite，WAL 模式）
- 仅在你主动点「分享」时才会上传；分享内容是公开短链，7 天后自动过期

## 常见问题

**只支持 macOS 吗？**
目前仅 macOS（Apple Silicon）。底层基于 Electron，未来可扩展到 Windows / Linux。

**安装 skill 安全吗？**
skill 来自公开仓库、分享链接或本地上传。Skillkit 只负责拉取并解压到对应目录，**不执行 skill 内容**。是否信任某个 skill，取决于它的来源仓库。

**分享的 skill 会被谁看到？**
分享链接是**公开**的——任何人凭链接即可访问并安装，7 天后自动过期。请勿分享包含敏感信息的 skill。

**「从 Skillkit 打开」没反应？**
确认已安装 Skillkit 并至少启动过一次（让系统注册 `skillkit://` 协议）。仍不行可改用「下载压缩包」+「安装 Skill」→「上传压缩包」。

## 相关链接

- 主仓库 / 源码：<https://github.com/robotbird/skillkit>
- 下载：<https://github.com/robotbird/skillkit/releases>
- 官网：<https://skillkit.net>

---

© 2026 Skillkit · 开源项目
