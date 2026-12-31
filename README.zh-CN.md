<p align="center">
  <img src="assets/icon_tork.png" width="76" alt="Tork" />
</p>

<h1 align="center">Tork</h1>

<p align="center">
  适用于 Windows、macOS 与 Linux 的轻量、无边框桌面 Git 客户端。
</p>

<p align="center">
  <a href="https://github.com/SeOne-Labs/tork/releases/latest"><img src="https://img.shields.io/github/v/release/SeOne-Labs/tork?label=release&color=3B82F6&style=flat" alt="最新版本" /></a>
  <a href="https://github.com/SeOne-Labs/tork/releases"><img src="https://img.shields.io/github/downloads/SeOne-Labs/tork/total?label=downloads&color=00EBC4&style=flat" alt="总下载量" /></a>
  <a href="https://github.com/SeOne-Labs/tork/releases"><img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-555555?style=flat" alt="支持平台" /></a>
  <a href="https://github.com/SeOne-Labs/tork/stargazers"><img src="https://img.shields.io/github/stars/SeOne-Labs/tork?style=flat" alt="GitHub stars" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Freeware%20%7C%20Proprietary-555555?style=flat" alt="License" /></a>
  <a href="https://buymeacoffee.com/xseone"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00?logo=buymeacoffee&logoColor=000000&style=flat" alt="Buy Me a Coffee" /></a>
</p>

<p align="center">
  <a href="README.md">English</a> &middot;
  <a href="README.id.md">Indonesia</a> &middot;
  <strong>中文</strong> &middot;
  <a href="DOCS.md">文档</a> &middot;
  <a href="MCP.md">MCP 服务</a> &middot;
  <a href="ROADMAP.md">路线图</a> &middot;
  <a href="SECURITY.md">安全</a>
</p>

---

## 界面截图

<table>
  <tr>
    <th width="50%">深色主题（提交图）</th>
    <th width="50%">浅色主题（提交图）</th>
  </tr>
  <tr>
    <td><img src="assets/screenshot-dark.png" alt="Tork 深色主题提交图" /></td>
    <td><img src="assets/screenshot-light.png" alt="Tork 浅色主题提交图" /></td>
  </tr>
</table>

<p align="center">
  <img src="assets/screenshot-changes.png" alt="Tork 本地更改与逐行暂存" width="92%" />
  <br />
  <sub>Local Changes：支持代码段与逐行暂存</sub>
</p>

---

## 下载

官方安装包发布在 [GitHub Releases](https://github.com/SeOne-Labs/tork/releases/latest)。

| 平台 | 架构 | 格式 | 文件 | 状态 |
| --- | --- | --- | --- | --- |
| **Windows** | x64 | NSIS Setup | `Tork_1.0.3_x64-setup.exe` | 已提供 |
| **Windows** | x64 | MSI | `Tork_1.0.3_x64_en-US.msi` | 已提供 |
| **macOS** | Apple Silicon (`aarch64`) | DMG | `Tork_1.0.3_aarch64.dmg` | 已提供 |
| **macOS** | Intel (`x86_64`) | DMG | `Tork_1.0.3_x64.dmg` | 已提供 |
| **Linux** | x64 | AppImage | `Tork_1.0.3_amd64.AppImage` | 已提供 |
| **Linux** | x64 | Debian/Ubuntu | `Tork_1.0.3_amd64.deb` | 已提供 |
| **Linux** | x64 | Fedora/RHEL | `Tork-1.0.3-1.x86_64.rpm` | 已提供 |

> **提示：** 当前安装包暂未进行代码签名。在 Windows 上首次启动时可能会出现 SmartScreen 提示。安装前请核对 SHA-256 校验和。

## 自动更新

在 Windows、macOS 和 Linux AppImage 上，Tork 启动时及每六小时检查一次已签名的更新并在后台下载。请先保存工作，再确认安装并重启。全新安装默认开启此功能，升级时保留原有设置。若之前已关闭，请在设置中启用自动检查。DEB 和 RPM 用户请手动安装最新软件包。

## 系统要求

- **Windows：** Windows 10 / 11 (x64)
- **macOS：** macOS 11+（Apple Silicon 或 Intel）
- **Linux：** 带 WebKitGTK 4.1 的现代 x64 发行版（`AppImage`、`.deb` 或 `.rpm`）
- **Git：** 已安装并加入 `PATH`（[git-scm.com](https://git-scm.com/downloads)）

## 核心功能

### 提交图与历史记录
- 虚拟化提交图，支持增量加载与布局缓存
- 点击侧边栏分支即可定位到最新提交
- 多选提交（`Ctrl` / `Shift`）进行两版对比或批量 Cherry-pick / Revert
- 支持按提交信息、作者、哈希、文件与 Reflog 搜索
- 右键即可查看文件历史（`--follow`）与 Git Blame

### 工作区、Diff 与暂存
- 清晰的已暂存与未暂存文件视图
- 支持按代码段（hunk）与逐行暂存、取消暂存和丢弃更改
- 支持统一（Unified）与分栏（Split）Diff 布局、空白字符显示与自动换行
- 内置图片 Diff 查看器
- 提交模板与可选签名提交（`-S`）

### 分支、远程、标签与 Stash
- 创建、重命名、切换、合并、压缩合并（squash）与快进（fast-forward）分支
- 拖拽分支到当前分支以选择 Merge 或 Rebase
- 置顶与过滤分支、远程与标签（针对大型仓库优化）
- Stash 管理器，在 Apply、Pop 或 Drop 前预览文件与 Diff
- 链接工作树（Worktree）管理，可直接作为标签页打开

### 变基、冲突与恢复
- 交互式 Rebase 预览，支持 reword、fixup、squash、排序与 drop
- 三栏冲突编辑器（`Current`、`Result`、`Incoming`），支持按冲突块解决
- 基于 Reflog 的撤销与重做，自动创建备份分支
- 内置 Git Bisect 流程（`Good`、`Bad`、`Skip`、`Reset`）

### 工作区与效率
- 持久化多仓库标签页，支持置顶与拖拽排序
- 命令面板（`Ctrl+Shift+P`）
- 每个仓库独立的集成终端（切换标签页保持会话）
- Git 操作日志，记录操作名称、耗时与结果
- 实时文件监控，自动检测外部编辑与 CLI 变更
- 后台 `fetch`、`pull`、`push`、`clone`，支持进度与取消
- 按仓库保存面板布局，支持打开外部编辑器与终端

### 主题与个性化
- 四种无边框主题：**Light**、**Dark**、**Acrylic**、**Glass**
- 可自定义强调色、透明度、界面/代码字体、字号与缩放
- 可自定义快捷键（详见 [DOCS.md](DOCS.md)）
- 支持 HTTP、HTTPS 与 SOCKS5 Git 代理

### AI 与 MCP 集成
- 内置 AI 助手面板与可选冲突解释（仅在用户确认后发送上下文）
- 本地 MCP 服务模式（`tork --mcp`），默认只读并支持写入前审批（详见 [MCP.md](MCP.md)）

## 校验下载文件

将安装包校验和与发布说明或 `SHA256SUMS.txt` 进行对比。

**Windows (PowerShell):**
```powershell
Get-FileHash -Algorithm SHA256 .\Tork_1.0.3_x64-setup.exe
```

**macOS:**
```sh
shasum -a 256 Tork_1.0.3_*.dmg
```

**Linux:**
```sh
sha256sum Tork_1.0.3_*
```

## 文档

- [使用指南（`DOCS.md`）](DOCS.md) — 常用工作流、快捷键、主题与故障排查
- [MCP 服务（`MCP.md`）](MCP.md) — 通过 `tork --mcp` 接入外部 AI Agent
- [路线图（`ROADMAP.md`）](ROADMAP.md) — 当前范围与后续计划
- [安全（`SECURITY.md`）](SECURITY.md) — 私密漏洞报告方式

## 支持 Tork

如果 Tork 提升了你的日常 Git 效率，欢迎支持后续开发与代码签名证书：

<p>
  <a href="https://www.buymeacoffee.com/xseone">
    <img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=%E2%98%95&slug=xseone&button_colour=FFDD00&font_colour=000000&font_family=Inter&outline_colour=000000&coffee_colour=ffffff" alt="Buy me a coffee" height="40" />
  </a>
  &nbsp;
  <a href="https://saweria.co/xseone">
    <img src="https://img.shields.io/badge/Saweria-QRIS%20%2F%20IDR-FAAD14?style=for-the-badge&labelColor=18181B" alt="Support via Saweria" height="40" />
  </a>
</p>

- **全球（银行卡 / PayPal）：** [buymeacoffee.com/xseone](https://buymeacoffee.com/xseone)
- **印尼（QRIS / 电子钱包）：** [saweria.co/xseone](https://saweria.co/xseone)

## 许可证

Tork 由 SeOne Labs 以 **免费专有软件（Freeware / Proprietary）** 形式发布，可免费用于个人与商业用途。源代码为私有，未经许可不得重新分发、重新打包或逆向工程。完整条款请见 [LICENSE](LICENSE)。

## 说明

- 本仓库仅用于发布 **官方安装包与文档**，源代码为私有且不在此处公开。
- 欢迎通过 [GitHub Issues](https://github.com/SeOne-Labs/tork/issues) 反馈问题或建议。
