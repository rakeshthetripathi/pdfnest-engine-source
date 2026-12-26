# Source code of the PDFNest video engine

PDFNest (https://pdfnest.thetripathi.com/) uses a video engine that runs in the browser: FFmpeg 5.1.4 with other open-source parts, built by the ffmpeg.wasm project (@ffmpeg/core 0.12.10). PDFNest uses it unchanged, as a separate file.

Some parts are under the GNU General Public License, so the whole engine is under the GPL, version 2 or later. This repository keeps a copy of the source code of every part, so it stays available even if a project moves or closes.

## What is here

- `sources/`: one package for each part, exactly as GitHub gives it for the commit named below. Nothing was changed.
- `SHA256SUMS`: the fingerprint of each package. Check them with `shasum -a 256 -c SHA256SUMS`.
- The licence of each part is inside its package.

## The parts

- **ffmpeg n5.1.4**: GPL 2.0 or later as built here. `sources/ffmpeg-n5.1.4-4729204c17f7.tar.gz`, from https://github.com/FFmpeg/FFmpeg/tree/4729204c17f756e186d622060088371d10b34f7e
- **x264 4-cores**: GPL 2.0 or later. `sources/x264-4-cores-33cac6b77d5b.tar.gz`, from https://github.com/ffmpegwasm/x264/tree/33cac6b77d5b9259c552156013a817ab23119612
- **x265 3.4**: GPL 2.0 or later. `sources/x265-3.4-2bb5520e9596.tar.gz`, from https://github.com/ffmpegwasm/x265/tree/2bb5520e9596f361bf0ed81b3b8da0d7fd999069
- **lame master**: LGPL 2.0 or later. `sources/lame-master-2badea1974ae.tar.gz`, from https://github.com/ffmpegwasm/lame/tree/2badea1974ae36cb8312afe99cff1e6b3b5decee
- **fribidi v1.0.9**: LGPL 2.1 or later. `sources/fribidi-v1.0.9-f9e8e71a6fbf.tar.gz`, from https://github.com/fribidi/fribidi/tree/f9e8e71a6fbf4a4619481284c9f484d10e559995
- **libvpx v1.13.1**: BSD 3-Clause. `sources/libvpx-v1.13.1-10b9492dcf05.tar.gz`, from https://github.com/ffmpegwasm/libvpx/tree/10b9492dcf05b652e2e4b370e205bd605d421972
- **opus v1.3.1**: BSD 3-Clause. `sources/opus-v1.3.1-e85ed7726db5.tar.gz`, from https://github.com/ffmpegwasm/opus/tree/e85ed7726db5d677c9c0677298ea0cb9c65bdd23
- **ogg v1.3.4**: BSD 3-Clause. `sources/ogg-v1.3.4-bada45718453.tar.gz`, from https://github.com/ffmpegwasm/Ogg/tree/bada45718453ac27b56773ae663f7e65112f6a6e
- **vorbis v1.3.3**: BSD 3-Clause. `sources/vorbis-v1.3.3-779816404319.tar.gz`, from https://github.com/ffmpegwasm/vorbis/tree/7798164043197d7e33f02de4353ce2aa5b248225
- **theora v1.1.1**: BSD 3-Clause. `sources/theora-v1.1.1-7ffd8b2ecfc2.tar.gz`, from https://github.com/ffmpegwasm/theora/tree/7ffd8b2ecfc2d93ae5e16028e7528e609266bfbf
- **libwebp v1.3.2**: BSD 3-Clause. `sources/libwebp-v1.3.2-ca332209cb55.tar.gz`, from https://github.com/ffmpegwasm/libwebp/tree/ca332209cb5567c9b249c86788cb2dbf8847e760
- **zlib v1.2.11**: zlib licence. `sources/zlib-v1.2.11-cacf7f1d4e3d.tar.gz`, from https://github.com/ffmpegwasm/zlib/tree/cacf7f1d4e3d44d871b605da3b647f07d718623f
- **freetype VER-2-10-4**: GPL 2.0 or FreeType licence. `sources/freetype-VER-2-10-4-6a2b3e4007e7.tar.gz`, from https://github.com/ffmpegwasm/freetype2/tree/6a2b3e4007e794bfc6c91030d0ed987f925164a8
- **harfbuzz 5.2.0**: Old MIT. `sources/harfbuzz-5.2.0-4a1d891c6317.tar.gz`, from https://github.com/harfbuzz/harfbuzz/tree/4a1d891c6317d2c83e5f3c2607ec5f5ccedffcde
- **libass 0.15.0**: ISC. `sources/libass-0.15.0-d149636f502f.tar.gz`, from https://github.com/libass/libass/tree/d149636f502f5774ae1a8fb4c554b122674393b2
- **zimg release-3.0.5**: WTFPL. `sources/zimg-release-3.0.5-e5b0de6bebbc.tar.gz`, from https://github.com/sekrit-twc/zimg/tree/e5b0de6bebbcbc66732ed5afaafef6b2c7dfef87
- **ffmpeg.wasm-recipe v12.15**: MIT. `sources/ffmpeg.wasm-recipe-v12.15-71aa99d37c02.tar.gz`, from https://github.com/ffmpegwasm/ffmpeg.wasm/tree/71aa99d37c02a7b4c435275ca9ef50e612f6efa1

## How the engine is built

The build recipe is in the package `ffmpeg.wasm-recipe`. Its `Dockerfile` names each part and version, and uses Emscripten 3.1.40. The settings and build scripts are in its `build` folder.

Two parts are named in the recipe by a branch, not by a version: x264 (`4-cores`) and LAME (`master`). The copies here are the newest commits of those branches on 26 Dec 2026. Both commits are older than the engine (January 2025).

Not included: the optional test files that zimg and the recipe link to. They are not needed to build the engine.

## Questions

Write through https://pdfnest.thetripathi.com/contact/
