# ClipSeek Third-Party Open-Source Compliance / ClipSeek 第三方开源组件源码仓库

本仓库用于托管 **ClipSeek（切片管家）** 桌面客户端所使用第三方 LGPL 及相关开源组件的**对应源码归档、补丁、构建配方、许可证文本与 SHA-256 校验清单**。

This repository hosts the **corresponding source archives, build recipes, patches, license notices, and SHA-256 checksums** for third-party LGPL and open-source libraries distributed with **ClipSeek** desktop releases.

> **重要声明 / Notice**
> 本仓库**仅包含**第三方开源组件对应的源码、构建脚本与许可证声明，**不包含** ClipSeek 闭源主程序源代码。大型源码压缩包（`.tar` / `.tar.gz`）托管于对应的 [GitHub Releases](https://github.com/clipseeklab/third-party-source/releases) 附件中，Git 仓库内仅保存说明文档、许可证文本与校验清单。
>
> This repository contains **only** third-party open-source corresponding source packages, build scripts, and license notices. It does **not** contain the proprietary ClipSeek application source code. Source archives (`.tar` / `.tar.gz`) are distributed as [GitHub Release assets](https://github.com/clipseeklab/third-party-source/releases).

---

## ClipSeek v0.2.0

- **GitHub Release**: [v0.2.0](https://github.com/clipseeklab/third-party-source/releases/tag/v0.2.0)
- **详细组件与构建说明 / Detailed Release Notes**: [v0.2.0/README.md](v0.2.0/README.md)
- **校验文件 / Checksums**: [SHA256SUMS.txt](SHA256SUMS.txt)
- **许可证目录 / Licenses**: [licenses/](licenses/)

### 源码归档清单 / Source Archive Inventory (`v0.2.0`)

| 组件 / Component | 版本 / Version | 许可证 / License | 适用安装包 / Target Installer | Release 附件 / Asset | 大小 (Bytes) | SHA-256 |
| --- | --- | --- | --- | --- | ---: | --- |
| libmpv + FFmpeg (runtime) | mpv 0.41.0 / FFmpeg 9.0.1 | LGPL-2.1-or-later | macOS Apple Silicon (`aarch64-apple-darwin`) | [libmpv-sources-aarch64-apple-darwin.tar](https://github.com/clipseeklab/third-party-source/releases/download/v0.2.0/libmpv-sources-aarch64-apple-darwin.tar) | 72,796,160 | `fb42a0f95d2e4622f1e226d49270499716e81e19acfb1584ae43c55c1558be36` |
| libmpv + FFmpeg (runtime) | mpv 0.41.0 / FFmpeg 9.0.1 | LGPL-2.1-or-later | macOS Intel (`x86_64-apple-darwin`) | [libmpv-sources-x86_64-apple-darwin.tar](https://github.com/clipseeklab/third-party-source/releases/download/v0.2.0/libmpv-sources-x86_64-apple-darwin.tar) | 72,796,160 | `fb42a0f95d2e4622f1e226d49270499716e81e19acfb1584ae43c55c1558be36` |
| libmpv + FFmpeg (runtime) | mpv 0.41.0 / FFmpeg 9.0.1 | LGPL-2.1-or-later | Windows x64 (`x86_64-pc-windows-msvc`) | [libmpv-sources-x86_64-pc-windows-msvc.tar](https://github.com/clipseeklab/third-party-source/releases/download/v0.2.0/libmpv-sources-x86_64-pc-windows-msvc.tar) | 90,624,000 | `79d9083ce05d9427d5a24a71995b8cb141ade57a79d0b734273366fb43b8f3be` |
| Standalone FFmpeg CLI | FFmpeg 8.0.4 | LGPL-2.1-or-later | macOS Apple Silicon & Intel | [ffmpeg-sources.tar](https://github.com/clipseeklab/third-party-source/releases/download/v0.2.0/ffmpeg-sources.tar) | 79,349,760 | `25cb12f66b4192b7fabea1f5c4d33c138420d717897c11a97d1354dd1a4d97f5` |
| Standalone FFmpeg CLI | FFmpeg 8.0.4 | LGPL-2.1-or-later | Windows x64 (`sources.tar` in `ffmpeg-windows.json`) | [ffmpeg-sources-windows-x86_64.tar](https://github.com/clipseeklab/third-party-source/releases/download/v0.2.0/ffmpeg-sources-windows-x86_64.tar) | 67,020,800 | `08b6b189a3d0c2ef0ef2e27b57c3e9487c8ccc60c09c52aa31b99a86dabe8ea3` |
| libheif | 1.23.5 (unmodified upstream) | LGPL-3.0-or-later | Windows x64 (`heif.dll`) | [libheif-1.23.5.tar.gz](https://github.com/clipseeklab/third-party-source/releases/download/v0.2.0/libheif-1.23.5.tar.gz) | 2,276,803 | `fd9036064c4432f0550d15072ddf34956a248279ee9aeaff0fba3fa0f77d8f1a` |
| libde265 | 1.1.3 (unmodified upstream) | LGPL-3.0-or-later | Windows x64 (`libde265.dll`) | [libde265-1.1.3.tar.gz](https://github.com/clipseeklab/third-party-source/releases/download/v0.2.0/libde265-1.1.3.tar.gz) | 324,452 | `554228bd17788c99a7e63b37ab5634722190e6e2bf60c1dcb01cef328e133905` |

> **命名说明 / Filename Note**: Windows 独立 FFmpeg 8.0.4 源码包在 Release 中命名为 `ffmpeg-sources-windows-x86_64.tar` 以便与 macOS 端区分；其字节内容与 SHA-256（`08b6b189a3d0c2ef0ef2e27b57c3e9487c8ccc60c09c52aa31b99a86dabe8ea3`）与构建锁定文件 `ffmpeg-windows.json` 中记录的原始文件名 `sources.tar` 完全一致。
>
> `ffmpeg-sources-windows-x86_64.tar` is renamed solely to distinguish it from the macOS archive; its bytes and SHA-256 (`08b6b189a3d0c2ef0ef2e27b57c3e9487c8ccc60c09c52aa31b99a86dabe8ea3`) are byte-for-byte identical to `sources.tar` pinned in `ffmpeg-windows.json`.

---

## 安装包对应关系 / Mapping to ClipSeek v0.2.0 Installers

- **macOS Apple Silicon (`darwin-aarch64`)**:
  - `Contents/Resources/runtime/mpv/*.dylib` → `libmpv-sources-aarch64-apple-darwin.tar` · [LICENSE-libmpv-aarch64-apple-darwin.txt](licenses/LICENSE-libmpv-aarch64-apple-darwin.txt)
  - `Contents/MacOS/ffmpeg` → `ffmpeg-sources.tar` · [LICENSE-ffmpeg-macos.txt](licenses/LICENSE-ffmpeg-macos.txt)
- **macOS Intel (`darwin-x86_64`)**:
  - `Contents/Resources/runtime/mpv/*.dylib` → `libmpv-sources-x86_64-apple-darwin.tar` · [LICENSE-libmpv-x86_64-apple-darwin.txt](licenses/LICENSE-libmpv-x86_64-apple-darwin.txt)
  - `Contents/MacOS/ffmpeg` → `ffmpeg-sources.tar` · [LICENSE-ffmpeg-macos.txt](licenses/LICENSE-ffmpeg-macos.txt)
- **Windows x64 (`windows-x86_64`)**:
  - `runtime/mpv/*.dll` → `libmpv-sources-x86_64-pc-windows-msvc.tar` · [LICENSE-libmpv-x86_64-pc-windows-msvc.txt](licenses/LICENSE-libmpv-x86_64-pc-windows-msvc.txt)
  - `ffmpeg.exe` → `ffmpeg-sources-windows-x86_64.tar` (original name `sources.tar`) · [LICENSE-ffmpeg-windows-x86_64.txt](licenses/LICENSE-ffmpeg-windows-x86_64.txt)
  - `heif.dll` / `libde265.dll` → `libheif-1.23.5.tar.gz` & `libde265-1.1.3.tar.gz` · [LICENSE-libheif-1.23.5.txt](licenses/LICENSE-libheif-1.23.5.txt), [LICENSE-libde265-1.1.3.txt](licenses/LICENSE-libde265-1.1.3.txt)

---

## 校验下载文件 / Verify Downloads

将所需归档与 [SHA256SUMS.txt](SHA256SUMS.txt) 下载至同一目录后执行：

```bash
# macOS
shasum -a 256 -c --ignore-missing SHA256SUMS.txt

# Linux / MSYS2
sha256sum -c --ignore-missing SHA256SUMS.txt
```

```powershell
# Windows PowerShell (single file example)
(Get-FileHash -Algorithm SHA256 .\libmpv-sources-x86_64-pc-windows-msvc.tar).Hash.ToLower()
```
