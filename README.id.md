<p align="center">
  <img src="assets/icon_tork.png" width="76" alt="Tork" />
</p>

<h1 align="center">Tork</h1>

<p align="center">
  Git client desktop yang cepat dan borderless untuk Windows, macOS, dan Linux.
</p>

<p align="center">
  <a href="https://github.com/SeOne-Labs/tork/releases/latest"><img src="https://img.shields.io/github/v/release/SeOne-Labs/tork?label=release&color=3B82F6&style=flat" alt="Rilis Terbaru" /></a>
  <a href="https://github.com/SeOne-Labs/tork/releases"><img src="https://img.shields.io/github/downloads/SeOne-Labs/tork/total?label=downloads&color=00EBC4&style=flat" alt="Total Unduhan" /></a>
  <a href="https://github.com/SeOne-Labs/tork/releases"><img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-555555?style=flat" alt="Platform" /></a>
  <a href="https://github.com/SeOne-Labs/tork/stargazers"><img src="https://img.shields.io/github/stars/SeOne-Labs/tork?style=flat" alt="GitHub stars" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Freeware%20%7C%20Proprietary-555555?style=flat" alt="Lisensi" /></a>
  <a href="https://buymeacoffee.com/xseone"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-FFDD00?logo=buymeacoffee&logoColor=000000&style=flat" alt="Buy Me a Coffee" /></a>
</p>

<p align="center">
  <a href="README.md">English</a> &middot;
  <strong>Indonesia</strong> &middot;
  <a href="README.zh-CN.md">中文</a> &middot;
  <a href="DOCS.md">Dokumentasi</a> &middot;
  <a href="MCP.md">MCP Server</a> &middot;
  <a href="ROADMAP.md">Peta Jalan</a> &middot;
  <a href="SECURITY.md">Keamanan</a>
</p>

---

## Screenshot

<table>
  <tr>
    <th width="50%">Tema Gelap (Commit Graph)</th>
    <th width="50%">Tema Terang (Commit Graph)</th>
  </tr>
  <tr>
    <td><img src="assets/screenshot-dark.png" alt="Tork tema gelap commit graph" /></td>
    <td><img src="assets/screenshot-light.png" alt="Tork tema terang commit graph" /></td>
  </tr>
</table>

<p align="center">
  <img src="assets/screenshot-changes.png" alt="Tork Local Changes dan staging per baris" width="92%" />
  <br />
  <sub>Local Changes dengan staging per hunk dan per baris</sub>
</p>

---

## Unduh

Installer resmi dipublikasikan melalui [GitHub Releases](https://github.com/SeOne-Labs/tork/releases/latest).

| Platform | Arsitektur | Format | File | Status |
| --- | --- | --- | --- | --- |
| **Windows** | x64 | NSIS Setup | `Tork_1.0.3_x64-setup.exe` | Tersedia |
| **Windows** | x64 | MSI | `Tork_1.0.3_x64_en-US.msi` | Tersedia |
| **macOS** | Apple Silicon (`aarch64`) | DMG | `Tork_1.0.3_aarch64.dmg` | Tersedia |
| **macOS** | Intel (`x86_64`) | DMG | `Tork_1.0.3_x64.dmg` | Tersedia |
| **Linux** | x64 | AppImage | `Tork_1.0.3_amd64.AppImage` | Tersedia |
| **Linux** | x64 | Debian/Ubuntu | `Tork_1.0.3_amd64.deb` | Tersedia |
| **Linux** | x64 | Fedora/RHEL | `Tork-1.0.3-1.x86_64.rpm` | Tersedia |

> **Catatan:** Installer saat ini belum ditandatangani (*unsigned*). Di Windows, SmartScreen mungkin menampilkan peringatan saat pertama kali dijalankan. Selalu verifikasi checksum sebelum menginstal.

## Pembaruan otomatis

Di Windows, macOS, dan Linux AppImage, Tork memeriksa pembaruan bertanda tangan saat dibuka dan setiap enam jam. Unduhan berjalan di latar belakang. Simpan pekerjaan sebelum menyetujui instalasi dan mulai ulang. Fitur ini aktif secara bawaan untuk instalasi baru. Pengaturan lama tetap berlaku. Aktifkan pemeriksaan otomatis di Pengaturan jika sebelumnya nonaktif. Untuk DEB dan RPM, pasang paket terbaru secara manual.

## Kebutuhan Sistem

- **Windows:** Windows 10 / 11 (x64)
- **macOS:** macOS 11+ (Apple Silicon atau Intel)
- **Linux:** Distribusi x64 modern dengan WebKitGTK 4.1 (`AppImage`, `.deb`, atau `.rpm`)
- **Git:** Sudah terpasang dan tersedia di `PATH` ([git-scm.com](https://git-scm.com/downloads))

## Fitur Utama

### Commit Graph & Riwayat
- Commit graph tervirtualisasi dengan incremental loading dan cache layout
- Klik branch di sidebar untuk langsung memfokuskan commit terbaru
- Multi-select commit (`Ctrl` / `Shift`) untuk membandingkan dua revisi atau cherry-pick / revert massal
- Pencarian berdasarkan pesan commit, author, hash, file, atau reflog
- File History (`--follow`) dan Git Blame langsung dari menu klik kanan

### Working Tree, Diff & Staging
- Daftar file unstaged dan staged dengan indikator status yang jelas
- Stage, unstage, dan discard sebagian per hunk maupun per baris
- Mode diff Unified dan Split dengan opsi penanda spasi dan line wrap
- Penampil diff gambar bawaan
- Template pesan commit dan opsi tanda tangan commit (`-S`)

### Branch, Remote, Tag & Stash
- Buat, ganti nama, checkout, merge, squash merge, dan fast-forward branch
- Tarik (drag) branch ke branch aktif untuk memilih Merge atau Rebase
- Sematkan (pin) dan filter branch, remote, serta tag (tetap ringan di repository besar)
- Stash Manager lengkap dengan preview file dan diff sebelum Apply, Pop, atau Drop
- Kelola Git worktree dan buka worktree langsung sebagai tab baru

### Rebase, Konflik & Pemulihan
- Preview interactive rebase dengan reword, fixup, squash, urutkan ulang, dan drop
- Conflict Resolver tiga panel (`Current`, `Result`, `Incoming`) per blok konflik
- Undo dan Redo berbasis reflog dengan pembuatan backup branch otomatis
- Alur Git Bisect bawaan (`Good`, `Bad`, `Skip`, `Reset`)

### Workspace & Produktivitas
- Tab multi-repository persisten dengan pin dan drag-and-drop urutan tab
- Command Palette (`Ctrl+Shift+P`)
- Terminal terintegrasi per repository (tetap aktif saat berpindah tab)
- Git Activity Log untuk memantau operasi, durasi, dan hasil
- File watcher real-time untuk mendeteksi perubahan dari luar Tork
- Background `fetch`, `pull`, `push`, dan `clone` dengan progress dan tombol batal
- Penyimpanan ukuran panel per repository serta peluncur editor/terminal eksternal

### Tema & Kustomisasi
- Empat tema borderless: **Light**, **Dark**, **Acrylic**, dan **Glass**
- Pilihan warna aksen, transparansi, font UI / kode, ukuran kode, dan zoom
- Pengaturan shortcut keyboard (lihat [DOCS.md](DOCS.md))
- Konfigurasi proxy HTTP, HTTPS, dan SOCKS5 untuk operasi jaringan Git

### Integrasi AI & MCP
- Panel asisten AI dan opsi penjelasan konflik (dikirim hanya setelah konfirmasi pengguna)
- Mode server MCP lokal (`tork --mcp`) dengan tool read-only dan tool tulis dengan persetujuan (lihat [MCP.md](MCP.md))

## Verifikasi Unduhan

Bandingkan checksum file dengan nilai SHA-256 pada catatan rilis atau `SHA256SUMS.txt`.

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

## Dokumentasi

- [Panduan Pengguna (`DOCS.md`)](DOCS.md) — alur kerja, shortcut, tema, dan pemecahan masalah
- [MCP Server (`MCP.md`)](MCP.md) — menjalankan `tork --mcp` dengan agen AI eksternal
- [Peta Jalan (`ROADMAP.md`)](ROADMAP.md) — cakupan saat ini dan rencana pengembangan
- [Keamanan (`SECURITY.md`)](SECURITY.md) — pelaporan kerentanan secara privat

## Dukung Tork

Jika Tork membantu alur kerja Git harianmu, kamu bisa mendukung pengembangan dan sertifikat code-signing:

<p>
  <a href="https://www.buymeacoffee.com/xseone">
    <img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=%E2%98%95&slug=xseone&button_colour=FFDD00&font_colour=000000&font_family=Inter&outline_colour=000000&coffee_colour=ffffff" alt="Buy me a coffee" height="40" />
  </a>
  &nbsp;
  <a href="https://saweria.co/xseone">
    <img src="https://img.shields.io/badge/Saweria-QRIS%20%2F%20IDR-FAAD14?style=for-the-badge&labelColor=18181B" alt="Dukung lewat Saweria" height="40" />
  </a>
</p>

- **Global (Kartu / PayPal):** [buymeacoffee.com/xseone](https://buymeacoffee.com/xseone)
- **Indonesia (QRIS / E-Wallet):** [saweria.co/xseone](https://saweria.co/xseone)

## Lisensi

Tork didistribusikan sebagai **Freeware (Proprietary)** oleh SeOne Labs. Gratis untuk penggunaan pribadi maupun komersial; source code bersifat privat dan installer tidak boleh didistribusikan ulang, dikemas ulang, atau di-*reverse engineer* tanpa izin. Lihat [LICENSE](LICENSE) untuk ketentuan lengkap.

## Catatan

- Repository ini hanya mendistribusikan **rilis resmi, installer, dan dokumentasi**. Source code bersifat privat dan tidak dipublikasikan di sini.
- Laporkan bug atau saran fitur melalui [GitHub Issues](https://github.com/SeOne-Labs/tork/issues).
