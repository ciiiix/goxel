
Goxel
=====

版本 0.15.2

作者：Guillaume Chereau <guillaume@noctua-software.com>

[![构建状态](https://github.com/guillaumechereau/goxel/actions/workflows/ci.yml/badge.svg)](https://github.com/guillaumechereau/goxel/actions/workflows/ci.yml)
[![Debian 版本](https://badges.debian.net/badges/debian/unstable/goxel/version.svg)](https://packages.debian.org/unstable/goxel)

官方网站：https://goxel.xyz

关于
-----

Goxel 是一款用于创作体素图形（由立方体组成的 3D 图像）的免费开源软件，支持 Linux、BSD、Windows 和 macOS。

下载
--------

最新版本的安装包可在[发布页面](https://github.com/guillaumechereau/goxel/releases/latest)下载。

Goxel 也提供 [iOS](https://itunes.apple.com/us/app/goxel-3d-voxel-editor/id1259097826) 和 [Android](https://play.google.com/store/apps/details?id=com.noctuasoftware.goxel) 版本。

![Goxel 截图](https://goxel.xyz/gallery/thibault-fisherman-house.jpg)
《渔夫小屋》，由 [Thibault Simar](https://www.artstation.com/exm) 使用 Goxel 创作。

许可证
-------

Goxel 以 GNU GPL3 许可证发布。如果你希望将其代码用于商业项目，请联系作者：作者可以提供商业授权版本。

功能特性
--------

- 24 位 RGB 颜色
- 无限大小的场景
- 无限次数的撤销
- 图层支持
- Marching Cubes 曲面渲染
- 程序化渲染
- 支持导出为 obj、pyl、png、MagicaVoxel、Qubicle 等格式
- 光线追踪渲染

基本操作
--------

- 鼠标左键：使用当前选中的工具进行操作
- 鼠标中键：旋转视图
- 鼠标右键：平移视图
- 左/右方向键：旋转视图
- 鼠标滚轮：缩放视图

编译
--------

构建系统使用 scons。执行 `scons` 可编译调试版，执行 `scons mode=release` 可编译发布版。在 Windows 上，目前需要通过 [MSYS2](https://www.msys2.org/) 编译，也可以直接使用预编译的 [goxel](https://packages.msys2.org/base/mingw-w64-goxel) 包。代码使用 C99 并包含部分 GNU 扩展，因此无法用 MSVC 编译。

### Linux / BSD

使用系统的包管理器安装依赖。在 Debian/Ubuntu 上：

    - scons
    - pkg-config
    - libglfw3-dev
    - libgtk-3-dev

然后执行以下命令编译：

    make release

### Windows

需要安装 MSYS2 MinGW 及以下软件包：

    pacman -S mingw-w64-x86_64-gcc
    pacman -S mingw-w64-x86_64-glfw
    pacman -S mingw-w64-x86_64-libtre-git
    pacman -S scons
    pacman -S make

然后执行：

    make release

参与贡献
------------

若希望你的贡献被 Goxel 接受，需要签署 [Goxel 贡献者许可协议（CLA）](doc/cla/sign-cla.md)，这主要是为了允许作者以非 GPL 许可证发布移动端分支。

同时请阅读[贡献指南](CONTRIBUTING.md)。

捐赠
---------

如果你愿意，可以通过以下比特币地址支持 Goxel 的开发：1QCQeWTi6Xnh3UJbwhLMgSZQAypAouTVrY

---

简体中文汉化说明
---------

本仓库在官方英文版基础上加入了简体中文界面：

- 启动程序后，进入「编辑 → 设置 → 语言」，选择「简体中文」即可切换；设置会保存到配置文件中。
- 中文翻译位于 `po/zh_CN.po`，编译后的语言包为 `data/locale/zh_CN.mo`，通过 `tools/create_assets.py` 内嵌到 `src/assets/locale.inl`。
- 程序内嵌了精简版的 Noto Sans SC 字体（`data/fonts/NotoSansSC-subset.ttf`，SIL OFL 1.1 许可证），用于显示中文界面，无需依赖系统字体。
- 修改 `po/zh_CN.po` 后，在具备 GNU gettext 工具链（Linux 或 MSYS2）的环境下运行 `tools/update-i18n.py` 重新生成 `.mo` 文件，再运行 `python tools/create_assets.py` 更新内嵌资源并重新编译。
