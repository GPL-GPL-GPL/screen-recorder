# Third-party notices

## ffmpeg.wasm

`vendor/ffmpeg/` holds prebuilt files from the ffmpeg.wasm project (https://github.com/ffmpegwasm/ffmpeg.wasm).

| Files | Package | License |
|---|---|---|
| `ffmpeg.js`, `814.ffmpeg.js` | `@ffmpeg/ffmpeg` | MIT |
| `ffmpeg-core.js`, `ffmpeg-core.wasm` | `@ffmpeg/core` | GPL-2.0-or-later |

The core is a build of FFmpeg (https://ffmpeg.org) configured with `--enable-gpl`, libx264 and libx265, which places
the binary under the GNU General Public License, version 2 or later. The license text is in
`vendor/ffmpeg/COPYING.GPLv2`. The corresponding source and build scripts are published by the ffmpeg.wasm project at
the address above.

`index-v1.html` uses the vendored files. `index.html` loads `@ffmpeg/core` 0.12.10 from the unpkg CDN instead.
