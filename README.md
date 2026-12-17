# EN-Turnip

Turnip (Mesa freedreno Vulkan) driver builds for Emu Native on Android Adreno phones.

Every build fetches the latest Mesa main, applies the Android patch set in `patches/`
(see `patches/series.json`), and builds one Android driver (Adrenotools format, KGSL,
NDK r26d). Linux targets from the upstream project were removed; this is Android-only.

## Releases

Each release publishes:

- `EN-Turnip-vX.Y.Z.zip` — bundle with `android/libvulkan_freedreno.so`, `android/meta.json`,
  `manifest.json`, `NOTICE` and license texts.
- `EN-Turnip-Emu-vX.Y.Z.zip` — the same Android driver packaged flat at the zip root
  (`meta.json` + `libvulkan_freedreno.so`) for Android emulators with a custom driver picker.
- `EN-Turnip-vX.Y.Z-source.tar.xz` — Corresponding Source: Mesa at the built commit plus
  this repository at the commit that built it.
- `.sha256` checksums beside the zips.

Versioning: first release is `0.1.0`; weekly/manual builds bump the minor version,
hotfix builds bump the patch version. Tags are `EN-Turnip-vX.Y.Z`.

## Workflows

- `release.yml` — weekly (Wednesday 12:00 UTC) and manual dispatch. `Publish` off builds
  and packages as a run artifact only, without creating a release.
- `check.yml` — version/package tests and applies the patch set to current Mesa main
  on every push and pull request.

```sh
gh workflow run release.yml
gh workflow run release.yml -f publish=false
```

## Local build

```sh
bash build.sh 0.1.0
```

Requires meson ≥ 1.5, ninja, Python with mako and PyYAML, flex, bison, and
`ANDROID_NDK_HOME` pointing at an Android NDK.

## Origin and license

EN-Turnip is based on [Droid-Deck/Drivers](https://github.com/Droid-Deck/Drivers)
(DD-Turnip), trimmed to Android and renamed for Emu Native. The patch set and build
scripts are distributed under GPL-3.0, and every release carries its Corresponding
Source beside the drivers. Mesa itself is MIT-licensed, with the exceptions its files
name. See `LICENSE` and the `NOTICE` inside each package.
