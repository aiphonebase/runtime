# Phone Runtime

[Phone WebOS](https://phone.yxsbase.win/) 的原生客户端发行库。这里仅存放公开发行文件、版本清单与校验值，不存放开发源码、用户数据、登录链接或签名私钥。

## 分发约定

- 清单使用 manifest.json。下载链接固定到版本标签，版本标签发布后不移动。
- jsDelivr 用于加速清单和支持的轻量客户端文件。单文件、仓库大小、文件类型均受 [CDN 服务条款](https://github.com/jsdelivr/jsdelivr/blob/master/Terms%20of%20Use.md) 限制。缓存可能滞后，部分网络也可能无法访问。
- 本项目采用保守的体积预算。单个文件超过 5 MiB 或单版文件合计超过 15 MiB 时，超预算的包只发布到 GitHub Releases。这是项目约定，不是 CDN 官方配额。已压缩文件不保证能从 Git 增量压缩中获益。
- 下载后核对 SHA-256。校验值用于发现传输错误，不替代操作系统代码签名。不要在现有登录配置上覆盖不同签名的构建。

## v0.3.9 · 网络代理

[Phone 客户端下载](https://phone.yxsbase.win/?phone_download=1) · [校验值](SHA256SUMS)

客户端默认跟随系统。进入「我的设备 → 网络代理」选择当前设备支持的代理方式，填写主机和端口，保存后完全退出并重开。设置只影响本机 Phone 的网页窗口，不修改系统网络。桌面端可用 `--phone-proxy=system` 恢复。仅使用可信代理。

| 平台 | 版本 | 渠道 | 说明 |
|---|---|---|---|
| windows x64 | 0.3.9 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.9/PhoneSetup.exe) | Windows x64 单文件安装器，需 WebView2 Runtime。使用自签名证书，Windows 可能提示未知发布者或阻止运行。自定义代理需重启客户端。 |
| macos arm64 | 0.3.9 | [release](https://github.com/aiphonebase/runtime/releases/download/v0.3.9/phone-mac.zip) | Apple Silicon 正式版，已通过 Developer ID 签名及 Apple 公证。解压后将 Phone Desktop 拖入「应用程序」。安装前请先退出旧版。macOS 14 起可自定义代理。 |
| linux x64 | 0.2.1 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.9/phone-linux-x64.tar.gz) | 需 glibc 2.38+、Chromium 和 libjansson.so.4。解压后运行 phone-linux。支持 HTTP 和 SOCKS5。 |
| linux arm64 | 0.2.1 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.9/phone-linux-arm64.tar.gz) | 需 glibc 2.38+、Chromium 和 libjansson.so.4。解压后运行 phone-linux。支持 HTTP 和 SOCKS5。 |
| android universal | 0.1.2 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.9/phone-preview.apk) | Android 8 及以上。独立预览签名，可与正式版共存，不继承正式版登录。自定义代理需系统 WebView 支持。 |
| ios arm64 | 0.2.1 | [simulator](https://github.com/aiphonebase/runtime/releases/download/v0.3.9/phone-ios-simulator.zip) | Apple Silicon，iOS Simulator 16 及以上。仅限模拟器，不能安装到 iPhone 真机。iOS 17 起可自定义代理。 |
| harmony universal | 1.0.2 | [unsigned](https://github.com/aiphonebase/runtime/releases/download/v0.3.9/phone.hap) | HarmonyOS API 22 开发包，供 DevEco Studio 调试。未签名，需使用自己的调试证书签名。 |

Windows 安装器仅放在 GitHub Releases。Android 预览证书 SHA-256 为 `c9d51e39ae54ceeb573703bf81d2d3a25d7fd134acf3c40bf27db96a52cdc3d7`。

## v0.3.9 · 网络代理

[Phone 客户端下载](https://phone.yxsbase.win/?phone_download=1) · [校验值](SHA256SUMS)

客户端默认跟随系统。进入「我的设备 → 网络代理」选择当前设备支持的代理方式，填写主机和端口，保存后完全退出并重开。设置只影响本机 Phone 的网页窗口，不修改系统网络。桌面端可用 `--phone-proxy=system` 恢复。仅使用可信代理。

| 平台 | 版本 | 渠道 | 说明 |
|---|---|---|---|
| windows x64 | 0.3.9 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.9/PhoneSetup.exe) | Windows x64 单文件安装器，需 WebView2 Runtime。使用自签名证书，Windows 可能提示未知发布者或阻止运行。自定义代理需重启客户端。 |
| macos arm64 | 0.3.9 | [release](https://github.com/aiphonebase/runtime/releases/download/v0.3.9/phone-mac.zip) | Apple Silicon 正式版，已通过 Developer ID 签名及 Apple 公证。解压后将 Phone Desktop 拖入「应用程序」。安装前请先退出旧版。macOS 14 起可自定义代理。 |
| linux x64 | 0.2.1 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.9/phone-linux-x64.tar.gz) | 需 glibc 2.38+、Chromium 和 libjansson.so.4。解压后运行 phone-linux。支持 HTTP 和 SOCKS5。 |
| linux arm64 | 0.2.1 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.9/phone-linux-arm64.tar.gz) | 需 glibc 2.38+、Chromium 和 libjansson.so.4。解压后运行 phone-linux。支持 HTTP 和 SOCKS5。 |
| android universal | 0.1.2 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.9/phone-preview.apk) | Android 8 及以上。独立预览签名，可与正式版共存，不继承正式版登录。自定义代理需系统 WebView 支持。 |
| ios arm64 | 0.2.1 | [simulator](https://github.com/aiphonebase/runtime/releases/download/v0.3.9/phone-ios-simulator.zip) | Apple Silicon，iOS Simulator 16 及以上。仅限模拟器，不能安装到 iPhone 真机。iOS 17 起可自定义代理。 |
| harmony universal | 1.0.2 | [unsigned](https://github.com/aiphonebase/runtime/releases/download/v0.3.9/phone.hap) | HarmonyOS API 22 开发包，供 DevEco Studio 调试。未签名，需使用自己的调试证书签名。 |

Windows 安装器仅放在 GitHub Releases。Android 预览证书 SHA-256 为 `c9d51e39ae54ceeb573703bf81d2d3a25d7fd134acf3c40bf27db96a52cdc3d7`。
