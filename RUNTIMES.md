# ToolHub 1.3.0 Windows x64 运行组件与上游源码

## Git for Windows · MinGit 2.47.1

- [MinGit 项目说明](https://gitforwindows.org/mingit.html) · [Windows 发行版 v2.47.1.windows.1 与文件校验值](https://github.com/git-for-windows/git/releases/tag/v2.47.1.windows.1)
- 上游压缩包为 `MinGit-2.47.1-64-bit.zip`。SHA-256 为 `50b04b55425b5c465d076cdb184f63a0cd0f86f6ec8bb4d5860114a713d2c29a`。
- [Git for Windows 源码](https://github.com/git-for-windows/git/tree/2cd22437f64229935dc564db969cbcbfed5e9045)对应随包清单中的 `mingw-w64-x86_64-git 2.47.1.1.2cd22437f6-1`。
- [git-extra 源码及构建文件](https://github.com/git-for-windows/build-extra/tree/031e03baf26d4267a71fae0ce93103cd04c02cda/git-extra)对应 `mingw-w64-x86_64-git-extra 1.1.641.031e03baf-1`。
- [build-extra 的 2.47.1 发行说明快照](https://github.com/git-for-windows/build-extra/blob/e00520629f6c654ebae2577d253afaca61917c84/ReleaseNotes.md)包含 [MinGit 打包脚本](https://github.com/git-for-windows/build-extra/blob/e00520629f6c654ebae2577d253afaca61917c84/mingit/release.sh)和[配套组件源码收集脚本](https://github.com/git-for-windows/build-extra/blob/e00520629f6c654ebae2577d253afaca61917c84/get-sources.sh)。随包的组件版本清单位于 `runtime/git/etc/package-versions.txt`，上游收集脚本支持 `--mingit` 参数。

## xPack OpenOCD 0.12.0-7

- [项目说明](https://xpack-dev-tools.github.io/openocd-xpack/) · [Windows 发行版 v0.12.0-7](https://github.com/xpack-dev-tools/openocd-xpack/releases/tag/v0.12.0-7) · [该版变更与源码版本说明](https://xpack-dev-tools.github.io/openocd-xpack/blog/2025/10/05/openocd-v0-12-0-7-released/)
- 上游压缩包为 `xpack-openocd-0.12.0-7-win32-x64.zip`。SHA-256 为 `6bfd3c97135aafef8affc9af1acf34fd0e2b9ca26044506f6abd7f95b7630052`。
- [OpenOCD 源码](https://github.com/openocd-org/openocd/tree/e5888bda38f4952e2ae92f7dc5b25fc9a2d1c2b3)对应 2025 年 9 月 30 日的开发提交 `e5888bda38f4952e2ae92f7dc5b25fc9a2d1c2b3`。[子模块清单](https://github.com/openocd-org/openocd/blob/e5888bda38f4952e2ae92f7dc5b25fc9a2d1c2b3/.gitmodules)列出 Jim Tcl 和 libjaylink。
- [xPack 本版构建仓库](https://github.com/xpack-dev-tools/openocd-xpack/tree/10eb7ea34d422bc3405d1b322952ef4a68c84cc4)提供[源码与依赖版本配置](https://github.com/xpack-dev-tools/openocd-xpack/blob/v0.12.0-7/build-assets/scripts/versioning.sh)、[OpenOCD 构建脚本](https://github.com/xpack-dev-tools/openocd-xpack/blob/v0.12.0-7/build-assets/scripts/dependencies/openocd.sh)和 [Windows x64 构建流程](https://github.com/xpack-dev-tools/openocd-xpack/blob/v0.12.0-7/.github/workflows/build-win32-x64.yml)。
- [构建依赖清单](https://github.com/xpack-dev-tools/openocd-xpack/blob/v0.12.0-7/build-assets/package.json)指定 XBB Helper v4.2.0。[上游维护指南](https://xpack-dev-tools.github.io/openocd-xpack/docs/maintainer/)介绍构建环境。

## 其他 Windows 运行组件

| 组件 | 版本与上游发行页 | 源码 |
| --- | --- | --- |
| .NET 与 Windows 桌面运行时 | [10.0.16](https://github.com/dotnet/runtime/releases/tag/v10.0.16) | [Runtime](https://github.com/dotnet/runtime/tree/v10.0.16) · [WPF](https://github.com/dotnet/wpf/tree/v10.0.16) · [Windows Forms](https://github.com/dotnet/winforms/tree/v10.0.16) |
| CPython 嵌入式运行时 | [3.12.10](https://www.python.org/downloads/release/python-31210/) | [CPython](https://github.com/python/cpython/tree/v3.12.10) |
| Node.js | [22.14.0](https://nodejs.org/en/blog/release/v22.14.0) | [Node.js](https://github.com/nodejs/node/tree/v22.14.0) · [构建说明](https://github.com/nodejs/node/blob/v22.14.0/BUILDING.md) |
| pyOCD | [0.47.0](https://github.com/pyocd/pyOCD/releases/tag/v0.47.0) | [pyOCD](https://github.com/pyocd/pyOCD/tree/v0.47.0) |
