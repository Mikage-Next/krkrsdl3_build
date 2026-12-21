# krkrsdl3_build（Mikage 分支）

简体中文 · [English](README.en.md)

[krkrsdl3_build](https://github.com/krkrsdl3/krkrsdl3_build) 的分支，负责构建 [Mikage Next](https://github.com/Mikage-Next/Mikage-Next) 使用的吉里吉里运行时。引擎源码在 `cpp/` 子模块，指向 [Mikage-Next/krkrsdl3](https://github.com/Mikage-Next/krkrsdl3) 的 `mikage` 分支。

开发在 `mikage` 分支进行，Mikage Next `main` 使用的就是它；`main` 分支跟踪上游。

相比上游，这个分支多了把引擎打包为 iOS framework（`KRKRRuntime.framework`）的构建方式，以及宿主 App 调用的 C 接口 `host/MikageKRKRRuntime.h`（启动、逐帧推进、退出、前后台切换、截图、性能数据、日志）。

## 构建

需要 CMake、vcpkg 和 Xcode。

```sh
git clone --recursive -b mikage https://github.com/Mikage-Next/krkrsdl3_build.git
cd krkrsdl3_build
export VCPKG_ROOT=/path/to/vcpkg
cmake --preset "iOS Device Config" -DKRKR_HOST_LIBRARY=ON -DUSE_RENDER_METAL=ON \
    -DMIKAGE_SDL_HOST_DIR=/path/to/Mikage-Next/Engine/MikageSDLHost
cmake --build out/ios-device --config Release --parallel
```

`MIKAGE_SDL_HOST_DIR` 指向 Mikage Next 中各 SDL 引擎共用的宿主层。Mikage Next 用 [`scripts/build-krkr-ios.sh`](https://github.com/Mikage-Next/Mikage-Next/blob/main/scripts/build-krkr-ios.sh) 构建真机和模拟器版本并合成 xcframework。

## 许可证

- 上游代码沿用吉里吉里 / 吉里吉里Z 许可证及 krkrsdl3 补充条款，见 [LICENSE](LICENSE)。
- 为 Mikage 编写的代码以 GPL-3.0-or-later 授权，`mikage` 分支整体也以此分发，全文见 [LICENSE-GPL-3.0](LICENSE-GPL-3.0)，详见 [MIKAGE-NOTICE.md](MIKAGE-NOTICE.md)。
