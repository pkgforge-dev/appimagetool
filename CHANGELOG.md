
## [0.7.2](https://github.com/pkgforge-dev/appimagetool/compare/0.7.1...0.7.2) - 2026-12-23

## [0.7.1](https://github.com/pkgforge-dev/appimagetool/compare/0.7.0...0.7.1) - 2026-11-21

### 🐛 Bug Fixes

- *(runtime)* Update pinned uruntime to v0.8.5 - ([b03ae9c](https://github.com/pkgforge-dev/appimagetool/commit/b03ae9cb369b626d7664f43dd19a952137dc2c6f))

## [0.7.0](https://github.com/pkgforge-dev/appimagetool/compare/0.6.1...0.7.0) - 2026-11-14

### 🐛 Bug Fixes

- *(runtime)* Go back to upstream uruntime v0.8.3 - ([c325cb0](https://github.com/pkgforge-dev/appimagetool/commit/c325cb04f97a6ba3e0a977bc7bb4f6c0c82872f1))

## [0.6.1](https://github.com/pkgforge-dev/appimagetool/compare/0.6.0...0.6.1) - 2026-11-13

### 🐛 Bug Fixes

- *(runtime)* Update pinned uruntime to v0.8.2 - ([902641f](https://github.com/pkgforge-dev/appimagetool/commit/902641fc0278863d57bfcc5eb0f310692616671a))

## [0.6.0](https://github.com/pkgforge-dev/Anylinux-appimagetool/compare/0.5.6...0.6.0) - 2026-11-13

### ⛰️  Features

- *(sidecar)* Add a fixed 128 KiB zstd metadata SquashFS - ([3789ca6](https://github.com/pkgforge-dev/Anylinux-appimagetool/commit/3789ca6f01b8d840fa1de370c992417c82f3a5eb))

### ⚡ Performance

- *(dwarfs)* Use 16/32/64 MiB blocks by AppDir size tier - ([6dadeb2](https://github.com/pkgforge-dev/Anylinux-appimagetool/commit/6dadeb282442d0b509150f4b64118bdf5fa46e9d))

## [0.5.6](https://github.com/pkgforge-dev/appimagetool/compare/0.5.5...0.5.6) - 2026-11-02

### 🐛 Bug Fixes

- *(dwarfs)* Resolve mkdwarfs for the host arch, not --appimage-arch ([#46](https://github.com/pkgforge-dev/appimagetool/pull/46)) - ([2604122](https://github.com/pkgforge-dev/appimagetool/commit/260412236c5a1d4f98359f5f77bb1dee2406469b))

## [0.5.5](https://github.com/pkgforge-dev/appimagetool/compare/0.5.4...0.5.5) - 2026-11-02

### 🐛 Bug Fixes

- *(desktop)* Write AppImage metadata in the desktop entry group ([#44](https://github.com/pkgforge-dev/appimagetool/pull/44)) - ([87cc8d6](https://github.com/pkgforge-dev/appimagetool/commit/87cc8d6cf688c4873bc75a8fa6be17f718b2c9a5))

## [0.5.4](https://github.com/pkgforge-dev/appimagetool/compare/0.5.3...0.5.4) - 2026-10-29

### ⚡ Performance

- *(dwarfs)* Derive the default block size from the AppDir size ([#42](https://github.com/pkgforge-dev/appimagetool/pull/42)) - ([25a32eb](https://github.com/pkgforge-dev/appimagetool/commit/25a32eb7ecdfebb2a886d4626a8bd7bae2ff512d))

### ⚙️ Miscellaneous Tasks

- Release with the Actions token instead of secrets - ([bcc5aa1](https://github.com/pkgforge-dev/appimagetool/commit/bcc5aa151f91e7c532870872f801aaa6e32d0f13))

## [0.5.3](https://github.com/pkgforge-dev/appimagetool/compare/0.5.2...0.5.3) - 2026-10-09

### ⚡ Performance

- *(dwarfs)* Default to -B2 instead of -B6 ([#38](https://github.com/pkgforge-dev/appimagetool/pull/38)) - ([d95ffde](https://github.com/pkgforge-dev/appimagetool/commit/d95ffded7cff88676fe6a1aa724c46d9e111f3d3))

## [0.5.2](https://github.com/pkgforge-dev/appimagetool/compare/0.5.1...0.5.2) - 2026-09-24

## [0.5.1](https://github.com/pkgforge-dev/appimagetool/compare/0.5.0...0.5.1) - 2026-09-13

### ⚙️ Miscellaneous Tasks

- Build releases with stable Rust instead of nightly - ([60f7258](https://github.com/pkgforge-dev/appimagetool/commit/60f7258a6bc8ea1771ee3da76e46146af37b8246))

## [0.5.0](https://github.com/pkgforge-dev/appimagetool/compare/0.4.2...0.5.0) - 2026-09-12

### ⛰️  Features

- Add opt-in embedded uruntime and mkdwarfs ([#31](https://github.com/pkgforge-dev/appimagetool/pull/31)) - ([9c1143e](https://github.com/pkgforge-dev/appimagetool/commit/9c1143ea89d691ac3e3eaf8c1747f8e108379060))

## [0.4.2](https://github.com/pkgforge-dev/appimagetool/compare/0.4.1...0.4.2) - 2026-09-10

### 🐛 Bug Fixes

- Fix `ppc64le` getting BE uruntime - ([1ed1dae](https://github.com/pkgforge-dev/appimagetool/commit/1ed1dae24cf831625e17c729f4164673b979424e))

## [0.4.1](https://github.com/pkgforge-dev/appimagetool/compare/0.4.0...0.4.1) - 2026-09-10

### 🐛 Bug Fixes

- Fix typo - ([08e3bab](https://github.com/pkgforge-dev/appimagetool/commit/08e3baba765b28687b518a141ef2f081924a3d90))

## [0.4.0](https://github.com/pkgforge-dev/appimagetool/compare/0.3.6...0.4.0) - 2026-09-10

## [0.3.6] - 2026-09-01

### ◀️ Revert

- Revert zstd 19, doesn't really improve compression time and increases appimage size by 7% - ([1bd21ef](https://github.com/pkgforge-dev/appimagetool/commit/1bd21efadbc72ecc5f3d2fbaea9b7a789f824c83))

## [0.3.5] - 2026-09-01

### 🐛 Bug Fixes

- Fix the CC env var name (dashes are not valid in identifiers) - ([b74bca3](https://github.com/pkgforge-dev/appimagetool/commit/b74bca366285b3678b7a83c6479d1577e3aa2d55))
- Fix the rust toolchain selector after pinning the action - ([a18d3c5](https://github.com/pkgforge-dev/appimagetool/commit/a18d3c51b6203e8171e77123d8e8e45d8ace011b))

## [0.3.4](https://github.com/pkgforge-dev/appimagetool/compare/0.3.3...0.3.4) - 2026-08-30

## [0.3.3](https://github.com/pkgforge-dev/appimagetool/compare/0.3.2...0.3.3) - 2026-08-03

## [0.3.2](https://github.com/pkgforge-dev/appimagetool/compare/0.3.1...0.3.2) - 2026-06-07

### 🐛 Bug Fixes

- Fix `dwarfs` link - ([5dc67e3](https://github.com/pkgforge-dev/appimagetool/commit/5dc67e385508d212812476dfeb449c0c679b373d))

## [0.3.1](https://github.com/pkgforge-dev/appimagetool/compare/0.3.0...0.3.1) - 2026-06-07

## [0.3.0](https://github.com/pkgforge-dev/appimagetool/compare/0.2.0...0.3.0) - 2026-05-08

### 🐛 Bug Fixes

- *(uruntime)* Scan whole binary for URUNTIME_MOUNT marker - ([395644b](https://github.com/pkgforge-dev/appimagetool/commit/395644b32d1b829f0c33dceb2d48b56bed5c3bac))

## [0.2.0](https://github.com/pkgforge-dev/appimagetool/compare/0.1.0...0.2.0) - 2026-05-04

### ⛰️  Features

- *(config)* Expose keep-mount, devel-release, and profile-timeout - ([b3db290](https://github.com/pkgforge-dev/appimagetool/commit/b3db290c18c43fa38e228b6f49dfd7cfa8ed1bfd))
- *(config)* Split arch into runtime APPIMAGE_ARCH and display ARCH - ([467395d](https://github.com/pkgforge-dev/appimagetool/commit/467395db4738dc99c455f484a41236a46dc0c87c))

### 🐛 Bug Fixes

- *(uruntime)* Pin default URL to v0.5.7 for reproducible builds - ([91fd541](https://github.com/pkgforge-dev/appimagetool/commit/91fd54158dc41e52c8b4bb2ccb57ac6a430f6fd2))

### 📚 Documentation

- Rewrite README for clarity - ([0897b5f](https://github.com/pkgforge-dev/appimagetool/commit/0897b5fbca6470b38ff83893f546a315187c22bb))

## [0.1.0] - 2026-05-03

### ⛰️  Features

- Add --verbose and --quiet flags with structured logging - ([4b3e7e5](https://github.com/pkgforge-dev/appimagetool/commit/4b3e7e52a4b9098b6473cac15c744bc7ba041ab1))
- Close remaining gaps with quick-sharun.sh - ([8d6ea43](https://github.com/pkgforge-dev/appimagetool/commit/8d6ea431f576d90d7c6e664f305216e880dbc58c))
- Use zsync-rs library instead of shelling out to zsyncmake - ([8b105af](https://github.com/pkgforge-dev/appimagetool/commit/8b105af3b9345825dba935251662d3598fe989be))
- Handle DEVEL_RELEASE UPINFO rewrite and decouple configure_runtime from Config - ([9fdc589](https://github.com/pkgforge-dev/appimagetool/commit/9fdc589ea7f822aaeb1b92ec6fd14d74a28fd8c3))
- Add appimage pipeline and CLI entry point - ([57e18fa](https://github.com/pkgforge-dev/appimagetool/commit/57e18fa638e316ea6c817cfc4b5adb907fc0eb0f))
- Add dwarfs module for building DWARFS images and profiling - ([0a7d7b4](https://github.com/pkgforge-dev/appimagetool/commit/0a7d7b42b15d87df2ae7ab563126a6a12314acc9))
- Add desktop module for parsing .desktop files and computing output name - ([705a4dd](https://github.com/pkgforge-dev/appimagetool/commit/705a4dd9051dd15feb20777c476fab16a89ab19a))
- Add uruntime module for downloading and configuring runtime - ([fa603f9](https://github.com/pkgforge-dev/appimagetool/commit/fa603f9f6fa5c8280c95ce80ccc1b6a6c6a395b9))
- Add util module with download, sanitize_filename, is_elf helpers - ([2de4937](https://github.com/pkgforge-dev/appimagetool/commit/2de49372cddb5d6cd5495acb5e5fc1915dcfdc0c))
- Add project skeleton with elf section editor, config, error types - ([3b27373](https://github.com/pkgforge-dev/appimagetool/commit/3b273733ef7d013be953ce9c241de6ebedabcd61))

### 🐛 Bug Fixes

- *(desktop)* Preserve whitespace in parsed .desktop values - ([fe65b18](https://github.com/pkgforge-dev/appimagetool/commit/fe65b18eac8f4c7fd5393cfe6708a3f53f8f43ca))
- *(dwarfs)* Skip .mount_*.pid sidecars when snapshotting mounts - ([90f9ccb](https://github.com/pkgforge-dev/appimagetool/commit/90f9ccbd39677b704857561e06326d693aa61e06))
- *(dwarfs)* Require executable bit when resolving binaries on PATH - ([b2c2ff6](https://github.com/pkgforge-dev/appimagetool/commit/b2c2ff68a924e5a340091b4f5ea17a0f634be15d))
- *(dwarfs)* Scope profile cleanup and harden process teardown - ([5958b3f](https://github.com/pkgforge-dev/appimagetool/commit/5958b3fc7970972099531278b971d27483cc833d))
- *(elf)* Bounds-check parsing and surface patch outcomes - ([9c0cd46](https://github.com/pkgforge-dev/appimagetool/commit/9c0cd4669b73fbdfed7c5d335bc9b0721ac003c3))
- *(util)* Strip path separators and NUL from sanitized filenames - ([2861eb8](https://github.com/pkgforge-dev/appimagetool/commit/2861eb8cfd2c60600b0af6496a49be7e85200c5f))
- Make tmpdir paths per-process and downloads atomic - ([cf2e6c3](https://github.com/pkgforge-dev/appimagetool/commit/cf2e6c3de358fdc071ef1143697554b385870689))
- Accept truthy values for OPTIMIZE_LAUNCH and other bool envs - ([3f73d0b](https://github.com/pkgforge-dev/appimagetool/commit/3f73d0b314874cc48e6da714683abbe6036a199e))
- Copy cached runtime before patching to keep cache pristine - ([ae7e8bb](https://github.com/pkgforge-dev/appimagetool/commit/ae7e8bb474e3355ddfdcf43aea1e10694fdc6b9a))
- Split DWARFS compression string correctly, first arg to -C rest as separate args - ([16fdac5](https://github.com/pkgforge-dev/appimagetool/commit/16fdac5a997ccd7812a2bf5708d4a49050b4aa64))

### 🚜 Refactor

- Replace Config::from_cli_args positional args with CliArgs struct - ([d693786](https://github.com/pkgforge-dev/appimagetool/commit/d693786221f6eb8e8eb9103af6ee7a82b33a44c7))
- Dedupe binary download/cache logic into util - ([97b1af7](https://github.com/pkgforge-dev/appimagetool/commit/97b1af72b891e170207812e480c43fb091bbb972))
- Add actionable hints to error messages - ([06ab6ce](https://github.com/pkgforge-dev/appimagetool/commit/06ab6ce8e6ef0cdbfaf742a617af62dc81045488))
- Remove redundant env var reads now that clap handles them - ([5f6999e](https://github.com/pkgforge-dev/appimagetool/commit/5f6999ec13c0fd999b10670d6194ba49e0c2d4bc))
- Remove squashfs compression option, DWARFS only for now - ([dfe5b6a](https://github.com/pkgforge-dev/appimagetool/commit/dfe5b6a62ed1d4c8a36645c0f1b6b2ec5bdb9881))

### 📚 Documentation

- Rustdoc public APIs and enforce missing_docs at the crate root - ([93ee20b](https://github.com/pkgforge-dev/appimagetool/commit/93ee20b475543b220cac7f82697d2a6d0ca32a96))
- Update README with --verbose/--quiet flags and log module - ([bad9deb](https://github.com/pkgforge-dev/appimagetool/commit/bad9deb64bcce0f84486dee83f07b7abb19ef774))
- Add README with usage, options, env vars, and architecture overview - ([b4901cb](https://github.com/pkgforge-dev/appimagetool/commit/b4901cb8115c32cac3da30fb9530b929efa9b67d))

### 🧪 Testing

- *(log)* Serialize tests that mutate the global LEVEL - ([4f4b070](https://github.com/pkgforge-dev/appimagetool/commit/4f4b07036df2428ab73c6b954e76b799d5845645))
- Drop sort_env_file integration test that re-implemented the logic - ([5c2b62e](https://github.com/pkgforge-dev/appimagetool/commit/5c2b62e2d59192b6024ad965ddb698cdf48f9dc1))
- Add unit tests for config, desktop, util, and appimage modules - ([f9eb2de](https://github.com/pkgforge-dev/appimagetool/commit/f9eb2defdcf19842cad82cd7f8890957d8558703))
- Add integration tests for desktop, config, util, and error modules - ([800c68d](https://github.com/pkgforge-dev/appimagetool/commit/800c68d044aa5534df7ac6d083888927a501a477))

### ⚙️ Miscellaneous Tasks

- Add release workflow - ([3d11e55](https://github.com/pkgforge-dev/appimagetool/commit/3d11e55014cb0f744d71726bc0b4c9e35d43242b))
