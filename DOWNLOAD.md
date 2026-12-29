[Windows 首页](README.md) / 试用包

# Windows 1.15.2 · 下载与打开

在电脑上整理多年旅行、地点和照片。适用于 64 位 x64 Windows，需要支持 WebGL 2 的 WebView2。

**未做 Windows 代码签名。** 请核实来源，先看[试用条款](TERMS.md)。如果系统阻止运行，请保留提示并联系提供者。无需关闭系统保护。

## 已经有 Chrona 的电脑

先在原程序里做[资料库备份和单独导出](guide/your-data.md)。如果使用过收藏、时间线整理、手绘路线、旅程簿或照片地图，请分别导出，并保留照片原片。关闭正使用同一库的旧窗口，保留旧程序和资料。

**换文件夹解压也可能打开原先选过的默认资料库。** 免安装只指程序的打开方式。行程和设备设置会保存在电脑上，搬走程序文件夹不会搬走整份资料。

## 下载免安装版

[**下载 Windows ZIP · 26.51 MiB**](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.15.2-preview.1/Chrona-1.15.2-Windows-x64-preview.zip) · [GitHub 发布页](https://github.com/Sense-Uesugi/Chrona-Windows/releases/tag/v1.15.2-preview.1) · [文件校验表](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.15.2-preview.1/SHA256SUMS.txt)

下载文件名为 `Chrona-1.15.2-Windows-x64-preview.zip`。请勿下载页面自动生成的 **Source code** 压缩包来安装应用，其中只有公开文档和示例。

> ZIP 里的「打开前请读」写有“尚未公开”。这句话描述打包当天的状态。本次发布沿用当时核验过的同一份文件，未重新打包。请核对下方摘要和[试用条款](TERMS.md)。

## 第一次打开

1. 建议使用较新的 Windows x64 电脑，检查是否有支持 WebGL 2 的图形环境和 Microsoft Edge WebView2 Runtime。缺少运行时时，可查看[微软官方的 WebView2 下载页](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)。本包没有附带运行时。
2. 核对文件后用“全部解压缩”解到新目录，阅读 `打开前请读.txt`，再打开 `Chrona.exe`。不需要从项目源码编译。
3. 在 **更多 → 本地资料库** 检查位置。第一次使用新库，要明确选择并保存 **回顾时区**。建议按自己习惯的日期划分选择，例如 `Asia/Shanghai`。
4. [导入一趟自己的 GPX 或 CSV](guide/import.md)。确认前能取消，确认后会保留完整原件，暂时不能永久删除单趟行程。只想看效果可以直接[看三年足迹示例](examples/README.md)。

看不到已有记录时，先别重新导入。检查 **资料库与启动设置**，以及地图上的时间范围。旧开发版的默认目录可能和本版不同。若提示旧库需要升级，请先保留整个旧目录，[创建并核对升级副本](guide/your-data.md#只有旧资料库文件夹怎么办)。

## 核对这份文件

**26.51 MiB**　27,800,295 字节

文件名为 `Chrona-1.15.2-Windows-x64-preview.zip`。

SHA-256

`d4a53478ff274ca0c174a072316a4d20122d5272bdb89f04e68c5f137be686d6`

在下载文件所在目录打开 Windows PowerShell，执行下面一行。使用其他设备时，可用可信的本地 SHA-256 校验工具检查安装包，无需上传文件。

把输出的 64 位摘要与上面逐位比对，字母大小写不影响结果。如果不一致，请停止使用。校验只说明文件是否相同，仍需确认来源。

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\Chrona-1.15.2-Windows-x64-preview.zip').Hash
```

解压后的 `Chrona.exe` 摘要为 `e529c64d3d0751af5c82968ef5a6400b2834ef029e91a88e1dc77e917067be93`。包内的 `SHA256SUMS.txt` 对应解压后的文件，发布附件中的同名清单对应下载前的 ZIP 和其他附件。

## 这版有什么

打开地图，点 **只看地图** 收起时间线。点 **轨迹** 可以搜索、筛选、回放。默认隐藏可疑的长连线，无需重新导入。[操作图解](guide/map.md)

默认内置全球参考图，**未提供额外的中国区离线街道包**。选用在线底图或联网查地名会访问相应服务。卫星与混合底图使用的 EOX 2025 影像仅限非商业使用。[地图与许可](MAPS.md) · [数据与隐私](PRIVACY.md)

已核对软件包与内嵌界面，用虚构轨迹在无窗口环境检查过地图、筛选、列表返回和回放。程序首次显示地图可能需要等待。**尚未验证本版 Windows 原生窗口、全新电脑启动、旧库升级或跨设备恢复。** 重要资料请保留原件和备份。

## 资料与校验附件

只用软件时下载上面的主程序包即可。示例完全可选，拿到自己的 GPX 或 CSV 就可以开始。示例文件和第三方源码包沿用首发版本，文件名或说明可能保留当时的版本号。独立边界数据包也沿用首发版本。公开试用范围见[试用条款](TERMS.md)。

- Windows 第三方软件声明　[`Chrona-1.15.2-Windows-THIRD-PARTY-NOTICES.txt`](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.15.2-preview.1/Chrona-1.15.2-Windows-THIRD-PARTY-NOTICES.txt)
- 第三方 MPL 组件源码　[`Third-party-MPL-2.0-sources-Windows-1.12.0-Android-1.11.0.zip`](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.15.2-preview.1/Third-party-MPL-2.0-sources-Windows-1.12.0-Android-1.11.0.zip)
- Windows 边界数据与许可　[`Chrona-1.12.0-map-data.zip`](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.15.2-preview.1/Chrona-1.12.0-map-data.zip)
- 可选示例文件合集　[`Chrona-sample-trips.zip`](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.15.2-preview.1/Chrona-sample-trips.zip)
- 以上五份文件（含主程序包）的 SHA-256 清单　[`SHA256SUMS.txt`](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.15.2-preview.1/SHA256SUMS.txt)

声明也随 ZIP 提供。边界数据已内置，独立数据包和第三方组件源码供查阅，按各自许可提供，无需安装。[详细说明](THIRD-PARTY.md)

[Android 版](ANDROID.md) · [描述使用问题](CONTRIBUTING.md) · [私下报告安全问题](SECURITY.md)
