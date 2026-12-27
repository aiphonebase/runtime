# Phone Runtime

[Phone WebOS](https://phone.yxsbase.win/) 的原生客户端发行库。这里仅存放公开发行文件、版本清单与校验值，不存放开发源码、用户数据、登录链接或签名私钥。

## 分发约定

- 清单使用 manifest.json。下载链接固定到版本标签，版本标签发布后不移动。
- jsDelivr 用于加速清单和支持的轻量客户端文件。单文件、仓库大小、文件类型均受 [CDN 服务条款](https://github.com/jsdelivr/jsdelivr/blob/master/Terms%20of%20Use.md) 限制。缓存可能滞后，部分网络也可能无法访问。
- 本项目采用保守的体积预算。单个文件超过 5 MiB 或单版文件合计超过 15 MiB 时，超预算的包只发布到 GitHub Releases。这是项目约定，不是 CDN 官方配额。已压缩文件不保证能从 Git 增量压缩中获益。
- 下载后核对 SHA-256。校验值用于发现传输错误，不替代操作系统代码签名。不要在现有登录配置上覆盖不同签名的构建。

## v0.3.19 · 系统唤醒与后台任务

[Phone 客户端下载](https://phone.yxsbase.win/?phone_download=1) · [校验值](SHA256SUMS)

Windows、Linux、Android、鸿蒙、macOS新增系统恢复事件。WebOS 合并计划提醒、恢复队列并重新核验任务。系统可能推迟执行，本版不保证杀进程后实时唤醒。

Windows 安装器仅放在 GitHub Releases。Android 沿用预览签名。iPhone、Apple TV 经 TestFlight 内测。鸿蒙公开包需自行签名，真机内测独立分发。

| 平台 | 版本 | 渠道 | 说明 |
|---|---|---|---|
| windows x64 | 0.3.14.0 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.19/PhoneSetup.exe) | Runtime 0.3.14。支持电源恢复和窗口定时提醒。需 WebView2，自签名预览版，Windows 可能阻止运行。升级保留用户数据。 |
| macos arm64 | 0.3.14 | [release](https://github.com/aiphonebase/runtime/releases/download/v0.3.19/phone-mac.zip) | Apple Silicon，已通过 Apple 公证。支持睡眠恢复和窗口定时提醒。自定义代理需 macOS 14+。 |
| linux x64 | 0.2.9 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.19/phone-linux-x64.tar.gz) | 按系统服务支持接收休眠恢复和网络信号。解压运行 python3 install.py，需 glibc 2.38+、Chromium、libjansson、GIO、xdg-utils 和 gdbus。 |
| linux arm64 | 0.2.9 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.19/phone-linux-arm64.tar.gz) | 按系统服务支持接收休眠恢复和网络信号。解压运行 python3 install.py，需 glibc 2.38+、Chromium、libjansson、GIO、xdg-utils 和 gdbus。 |
| android universal | 0.1.9 | [preview](https://github.com/aiphonebase/runtime/releases/download/v0.3.19/phone-preview.apk) | Android 8 起，沿用预览签名。支持网络、解锁提醒与一次性 JobScheduler 作业，系统可延迟执行。 |
| ios arm64 | 0.2.6 | [simulator](https://github.com/aiphonebase/runtime/releases/download/v0.3.19/phone-ios-simulator.zip) | 仅适用于 Apple Silicon 上的 iOS 16+ 模拟器。支持窗口控制、脚本、截图。iPhone 通过 TestFlight 内测。 |
| harmony universal | 1.0.10 | [unsigned](https://github.com/aiphonebase/runtime/releases/download/v0.3.19/phone.hap) | HarmonyOS API 22 未签名开发包，需自行签名。支持网络恢复和 WorkScheduler 一次性作业，调度时间由系统决定。 |
