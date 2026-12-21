# Tork User Guide

[Back to Tork](README.md) &middot; [Indonesia](README.id.md) &middot; [中文](README.zh-CN.md)

## Requirements

- **Windows:** Windows 10 or 11 (x64)
- **macOS:** macOS 11+ (Apple Silicon or Intel)
- **Linux:** Modern x64 distribution with WebKitGTK 4.1 (`AppImage`, `.deb`, or `.rpm`)
- **Git:** Installed and accessible in `PATH` ([git-scm.com](https://git-scm.com/downloads))

## Getting Started

1. Download the installer for your platform from [GitHub Releases](https://github.com/SeOne-Labs/tork/releases/latest).
2. Verify the SHA-256 checksum against the release notes or `SHA256SUMS.txt`.
3. Install and launch Tork.
4. Click **Open Repository** (`Ctrl+O`), **Clone Repository**, or **Initialize Repository**.

## Core Workflows

### Commit Graph & History
- Open **All Commits** from the left sidebar to browse the virtualized commit graph.
- Click a branch in the sidebar to focus its latest commit in the graph.
- Use `Ctrl+Click` or `Shift+Click` to select multiple commits, then right-click to **Compare** two revisions or run batch **Cherry-pick** / **Revert**.
- Right-click any file in Commit Detail to open **File History** (`--follow`) or **Git Blame**.
- Use the search bar (`Ctrl+F`) to filter by **Message**, **Author**, **Hash**, **File**, or **Reflog**.

### Local Changes & Partial Staging
- Open **Local Changes** to view unstaged and staged files.
- Switch between **Unified** and **Split** diff layouts in Settings or the diff viewer.
- Stage, unstage, or discard individual hunks and lines without modifying the rest of the file.
- Preview changed images directly inside the built-in image diff viewer.
- Configure a default commit message template and optional GPG/SSH commit signing (`-S`) under **Settings → Commit**.

### Branches, Tags, Remotes & Stashes
- Pin frequently used branches and filter large branch/remote lists from the sidebar search box.
- Drag a branch onto the currently checked-out branch to choose **Merge** or **Rebase**.
- Preview stash files and diffs before running **Apply**, **Pop**, or **Drop**.
- Manage linked Git worktrees and open any worktree directly as a repository tab.

### Rebase, Conflicts & Recovery
- Open **Rebase** in the toolbar to preview and edit a linear range with **reword**, **fixup**, **squash**, reorder, and **drop**.
- Use the 3-panel **Conflict Resolver** (**Current**, **Result**, **Incoming**) to resolve conflicts block by block.
- Open **Tools → Undo / Reflog** to restore a previous state safely with an automatic backup branch before moving `HEAD`.
- Open **Tools → Bisect** to step through **Good**, **Bad**, **Skip**, and **Reset**.

### Integrated Terminal & Activity Log
- Open **Terminal** (`Ctrl+Shift+T`) to run commands inside the active repository. Terminal sessions stay alive when switching tabs.
- Open **Activity Log** (`Ctrl+Shift+L`) to inspect Git operation names, durations, and outcomes.

## Keyboard Shortcuts

Default bindings can be customized under **Settings → Shortcuts**:

| Action | Default Shortcut |
| --- | --- |
| Command Palette | `Ctrl+Shift+P` |
| Open Repository | `Ctrl+O` |
| Find Repository | `Ctrl+K` |
| Search History | `Ctrl+F` |
| Integrated Terminal | `Ctrl+Shift+T` |
| Activity Log | `Ctrl+Shift+L` |
| Close Work Tab | `Ctrl+W` |
| Settings | `Ctrl+,` |
| Reset Zoom | `Ctrl+0` |
| Zoom In / Out | `Ctrl++` / `Ctrl+-` |

## Themes & Appearance

Open **Settings → Appearance** to switch between **Light**, **Dark**, **Acrylic**, and **Glass** themes, pick an accent color, adjust transparency, select UI and code fonts, and set interface zoom.

## Network & Proxy

Configure HTTP, HTTPS, or SOCKS5 proxies without embedded credentials under **Settings → Git & network**. Leave the field empty to follow your standard Git configuration.

## Troubleshooting

- **"Git not found":** Install Git and confirm `git --version` works in your terminal, then restart Tork.
- **Windows SmartScreen prompt:** Current builds are unsigned. Confirm the installer matches the published SHA-256 checksum before proceeding.
- **Updates:** In-app signed auto-updates are disabled in unsigned builds. Download newer releases from [GitHub Releases](https://github.com/SeOne-Labs/tork/releases/latest).
- **Support & bugs:** Open an issue at [github.com/SeOne-Labs/tork/issues](https://github.com/SeOne-Labs/tork/issues).
