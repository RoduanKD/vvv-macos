# VVV (Virtual Volumes View) - macOS Patched

Community-maintained patched build of [VVV](https://www.fsoft.it/VVV/), a disk catalog tool for removable media (CDs, DVDs, Blu-rays, USB drives, network shares).

The official macOS build (v1.5) has two bugs in its `Info.plist` that prevent it from launching on modern macOS. This repo hosts a fixed build.

## Download

See the [Releases](../../releases) page for the DMG.

## What was broken

| Bug | Severity | Detail |
|---|---|---|
| Empty `CFBundleExecutable` | Fatal | Info.plist had `<string></string>` — macOS couldn't find the binary to launch |
| Relative `FIREBIRD` env var | Fatal | `LSEnvironment` set `FIREBIRD=.` which resolves to the wrong directory when launched from Finder, crashing the embedded Firebird database engine |
| Missing code signature | Blocking | Gatekeeper rejected the unsigned app |
| Quarantine flag | Blocking | Downloaded apps are quarantined by default |

## What was fixed

1. Set `CFBundleExecutable` to `vvv`
2. Set `LSEnvironment` `FIREBIRD` to `/Applications/vvv.app/Contents/MacOS` (absolute path)
3. Removed quarantine extended attributes
4. Applied ad-hoc code signature

## Important notes

- **This is an x86_64 binary running via Rosetta 2**, not a native Apple Silicon (arm64) build. You need Rosetta 2 installed (macOS prompts you automatically on first use).
- The `FIREBIRD` path is hardcoded to `/Applications/vvv.app/Contents/MacOS`. If you install the app elsewhere, you'll need to edit `Info.plist` to update the path.
- A native arm64 build would require migrating from Firebird Embedded 2.x to 4.x, which involves significant API changes. See the [roadmap](#roadmap) below.

## Installation

1. Download the DMG from [Releases](../../releases)
2. Open the DMG and drag `VVV.app` to `/Applications`
3. On first launch, right-click the app and choose **Open** (to bypass Gatekeeper for unsigned apps)

## Roadmap

- [ ] Compile a native arm64 binary
  - Upgrade Firebird Embedded 2.x to 4.x (new `libfbclient` + provider plugin model)
  - Update vendored IBPP library for Firebird 4.x API
  - Build wxWidgets, TagLib, and ICU for arm64 (available via Homebrew)
  - Modernize CMake build system (currently targets CMake 2.6)
- [ ] Build a small native launcher binary to resolve `FIREBIRD` path at runtime (removes hardcoded path limitation)
- [ ] Universal binary (x86_64 + arm64)

## Upstream

- **Official website**: https://www.fsoft.it/VVV/
- **Source code**: https://sourceforge.net/p/vvvapp/code/HEAD/tree/
- **License**: GPL

## Credits

VVV is developed by [Fabio Trecca / FSoft](https://www.fsoft.it/).
