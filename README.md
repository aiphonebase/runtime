# Phone Runtime

[Phone WebOS](https://phone.yxsbase.win/) 的原生客户端发行库。这里仅存放公开发行文件、版本清单与校验值，不存放开发源码、用户数据、登录链接或签名私钥。

## 分发约定

- 清单使用 manifest.json。下载链接固定到版本标签，版本标签发布后不移动。
- jsDelivr 用于加速清单和支持的轻量客户端文件。单文件、仓库大小、文件类型均受 [CDN 服务条款](https://github.com/jsdelivr/jsdelivr/blob/master/Terms%20of%20Use.md) 限制。缓存可能滞后，部分网络也可能无法访问。
- 本项目采用保守的体积预算。单个文件超过 5 MiB 或单版文件合计超过 15 MiB 时，超预算的包只发布到 GitHub Releases。这是项目约定，不是 CDN 官方配额。已压缩文件不保证能从 Git 增量压缩中获益。
- 下载后核对 SHA-256。校验值用于发现传输错误，不替代操作系统代码签名。不要在现有登录配置上覆盖不同签名的构建。

## v0.3.17 · 多窗口自动化

[Phone 客户端下载](https://phone.yxsbase.win/?phone_download=1) · [校验值](SHA256SUMS)

Android、鸿蒙和 Linux 支持创建隐藏窗口。Linux 改进最小化后的连续截图。更新 iOS 模拟器包。Windows 和 macOS 沿用原安装包，由 WebOS 下发编排模块。WebOS 按 phone.windows.v1 查询可用操作，请以设备实际返回结果为准。

Windows 安装器仅放在 GitHub Releases。Android 沿用预览签名。iPhone、Apple TV 经 TestFlight 内测。鸿蒙公开包需自行签名，真机内测独立分发。

| 平台 | 版本 | 渠道 | 说明 |
|---|---|---|---|
| windows x64 | 0.3.12.1 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.17/PhoneSetup.exe) | 安装器 0.3.12.1，内含 Runtime 0.3.12。修复卸载程序签名，升级保留用户数据。需 WebView2，自签名预览版，Windows 可能阻止运行。 |
| macos arm64 | 0.3.13 | [release](https://github.com/aiphonebase/runtime/releases/download/v0.3.17/phone-mac.zip) | Apple Silicon，已通过 Apple 公证。自定义代理需 macOS 14+。可通过 --phone-network 打开离线工具。 |
| linux x64 | 0.2.7 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.17/phone-linux-x64.tar.gz) | 支持隐藏窗口、并行加载及连续截图。解压后以普通用户运行 python3 install.py。需 glibc 2.38+、Chromium、libjansson、GIO、xdg-utils 和 gdbus。 |
| linux arm64 | 0.2.7 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.17/phone-linux-arm64.tar.gz) | 支持隐藏窗口、并行加载及连续截图。解压后以普通用户运行 python3 install.py。需 glibc 2.38+、Chromium、libjansson、GIO、xdg-utils 和 gdbus。 |
| android universal | 0.1.7 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.17/phone-preview.apk) | Android 8 起，沿用预览签名。支持隐藏开窗、页面脚本与截图。长按图标可配置代理。 |
| ios arm64 | 0.2.6 | [simulator](https://github.com/aiphonebase/runtime/releases/download/v0.3.17/phone-ios-simulator.zip) | 仅适用于 Apple Silicon 上的 iOS 16+ 模拟器。支持窗口控制、脚本、截图。iPhone 通过 TestFlight 内测。 |
| harmony universal | 1.0.8 | [unsigned](https://github.com/aiphonebase/runtime/releases/download/v0.3.17/phone.hap) | HarmonyOS API 22 未签名开发包。支持后台开窗、浮窗与全屏切换。真机内测单独分发。 |

## v0.3.17 · 多窗口自动化

[Phone 客户端下载](https://phone.yxsbase.win/?phone_download=1) · [校验值](SHA256SUMS)

Android、鸿蒙和 Linux 支持创建隐藏窗口。Linux 改进最小化后的连续截图。更新 iOS 模拟器包。Windows 和 macOS 沿用原安装包，由 WebOS 下发编排模块。WebOS 按 phone.windows.v1 查询可用操作，请以设备实际返回结果为准。

Windows 安装器仅放在 GitHub Releases。Android 沿用预览签名。iPhone、Apple TV 经 TestFlight 内测。鸿蒙公开包需自行签名，真机内测独立分发。

| 平台 | 版本 | 渠道 | 说明 |
|---|---|---|---|
| windows x64 | 0.3.12.1 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.17/PhoneSetup.exe) | 安装器 0.3.12.1，内含 Runtime 0.3.12。修复卸载程序签名，升级保留用户数据。需 WebView2，自签名预览版，Windows 可能阻止运行。 |
| macos arm64 | 0.3.13 | [release](https://github.com/aiphonebase/runtime/releases/download/v0.3.17/phone-mac.zip) | Apple Silicon，已通过 Apple 公证。自定义代理需 macOS 14+。可通过 --phone-network 打开离线工具。 |
| linux x64 | 0.2.7 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.17/phone-linux-x64.tar.gz) | 支持隐藏窗口、并行加载及连续截图。解压后以普通用户运行 python3 install.py。需 glibc 2.38+、Chromium、libjansson、GIO、xdg-utils 和 gdbus。 |
| linux arm64 | 0.2.7 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.17/phone-linux-arm64.tar.gz) | 支持隐藏窗口、并行加载及连续截图。解压后以普通用户运行 python3 install.py。需 glibc 2.38+、Chromium、libjansson、GIO、xdg-utils 和 gdbus。 |
| android universal | 0.1.7 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.17/phone-preview.apk) | Android 8 起，沿用预览签名。支持隐藏开窗、页面脚本与截图。长按图标可配置代理。 |
| ios arm64 | 0.2.6 | [simulator](https://github.com/aiphonebase/runtime/releases/download/v0.3.17/phone-ios-simulator.zip) | 仅适用于 Apple Silicon 上的 iOS 16+ 模拟器。支持窗口控制、脚本、截图。iPhone 通过 TestFlight 内测。 |
| harmony universal | 1.0.8 | [unsigned](https://github.com/aiphonebase/runtime/releases/download/v0.3.17/phone.hap) | HarmonyOS API 22 未签名开发包。支持后台开窗、浮窗与全屏切换。真机内测单独分发。 |
