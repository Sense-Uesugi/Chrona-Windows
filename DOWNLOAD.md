[Windows 首页](README.md) / 试用包

# Windows 1.12.0 · 下载与打开

在电脑上整理多年旅行、地点和照片。适用于 64 位 x64 Windows，需要支持 WebGL 2 的 WebView2。

**未做 Windows 代码签名。** 请核实来源，先看[试用条款](TERMS.md)。如果系统阻止运行，请保留提示并联系提供者。无需关闭系统保护。

## 已经有 Chrona 的电脑

先在原程序里做[资料库备份和单独导出](guide/your-data.md)。如果使用过收藏、时间线整理、手绘路线、旅程簿或照片地图，请分别导出，并保留照片原片。关闭正使用同一库的旧窗口，保留旧程序和资料。

**换文件夹解压也可能打开原先选过的默认资料库。** 免安装只指程序的打开方式。行程和设备设置会保存在电脑上，搬走程序文件夹不会搬走整份资料。

## 下载免安装版

[**下载 Windows ZIP · 26.45 MiB**](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.12.0-preview.1/Chrona-1.12.0-Windows-x64-preview.zip) · [GitHub 发布页](https://github.com/Sense-Uesugi/Chrona-Windows/releases/tag/v1.12.0-preview.1) · [文件校验表](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.12.0-preview.1/SHA256SUMS.txt)

下载文件名为 `Chrona-1.12.0-Windows-x64-preview.zip`。请勿下载页面自动生成的 **Source code** 压缩包来安装应用，其中只有公开文档和示例。

> ZIP 里的「打开前请读」写有“尚未公开”。这句话描述打包当天的状态。本次发布沿用当时核验过的同一份文件，未重新打包。请核对下方摘要和[试用条款](TERMS.md)。

## 第一次打开

1. 建议使用较新的 Windows x64 电脑，检查是否有支持 WebGL 2 的图形环境和 Microsoft Edge WebView2 Runtime。缺少运行时时，可查看[微软官方的 WebView2 下载页](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)。本包没有附带运行时。
2. 核对文件后用“全部解压缩”解到新目录，阅读 `打开前请读.txt`，再打开 `Chrona.exe`。不需要从项目源码编译。
3. 在 **更多 → 本地资料库** 检查位置。第一次使用新库，要明确选择并保存 **回顾时区**。建议按自己习惯的日期划分选择，例如 `Asia/Shanghai`。
4. [导入一趟自己的 GPX 或 CSV](guide/import.md)。确认前能取消，确认后会保留完整原件，暂时不能永久删除单趟行程。只想看效果可以直接[看三年足迹示例](examples/README.md)。

看不到已有记录时，先别重新导入。检查 **资料库与启动设置**，以及地图上的时间范围。旧开发版的默认目录可能和本版不同。若提示旧库需要升级，请先保留整个旧目录，[创建并核对升级副本](guide/your-data.md#只有旧资料库文件夹怎么办)。

## 核对这份文件

**26.45 MiB**　27,736,181 字节

文件名为 `Chrona-1.12.0-Windows-x64-preview.zip`。

SHA-256

`f3e9662bc3675de2b196e4a116f5033148729ab5ef3f72666a17d1e54ab2ccd9`

在下载文件所在目录打开 Windows PowerShell，执行下面一行。使用其他设备时，可用可信的本地 SHA-256 校验工具检查安装包，无需上传文件。

把输出的 64 位摘要与上面逐位比对，字母大小写不影响结果。如果不一致，请停止使用。校验只说明文件是否相同，仍需确认来源。

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\Chrona-1.12.0-Windows-x64-preview.zip').Hash
```

解压后的 `Chrona.exe` 摘要为 `5e03677b0116eb9f5df8acb711d91547954ce3489c93afb25c03bef8cee8bfb6`。包内的 `SHA256SUMS.txt` 对应解压后的文件，发布附件中的同名清单对应下载前的 ZIP 和其他附件。

## 这版有什么

从地图寻找同一地点的历次到访，在时间线回看某天，查看历年变化，整理旅程簿与照片。可用内置全球参考图，**未提供额外的中国区离线街道包**。街道、卫星与联网查地名会访问外部服务。[地图与许可](MAPS.md) · [数据与隐私](PRIVACY.md)

本预览版已用虚构记录核对程序内的界面、日期和导入结果。原生窗口、在全新电脑启动、覆盖升级和跨设备恢复仍待验证。重要记录请保留独立原件和备份。

## 资料与校验附件

只用软件时下载上面的主程序包即可。示例完全可选，拿到自己的 GPX 或 CSV 就可以开始。包内说明保留了打包时的审阅字样。公开试用范围见[试用条款](TERMS.md)。

- Windows 第三方软件声明　[`Chrona-1.12.0-Windows-THIRD-PARTY-NOTICES.txt`](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.12.0-preview.1/Chrona-1.12.0-Windows-THIRD-PARTY-NOTICES.txt)
- 第三方 MPL 组件源码　[`Third-party-MPL-2.0-sources-Windows-1.12.0-Android-1.11.0.zip`](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.12.0-preview.1/Third-party-MPL-2.0-sources-Windows-1.12.0-Android-1.11.0.zip)
- Windows 边界数据与许可　[`Chrona-1.12.0-map-data.zip`](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.12.0-preview.1/Chrona-1.12.0-map-data.zip)
- 可选示例文件合集　[`Chrona-sample-trips.zip`](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.12.0-preview.1/Chrona-sample-trips.zip)
- 以上五份文件（含主程序包）的 SHA-256 清单　[`SHA256SUMS.txt`](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.12.0-preview.1/SHA256SUMS.txt)

声明也随 ZIP 提供。边界数据已内置，独立数据包和第三方组件源码供查阅，按各自许可提供，无需安装。[详细说明](THIRD-PARTY.md)

[Android 版](ANDROID.md) · [描述使用问题](CONTRIBUTING.md) · [私下报告安全问题](SECURITY.md)
