# Phone Runtime

[Phone WebOS](https://phone.yxsbase.win/) 的原生客户端发行库。这里仅存放公开发行文件、版本清单与校验值，不存放开发源码、用户数据、登录链接或签名私钥。

## 分发约定

- 清单使用 manifest.json。下载链接固定到版本标签，版本标签发布后不移动。
- jsDelivr 用于加速清单和支持的轻量客户端文件。单文件、仓库大小、文件类型均受 [CDN 服务条款](https://github.com/jsdelivr/jsdelivr/blob/master/Terms%20of%20Use.md) 限制。缓存可能滞后，部分网络也可能无法访问。
- 本项目采用保守的体积预算。单个文件超过 5 MiB 或单版文件合计超过 15 MiB 时，超预算的包只发布到 GitHub Releases。这是项目约定，不是 CDN 官方配额。已压缩文件不保证能从 Git 增量压缩中获益。
- 下载后核对 SHA-256。校验值用于发现传输错误，不替代操作系统代码签名。不要在现有登录配置上覆盖不同签名的构建。

## v0.3.21

Windows 预览版 0.3.16.2 新增 Host Browser。WebOS 可以在本机 Chrome 中新开可见窗口，沿用该浏览器已有的网站登录状态。无需插件或调试端口，登录资料留在 Chrome 内。

- 支持查看可访问控件、打开链接、提交受支持的搜索和关闭本次创建的窗口。网站的可访问性实现会影响可用操作。
- Windows 仍需 WebView2。Chrome 为可选依赖。多账号环境由 Chrome 选择打开窗口的用户配置，请确认使用了预期账号。
- 安装包为自签名预览版，Windows 可能阻止运行。其余平台沿用上一版本。

[客户端下载](https://phone.yxsbase.win/?phone_download=1) · [安装包和校验文件](https://github.com/aiphonebase/runtime/releases/tag/v0.3.21)
