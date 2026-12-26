# Phone Runtime

[Phone WebOS](https://phone.yxsbase.win/) 的原生客户端发行库。这里仅存放公开发行文件、版本清单与校验值，不存放开发源码、用户数据、登录链接或签名私钥。

## 分发约定

- 清单使用 manifest.json。下载链接固定到版本标签，版本标签发布后不移动。
- jsDelivr 用于加速清单和支持的轻量客户端文件。单文件、仓库大小、文件类型均受 [CDN 服务条款](https://github.com/jsdelivr/jsdelivr/blob/master/Terms%20of%20Use.md) 限制。缓存可能滞后，部分网络也可能无法访问。
- 本项目采用保守的体积预算。单个文件超过 5 MiB 或单版文件合计超过 15 MiB 时，超预算的包只发布到 GitHub Releases。这是项目约定，不是 CDN 官方配额。已压缩文件不保证能从 Git 增量压缩中获益。
- 下载后核对 SHA-256。校验值用于发现传输错误，不替代操作系统代码签名。不要在现有登录配置上覆盖不同签名的构建。

## v0.3.8-win.1 · Windows 自签名预览版 · macOS 正式版

[自适应下载](https://phone.yxsbase.win/?phone_download=1) · [GitHub Releases](https://github.com/aiphonebase/runtime/releases/tag/v0.3.8-win.1) · [校验值](SHA256SUMS)

| 平台 | 版本 | 下载 | 限制 |
|---|---|---|---|
| windows x64 | 0.3.8 | [自签名预览版](https://github.com/aiphonebase/runtime/releases/download/v0.3.8-win.1/PhoneSetup.exe) | Windows x64 单文件安装器，需 WebView2 Runtime。使用自签名证书，Windows 可能提示未知发布者或阻止运行。 |
| macos arm64 | 0.3.8 | [release](https://github.com/aiphonebase/runtime/releases/download/v0.3.8-win.1/phone-mac.zip) | Apple Silicon 正式版，已通过 Developer ID 签名及 Apple 公证。解压后将 Phone Desktop 拖入「应用程序」。安装前请先退出旧版。 |
| linux x64 | 0.2.0 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.8-win.1/phone-linux-x64.tar.gz) | 需 glibc 2.38+、Chromium 和 libjansson.so.4。解压后运行 phone-linux。 |
| linux arm64 | 0.2.0 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.8-win.1/phone-linux-arm64.tar.gz) | 需 glibc 2.38+、Chromium 和 libjansson.so.4。解压后运行 phone-linux。 |
| android universal | 0.1.1 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.8-win.1/phone-preview.apk) | Android 8 及以上。独立预览签名，可与正式版共存，不继承正式版登录。 |
| ios arm64 | 0.2.0 | [simulator](https://github.com/aiphonebase/runtime/releases/download/v0.3.8-win.1/phone-ios-simulator.zip) | Apple Silicon，iOS Simulator 16 及以上。 |
| harmony universal | 1.0.1 | [unsigned](https://github.com/aiphonebase/runtime/releases/download/v0.3.8-win.1/phone.hap) | HarmonyOS API 22 开发包，供 DevEco Studio 调试。 |

鸿蒙包未签名，需自行签名。iOS 包无法在真机安装。Android 预览证书 SHA-256 为 `c9d51e39ae54ceeb573703bf81d2d3a25d7fd134acf3c40bf27db96a52cdc3d7`。

Windows 安装器仅通过 GitHub Releases 提供。请在运行前核对 SHA-256，无需导入任何根证书。旧版 ZIP 保留在历史发行记录中。
