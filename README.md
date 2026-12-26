# Phone Runtime

[Phone WebOS](https://phone.yxsbase.win/) 的原生客户端发行库。这里仅存放公开发行文件、版本清单与校验值，不存放开发源码、用户数据、登录链接或签名私钥。

## 分发约定

- 清单使用 manifest.json。下载链接固定到版本标签，版本标签发布后不移动。
- jsDelivr 用于加速清单和支持的轻量客户端文件。单文件、仓库大小、文件类型均受 [CDN 服务条款](https://github.com/jsdelivr/jsdelivr/blob/master/Terms%20of%20Use.md) 限制。缓存可能滞后，部分网络也可能无法访问。
- 本项目采用保守的体积预算。单个文件超过 5 MiB 或单版文件合计超过 15 MiB 时，超预算的包只发布到 GitHub Releases。这是项目约定，不是 CDN 官方配额。已压缩文件不保证能从 Git 增量压缩中获益。
- 下载后核对 SHA-256。校验值用于发现传输错误，不替代操作系统代码签名。不要在现有登录配置上覆盖不同签名的构建。

## v0.3.10 · 网络代理

[Phone 客户端下载](https://phone.yxsbase.win/?phone_download=1) · [校验值](SHA256SUMS)

客户端默认跟随系统。在登录页或「我的设备」打开「网络代理」，选择当前设备支持的代理方式，填写主机和端口，保存后完全退出并重开。设置只影响本机 Phone 的网页窗口，不修改系统网络。桌面端可用 `--phone-proxy=system` 恢复。仅使用可信代理。

| 平台 | 版本 | 渠道 | 说明 |
|---|---|---|---|
| windows x64 | 0.3.10 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.10/PhoneSetup.exe) | 需 WebView2。自签名预览版，系统可能提示未知发布者。首次联网前可从开始菜单打开 Phone Runtime Preview Network。 |
| macos arm64 | 0.3.10 | [release](https://github.com/aiphonebase/runtime/releases/download/v0.3.10/phone-mac.zip) | Apple Silicon，已通过 Apple 公证。自定义代理需要 macOS 14 或更高版本。离线可用 --phone-network。 |
| linux x64 | 0.2.2 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.10/phone-linux-x64.tar.gz) | 需 glibc 2.38+、Chromium 和 libjansson.so.4。离线运行 ./phone-linux --phone-network。 |
| linux arm64 | 0.2.2 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.10/phone-linux-arm64.tar.gz) | 需 glibc 2.38+、Chromium 和 libjansson.so.4。离线运行 ./phone-linux --phone-network。 |
| android universal | 0.1.3 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.10/phone-preview.apk) | Android 8 起，沿用预览签名。长按图标选择「网络代理」，无需登录。自定义代理需支持该功能的 WebView。 |
| ios arm64 | 0.2.2 | [simulator](https://github.com/aiphonebase/runtime/releases/download/v0.3.10/phone-ios-simulator.zip) | Apple Silicon，iOS 16 及以上。iOS 17 起可在系统「设置 → App → Phone」中预设代理。 |
| harmony universal | 1.0.3 | [unsigned](https://github.com/aiphonebase/runtime/releases/download/v0.3.10/phone.hap) | HarmonyOS API 22 开发包。首次连接超时可打开原生代理面板。 |

Windows 安装器仅放在 GitHub Releases。Android 预览证书 SHA-256 为 `c9d51e39ae54ceeb573703bf81d2d3a25d7fd134acf3c40bf27db96a52cdc3d7`。

## v0.3.10 · 网络代理

[Phone 客户端下载](https://phone.yxsbase.win/?phone_download=1) · [校验值](SHA256SUMS)

客户端默认跟随系统。在登录页或「我的设备」打开「网络代理」，选择当前设备支持的代理方式，填写主机和端口，保存后完全退出并重开。设置只影响本机 Phone 的网页窗口，不修改系统网络。桌面端可用 `--phone-proxy=system` 恢复。仅使用可信代理。

| 平台 | 版本 | 渠道 | 说明 |
|---|---|---|---|
| windows x64 | 0.3.10 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.10/PhoneSetup.exe) | 需 WebView2。自签名预览版，系统可能提示未知发布者。首次联网前可从开始菜单打开 Phone Runtime Preview Network。 |
| macos arm64 | 0.3.10 | [release](https://github.com/aiphonebase/runtime/releases/download/v0.3.10/phone-mac.zip) | Apple Silicon，已通过 Apple 公证。自定义代理需要 macOS 14 或更高版本。离线可用 --phone-network。 |
| linux x64 | 0.2.2 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.10/phone-linux-x64.tar.gz) | 需 glibc 2.38+、Chromium 和 libjansson.so.4。离线运行 ./phone-linux --phone-network。 |
| linux arm64 | 0.2.2 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.10/phone-linux-arm64.tar.gz) | 需 glibc 2.38+、Chromium 和 libjansson.so.4。离线运行 ./phone-linux --phone-network。 |
| android universal | 0.1.3 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.10/phone-preview.apk) | Android 8 起，沿用预览签名。长按图标选择「网络代理」，无需登录。自定义代理需支持该功能的 WebView。 |
| ios arm64 | 0.2.2 | [simulator](https://github.com/aiphonebase/runtime/releases/download/v0.3.10/phone-ios-simulator.zip) | Apple Silicon，iOS 16 及以上。iOS 17 起可在系统「设置 → App → Phone」中预设代理。 |
| harmony universal | 1.0.3 | [unsigned](https://github.com/aiphonebase/runtime/releases/download/v0.3.10/phone.hap) | HarmonyOS API 22 开发包。首次连接超时可打开原生代理面板。 |

Windows 安装器仅放在 GitHub Releases。Android 预览证书 SHA-256 为 `c9d51e39ae54ceeb573703bf81d2d3a25d7fd134acf3c40bf27db96a52cdc3d7`。
