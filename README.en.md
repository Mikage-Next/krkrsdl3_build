# krkrsdl3_build (Mikage fork)

[简体中文](README.md) · English

A fork of [krkrsdl3_build](https://github.com/krkrsdl3/krkrsdl3_build) that builds the KiriKiri runtime used by [Mikage Next](https://github.com/Mikage-Next/Mikage-Next). The engine source is the `cpp/` submodule, which points at the `mikage` branch of [Mikage-Next/krkrsdl3](https://github.com/Mikage-Next/krkrsdl3).

Development happens on `mikage`, which is what Mikage Next `main` uses. `main` tracks upstream.

Compared with upstream, this fork adds a build that packages the engine as an iOS framework (`KRKRRuntime.framework`), and the C interface the host app calls, `host/MikageKRKRRuntime.h` (start, per-frame step, exit, foreground/background, frame capture, performance stats, logging).

## Building

Needs CMake, vcpkg and Xcode.

```sh
git clone --recursive -b mikage https://github.com/Mikage-Next/krkrsdl3_build.git
cd krkrsdl3_build
export VCPKG_ROOT=/path/to/vcpkg
cmake --preset "iOS Device Config" -DKRKR_HOST_LIBRARY=ON -DUSE_RENDER_METAL=ON \
    -DMIKAGE_SDL_HOST_DIR=/path/to/Mikage-Next/Engine/MikageSDLHost
cmake --build out/ios-device --config Release --parallel
```

`MIKAGE_SDL_HOST_DIR` points at the SDL host layer that Mikage Next shares between its SDL engines. Mikage Next builds device and simulator versions with [`scripts/build-krkr-ios.sh`](https://github.com/Mikage-Next/Mikage-Next/blob/main/scripts/build-krkr-ios.sh) and combines them into an xcframework.

## License

- Upstream code keeps the KiriKiri / Kirikiri Z license and the krkrsdl3 supplementary clause; see [LICENSE](LICENSE).
- Code written for Mikage is GPL-3.0-or-later, and the `mikage` branch as a whole is distributed under it. Full text in [LICENSE-GPL-3.0](LICENSE-GPL-3.0); details in [MIKAGE-NOTICE.md](MIKAGE-NOTICE.md).
