# Phone Runtime

[Phone WebOS](https://phone.yxsbase.win/) 的原生客户端发行库。这里仅存放公开发行文件、版本清单与校验值，不存放开发源码、用户数据、登录链接或签名私钥。

## 分发约定

- 清单使用 manifest.json。下载链接固定到版本标签，版本标签发布后不移动。
- jsDelivr 用于加速清单和支持的轻量客户端文件。单文件、仓库大小、文件类型均受 [CDN 服务条款](https://github.com/jsdelivr/jsdelivr/blob/master/Terms%20of%20Use.md) 限制。缓存可能滞后，部分网络也可能无法访问。
- 本项目采用保守的体积预算。单个文件超过 5 MiB 或单版文件合计超过 15 MiB 时，超预算的包只发布到 GitHub Releases。这是项目约定，不是 CDN 官方配额。已压缩文件不保证能从 Git 增量压缩中获益。
- 下载后核对 SHA-256。校验值用于发现传输错误，不替代操作系统代码签名。不要在现有登录配置上覆盖不同签名的构建。

## v0.3.22

Windows 预览版 0.3.17.0 支持在 WebOS 标签栏管理 Chrome 应用窗口。

- 已安装 Chrome 时，Agent 可通过 windows.host_browser 选择 app 模式。网站在 Chrome 中打开，沿用 Chrome 选择的配置，无需安装插件。
- 支持切换、收起、恢复、分离和关闭。Chrome 窗口跟随 WebOS 内容区，仍保留系统边框和任务栏入口。空间不足时可使用独立窗口。控件读取和操作取决于 Chrome 和网站提供的可访问性信息。
- Windows 仍需 WebView2。安装包为自签名预览版，Windows 可能阻止运行。其他平台沿用上版。

[客户端下载](https://phone.yxsbase.win/?phone_download=1) · [安装包和校验文件](https://github.com/aiphonebase/runtime/releases/tag/v0.3.22)
