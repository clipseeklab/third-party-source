# ClipSeek v0.2.0 — Third-Party Corresponding Source Details

Release URL: <https://github.com/clipseeklab/third-party-source/releases/tag/v0.2.0>

This document describes the exact third-party LGPL / open-source packages corresponding to **ClipSeek v0.2.0**, including license notices, applied patches, and offline rebuild instructions.

---

## 1. Embedded Player Runtime (`libmpv` 0.41.0 + `FFmpeg` 9.0.1)

Built with `-Dgpl=false` (mpv) and `--disable-gpl --disable-version3 --disable-nonfree --enable-shared` (FFmpeg). All GPL-only features (e.g., x264, x265, Rubber Band, dvdnav) are disabled.

### Archives

| Target | Release Asset | Size (Bytes) | SHA-256 | License Notice |
| --- | --- | ---: | --- | --- |
| `aarch64-apple-darwin` | [libmpv-sources-aarch64-apple-darwin.tar](https://github.com/clipseeklab/third-party-source/releases/download/v0.2.0/libmpv-sources-aarch64-apple-darwin.tar) | 72,796,160 | `fb42a0f95d2e4622f1e226d49270499716e81e19acfb1584ae43c55c1558be36` | [LICENSE-libmpv-aarch64-apple-darwin.txt](../licenses/LICENSE-libmpv-aarch64-apple-darwin.txt) |
| `x86_64-apple-darwin` | [libmpv-sources-x86_64-apple-darwin.tar](https://github.com/clipseeklab/third-party-source/releases/download/v0.2.0/libmpv-sources-x86_64-apple-darwin.tar) | 72,796,160 | `fb42a0f95d2e4622f1e226d49270499716e81e19acfb1584ae43c55c1558be36` | [LICENSE-libmpv-x86_64-apple-darwin.txt](../licenses/LICENSE-libmpv-x86_64-apple-darwin.txt) |
| `x86_64-pc-windows-msvc` | [libmpv-sources-x86_64-pc-windows-msvc.tar](https://github.com/clipseeklab/third-party-source/releases/download/v0.2.0/libmpv-sources-x86_64-pc-windows-msvc.tar) | 90,624,000 | `79d9083ce05d9427d5a24a71995b8cb141ade57a79d0b734273366fb43b8f3be` | [LICENSE-libmpv-x86_64-pc-windows-msvc.txt](../licenses/LICENSE-libmpv-x86_64-pc-windows-msvc.txt) |

> Note: `libmpv-sources-aarch64-apple-darwin.tar` and `libmpv-sources-x86_64-apple-darwin.tar` contain identical upstream source caches and build scripts (identical SHA-256), published under both target filenames to match each target's `libmpv-manifest.json`.

### Modifications Included in Build Scripts

- **macOS (`aarch64-apple-darwin`, `x86_64-apple-darwin`)**:
  - `mpv` `audio/out/ao_coreaudio.c` (modified 2026-12-23): keeps the default CoreAudio device channel map instead of passing a channel layout struct to an integer-array property. See `scripts/libmpv/build.py` inside the archive.
- **Windows (`x86_64-pc-windows-msvc`)**:
  - `mpv` `video/decode/vd_lavc.c` (modified 2026-12-24): caps automatic `libdav1d` software threading to at most 6 threads for videos up to UHD60 when threads are unspecified. See `scripts/libmpv/build.py` inside the archive.
  - `zimg` `zimg.cpp` (modified 2026-12-24): includes `<exception>` and exports the `zimg` C API for CLANG64 shared builds. See `scripts/libmpv/compile.sh` inside the archive.

### Offline Rebuild

Unpack the target archive into a fresh directory without spaces:

```bash
# macOS (requires Xcode CLT, Python 3.9+, pkg-config, Meson, Ninja, NASM, Autoconf, Automake, GNU Libtool)
tar -xf libmpv-sources-aarch64-apple-darwin.tar
python3 scripts/libmpv/build.py --target aarch64-apple-darwin --offline --cache cache --output out
```

```bash
# Windows (MSYS2 CLANG64 shell with MSYS=winsymlinks:deepcopy)
tar -xf libmpv-sources-x86_64-pc-windows-msvc.tar
python -B scripts/libmpv/build.py --target x86_64-pc-windows-msvc --offline --cache cache --output out
```

---

## 2. Standalone FFmpeg CLI (`FFmpeg` 8.0.4, LGPL-2.1-or-later)

ClipSeek invokes `ffmpeg` as a separate CLI subprocess. Both macOS and Windows builds disable GPL, version3, and nonfree components, using system encoders (Apple VideoToolbox / AudioToolbox on macOS; Windows Media Foundation on Windows) instead of `libx264` / `libx265`. No upstream FFmpeg source files were modified.

### Archives

| Platform | Release Asset | Original Build Name | Size (Bytes) | SHA-256 | License Notice |
| --- | --- | --- | ---: | --- | --- |
| macOS (ARM64 & Intel) | [ffmpeg-sources.tar](https://github.com/clipseeklab/third-party-source/releases/download/v0.2.0/ffmpeg-sources.tar) | `ffmpeg-sources.tar` | 79,349,760 | `25cb12f66b4192b7fabea1f5c4d33c138420d717897c11a97d1354dd1a4d97f5` | [LICENSE-ffmpeg-macos.txt](../licenses/LICENSE-ffmpeg-macos.txt) |
| Windows x64 | [ffmpeg-sources-windows-x86_64.tar](https://github.com/clipseeklab/third-party-source/releases/download/v0.2.0/ffmpeg-sources-windows-x86_64.tar) | `sources.tar` (`ffmpeg-windows.json`) | 67,020,800 | `08b6b189a3d0c2ef0ef2e27b57c3e9487c8ccc60c09c52aa31b99a86dabe8ea3` | [LICENSE-ffmpeg-windows-x86_64.txt](../licenses/LICENSE-ffmpeg-windows-x86_64.txt) |

### Offline Rebuild

```bash
# macOS (unpack into a fresh directory)
tar -xf ffmpeg-sources.tar
python3 build.py out --cache cache
```

```bash
# Windows (MSYS2 CLANG64 shell, MSYS=winsymlinks:deepcopy, short path without spaces)
tar -xf ffmpeg-sources-windows-x86_64.tar
python -B scripts/ffmpeg-windows/build_cli.py --offline --cache cache --work build --output out
```

---

## 3. Windows HEIF Decoding Libraries (`libheif` 1.23.5 & `libde265` 1.1.3, LGPL-3.0-or-later)

Windows x64 ships dynamically linked `heif.dll` and `libde265.dll` built from unmodified upstream release archives (with HEVC encoding disabled). Both archives are mirrored here to ensure long-term availability alongside upstream GitHub releases.

### Archives

| Component | Version | Upstream Tag | Release Asset | Size (Bytes) | SHA-256 | License |
| --- | --- | --- | --- | ---: | --- | --- |
| libheif | 1.23.5 | `strukturag/libheif` `v1.23.5` | [libheif-1.23.5.tar.gz](https://github.com/clipseeklab/third-party-source/releases/download/v0.2.0/libheif-1.23.5.tar.gz) | 2,276,803 | `fd9036064c4432f0550d15072ddf34956a248279ee9aeaff0fba3fa0f77d8f1a` | [LICENSE-libheif-1.23.5.txt](../licenses/LICENSE-libheif-1.23.5.txt) |
| libde265 | 1.1.3 | `strukturag/libde265` `v1.1.3` | [libde265-1.1.3.tar.gz](https://github.com/clipseeklab/third-party-source/releases/download/v0.2.0/libde265-1.1.3.tar.gz) | 324,452 | `554228bd17788c99a7e63b37ab5634722190e6e2bf60c1dcb01cef328e133905` | [LICENSE-libde265-1.1.3.txt](../licenses/LICENSE-libde265-1.1.3.txt) |

### Build Configuration Summary (MSVC x64 + CMake + Ninja)

- `libde265`: `-DCMAKE_BUILD_TYPE=Release -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreaded -DENABLE_DECODER=OFF -DENABLE_ENCODER=OFF -DENABLE_SDL=OFF -DENABLE_AVX512=OFF -DBUILD_SHARED_LIBS=ON`
- `libheif`: `-DCMAKE_BUILD_TYPE=Release -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreaded -DBUILD_SHARED_LIBS=ON -DENABLE_PLUGIN_LOADING=OFF -DWITH_LIBDE265=ON -DWITH_X265=OFF -DWITH_X264=OFF -DWITH_AOM_DECODER=OFF -DWITH_AOM_ENCODER=OFF -DWITH_OpenH264_DECODER=OFF -DWITH_JPEG_DECODER=OFF -DWITH_JPEG_ENCODER=OFF -DWITH_LIBSHARPYUV=OFF -DWITH_UNCOMPRESSED_CODEC=ON -DWITH_EXAMPLES=OFF -DBUILD_TESTING=OFF -DBUILD_DOCUMENTATION=OFF`
