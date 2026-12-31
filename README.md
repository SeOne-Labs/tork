<p align="center">
  <img src="assets/icon_tork.png" width="76" alt="Tork" />
</p>

<h1 align="center">Tork</h1>

<p align="center">
  Fast, borderless desktop Git client for Windows, macOS, and Linux.
</p>

<p align="center">
  <a href="https://github.com/SeOne-Labs/tork/releases/latest"><img src="https://img.shields.io/github/v/release/SeOne-Labs/tork?label=release&color=3B82F6&style=flat" alt="Latest Release" /></a>
  <a href="https://github.com/SeOne-Labs/tork/releases"><img src="https://img.shields.io/github/downloads/SeOne-Labs/tork/total?label=downloads&color=00EBC4&style=flat" alt="Total Downloads" /></a>
  <a href="https://github.com/SeOne-Labs/tork/releases"><img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-555555?style=flat" alt="Supported Platforms" /></a>
  <a href="https://github.com/SeOne-Labs/tork/stargazers"><img src="https://img.shields.io/github/stars/SeOne-Labs/tork?style=flat" alt="GitHub stars" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Freeware%20%7C%20Proprietary-555555?style=flat" alt="License" /></a>
  <a href="https://buymeacoffee.com/xseone"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00?logo=buymeacoffee&logoColor=000000&style=flat" alt="Buy Me a Coffee" /></a>
</p>

<p align="center">
  <strong>English</strong> &middot;
  <a href="README.id.md">Indonesia</a> &middot;
  <a href="README.zh-CN.md">中文</a> &middot;
  <a href="DOCS.md">Docs</a> &middot;
  <a href="MCP.md">MCP Server</a> &middot;
  <a href="ROADMAP.md">Roadmap</a> &middot;
  <a href="SECURITY.md">Security</a>
</p>

---

## Screenshots

<table>
  <tr>
    <th width="50%">Dark Theme (Commit Graph)</th>
    <th width="50%">Light Theme (Commit Graph)</th>
  </tr>
  <tr>
    <td><img src="assets/screenshot-dark.png" alt="Tork dark theme commit graph" /></td>
    <td><img src="assets/screenshot-light.png" alt="Tork light theme commit graph" /></td>
  </tr>
</table>

<p align="center">
  <img src="assets/screenshot-changes.png" alt="Tork local changes and line-level staging" width="92%" />
  <br />
  <sub>Local Changes with hunk and line-level staging</sub>
</p>

---

## Download

Official installers are published under [GitHub Releases](https://github.com/SeOne-Labs/tork/releases/latest).

| Platform | Architecture | Format | File | Status |
| --- | --- | --- | --- | --- |
| **Windows** | x64 | NSIS Setup | `Tork_1.0.3_x64-setup.exe` | Available |
| **Windows** | x64 | MSI | `Tork_1.0.3_x64_en-US.msi` | Available |
| **macOS** | Apple Silicon (`aarch64`) | DMG | `Tork_1.0.3_aarch64.dmg` | Available |
| **macOS** | Intel (`x86_64`) | DMG | `Tork_1.0.3_x64.dmg` | Available |
| **Linux** | x64 | AppImage | `Tork_1.0.3_amd64.AppImage` | Available |
| **Linux** | x64 | Debian/Ubuntu | `Tork_1.0.3_amd64.deb` | Available |
| **Linux** | x64 | Fedora/RHEL | `Tork-1.0.3-1.x86_64.rpm` | Available |

> **Note:** Current installers are unsigned. On Windows, SmartScreen may prompt on first launch. Verify checksums before installing.

## Automatic updates

On Windows, macOS and Linux AppImage, Tork checks for signed updates at startup and every six hours. Downloads run in the background. Review the prompt and save your work before confirming installation and restart. New installations enable this by default. Existing preferences are preserved. Enable automatic checks in Settings if previously disabled. For DEB and RPM, install the latest package manually.

## Requirements

- **Windows:** Windows 10 / 11 (x64)
- **macOS:** macOS 11+ (Apple Silicon or Intel)
- **Linux:** Modern x64 distribution with WebKitGTK 4.1 (`AppImage`, `.deb`, or `.rpm`)
- **Git:** Installed and available in `PATH` ([git-scm.com](https://git-scm.com/downloads))

## Features

### Commit Graph & History
- Virtualized commit graph with incremental loading and cached layout
- Click a branch in the sidebar to focus its latest commit
- Multi-select commits (`Ctrl` / `Shift`) to compare two revisions or run batch cherry-pick / revert
- Search by message, author, hash, file, or reflog
- File History (`--follow`) and Git Blame from the context menu

### Working Tree, Diff & Staging
- Staged and unstaged file views with clear status indicators
- Partial stage, unstage, and discard at hunk and line level
- Unified and split diff layouts with optional whitespace markers and line wrapping
- Built-in image diff viewer
- Commit message template and optional commit signing (`-S`)

### Branches, Remotes, Tags & Stashes
- Create, rename, checkout, merge, squash merge, and fast-forward branches
- Drag a branch onto the active branch to merge or rebase
- Pin and filter branches, remotes, and tags (designed for large repositories)
- Stash Manager with full file and diff preview before Apply, Pop, or Drop
- Linked Git worktree management (open worktrees directly as tabs)

### Rebase, Conflicts & Recovery
- Interactive rebase preview with reword, fixup, squash, reorder, and drop
- Three-panel Conflict Resolver (`Current`, `Result`, `Incoming`) with per-block resolution
- Undo and Redo via reflog with automatic backup branch creation
- Built-in Git Bisect workflow (`Good`, `Bad`, `Skip`, `Reset`)

### Workspace & Productivity
- Persistent multi-repository tabs with pinning and drag-and-drop reordering
- Command Palette (`Ctrl+Shift+P`)
- Integrated terminal per repository (stays alive while switching tabs)
- Git Activity Log tracking operation name, duration, and result
- Real-time file watcher for external edits and CLI changes
- Background `fetch`, `pull`, `push`, and `clone` with progress and cancel support
- Per-repository panel layout persistence and external editor / terminal launchers

### Themes & Customization
- Four borderless themes: **Light**, **Dark**, **Acrylic**, and **Glass**
- Customizable accent color, transparency, UI / code fonts, code size, and zoom
- Customizable keyboard shortcuts (see [DOCS.md](DOCS.md))
- HTTP, HTTPS, and SOCKS5 proxy configuration for Git network operations

### AI & MCP Integration
- Built-in AI assistant panel and optional conflict explanation (sent only after confirmation)
- Local MCP server mode (`tork --mcp`) with read-only tools and approval-gated write tools (see [MCP.md](MCP.md))

## Verify Download

Compare the installer checksum against the release notes or `SHA256SUMS.txt`.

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

## Documentation

- [User Guide (`DOCS.md`)](DOCS.md) — workflows, shortcuts, themes, and troubleshooting
- [MCP Server (`MCP.md`)](MCP.md) — running `tork --mcp` with external AI agents
- [Roadmap (`ROADMAP.md`)](ROADMAP.md) — current scope and planned improvements
- [Security (`SECURITY.md`)](SECURITY.md) — private vulnerability reporting

## Support Tork

If Tork helps your daily Git workflow, you can support ongoing development and code-signing certificates:

<p>
  <a href="https://www.buymeacoffee.com/xseone">
    <img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=%E2%98%95&slug=xseone&button_colour=FFDD00&font_colour=000000&font_family=Inter&outline_colour=000000&coffee_colour=ffffff" alt="Buy me a coffee" height="40" />
  </a>
  &nbsp;
  <a href="https://saweria.co/xseone">
    <img src="https://img.shields.io/badge/Saweria-QRIS%20%2F%20IDR-FAAD14?style=for-the-badge&labelColor=18181B" alt="Support via Saweria" height="40" />
  </a>
</p>

- **Global (Card / PayPal):** [buymeacoffee.com/xseone](https://buymeacoffee.com/xseone)
- **Indonesia (QRIS / E-Wallet):** [saweria.co/xseone](https://saweria.co/xseone)

## License

Tork is distributed as **Freeware (Proprietary)** by SeOne Labs. Free for personal and commercial use; source code is private and may not be redistributed, repackaged, or reverse engineered. See [LICENSE](LICENSE) for full terms.

## Notes

- This repository distributes **official releases, installers, and documentation only**. Source code is private and not published here.
- Report bugs or feedback in [GitHub Issues](https://github.com/SeOne-Labs/tork/issues).
