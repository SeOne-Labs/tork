<p align="center">
  <img src="assets/icon_tork.png" alt="Tork logo" width="84" />
</p>

<h1 align="center">Tork</h1>

<p align="center">
  Fast, borderless desktop Git client for Windows, macOS, and Linux.<br />
  Built by <strong>SeOne Labs</strong>.
</p>

<p align="center">
  <a href="https://github.com/SeOne-Labs/tork/releases/latest">
    <img src="https://img.shields.io/github/v/release/SeOne-Labs/tork?label=release&color=3B82F6&style=flat" alt="Latest Release" />
  </a>
  <a href="https://github.com/SeOne-Labs/tork/releases">
    <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-555555?style=flat" alt="Supported Platforms" />
  </a>
  <a href="https://buymeacoffee.com/xseone">
    <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00?logo=buymeacoffee&logoColor=000000&style=flat" alt="Buy Me a Coffee" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/SeOne-Labs/tork/releases/latest"><strong>Download Latest Release</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#features">Features</a>
  &nbsp;&middot;&nbsp;
  <a href="#verify-download">Verify Download</a>
  &nbsp;&middot;&nbsp;
  <a href="#support-tork">Support</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/SeOne-Labs/tork/issues">Report an Issue</a>
</p>

---

## Download

Official installers are published under [GitHub Releases](https://github.com/SeOne-Labs/tork/releases/latest).

| Platform | Architecture | Format | Status |
| --- | --- | --- | --- |
| **Windows** | x64 | `Tork_1.0.1_x64-setup.exe` (NSIS) | Available |
| **Windows** | x64 | `.msi` | Built via CI |
| **macOS** | Apple Silicon (`aarch64`) | `.dmg` | Built via CI |
| **macOS** | Intel (`x86_64`) | `.dmg` | Built via CI |
| **Linux** | x64 | `.AppImage`, `.deb`, `.rpm` | Built via CI |

> **Note:** Current local Windows builds are unsigned, so Windows SmartScreen may show a prompt on first launch. Always verify installer integrity using the published SHA-256 checksum.

---

## Features

### Commit Graph & History
- Virtualized commit graph with incremental loading and cached layout
- Click any branch in the sidebar to focus its latest commit
- Multi-select commits (`Ctrl` / `Shift`) to compare two revisions or run batch cherry-pick / revert
- Copy single or multiple commit hashes
- Search history by message, author, hash, file, or reflog
- File History (`--follow`) and Git Blame directly from the context menu

### Working Tree, Diff & Staging
- Clear staged and unstaged file lists with working tree status badges
- Partial stage, unstage, and discard at hunk and line level
- Unified and split diff layouts with optional whitespace markers and line wrapping
- Built-in image diff viewer
- Commit message template and optional commit signing (`-S`)

### Branches, Remotes, Tags & Stashes
- Create, rename, checkout, merge, squash merge, and fast-forward branches
- Drag a branch onto the active branch to merge or rebase
- Pin and filter branches, remotes, and tags (designed to stay responsive on large repositories)
- Stash Manager with full file and diff preview before Apply, Pop, or Drop
- Remotes, tags, and linked Git worktree management (open worktrees as tabs)

### Rebase, Conflicts & Recovery
- Interactive rebase preview with reword, fixup, squash, reorder, and drop
- Three-panel Conflict Resolver (`Current`, `Result`, `Incoming`) with per-block resolution
- Undo and Redo via reflog with automatic backup branch creation before history recovery
- Built-in Git Bisect workflow (`Good`, `Bad`, `Skip`, `Reset`)

### Workspace & Productivity
- Persistent multi-repository tabs with pinning and drag-and-drop reordering
- Command Palette (`Ctrl+Shift+P`) for quick keyboard navigation
- Integrated terminal per repository (stays alive while switching tabs)
- Git Activity Log tracking operation name, duration, and result
- Real-time file watcher for external edits and CLI changes
- Background `fetch`, `pull`, `push`, and `clone` with progress and cancel support
- Per-repository panel layout persistence and external editor / terminal launchers

### Themes & Customization
- Four borderless themes: **Light**, **Dark**, **Acrylic**, and **Glass**
- Customizable accent color, transparency level, UI / code fonts, code size, and zoom
- Configurable keyboard shortcuts (including Terminal, Activity Log, Command Palette, Settings, and Search)
- HTTP, HTTPS, and SOCKS5 proxy configuration for Git network operations

### AI & MCP Support
- Built-in AI assistant panel and optional conflict explanation (sent only after confirmation)
- Local MCP server mode (`tork --mcp`) exposing read-only repository tools and approval-gated write tools

---

## Requirements

- **Windows:** Windows 10 / 11 (x64)
- **macOS:** macOS 11+ (Apple Silicon or Intel)
- **Linux:** Modern x64 distribution with WebKitGTK 4.1 (`AppImage`, `.deb`, or `.rpm`)
- **Git:** Installed and available in `PATH` ([git-scm.com](https://git-scm.com/downloads))

---

## Verify Download

Compare the file checksum against the SHA-256 value published in the release notes (or `SHA256SUMS.txt` when attached).

**Windows (PowerShell):**
```powershell
Get-FileHash -Algorithm SHA256 .\Tork_1.0.1_x64-setup.exe
```

**macOS:**
```sh
shasum -a 256 Tork_1.0.1_*.dmg
```

**Linux:**
```sh
sha256sum Tork_1.0.1_*
```

---

## Support Tork

If Tork helps your daily Git workflow, you can support ongoing development and maintenance:

<p>
  <a href="https://www.buymeacoffee.com/xseone">
    <img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=%E2%98%95&slug=xseone&button_colour=FFDD00&font_colour=000000&font_family=Inter&outline_colour=000000&coffee_colour=ffffff" alt="Buy me a coffee" height="40" />
  </a>
</p>

Or visit [buymeacoffee.com/xseone](https://buymeacoffee.com/xseone).

---

## Notes

- This repository distributes **official releases and installers only**. Source code is private and not published here.
- Bug reports and feature requests are welcome in [GitHub Issues](https://github.com/SeOne-Labs/tork/issues).
