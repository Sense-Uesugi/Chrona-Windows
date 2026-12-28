# Chrona for Windows · 从一趟旅行到一生的足迹

[**下载 Windows x64 · 1.12.0 预览版**](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.12.0-preview.1/Chrona-1.12.0-Windows-x64-preview.zip)　[安装与校验](DOWNLOAD.md)　[Android 版](https://github.com/Sense-Uesugi/Chrona-Android)　[English](README.en.md)

手机里的旅行记录、运动手表导出的徒步路线、攒了几年的 GPS 文件，都可以收进同一张地图。下次旅行回来，再把新的一段加进去。

**Chrona 把原文件和轨迹保存在你的设备上。** 平时可以离线看地图。记得时间，就翻到那一天。只记得地点，就从地图上找回你去过的几次。

> **免安装 ZIP，26.45 MiB，未签名。** 请先[核对文件](DOWNLOAD.md)，解压后运行 `Chrona.exe`。用过旧版的电脑可能直接打开原资料库，请先[备份](guide/your-data.md)。

[导入我的轨迹](guide/import.md) · [三年示例](examples/README.md) · [查看版本说明](https://github.com/Sense-Uesugi/Chrona-Windows/releases/tag/v1.12.0-preview.1) · [反馈](CONTRIBUTING.md)

![Windows 版的足迹地图。几年的旅行按时间着色，左边可以翻看当天的行程。](guide/images/travels.png)

*图中是虚构的三年旅行，用软件内置的本地底图显示。[查看 GPX](examples/travels.gpx) · [下载示例合集](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.12.0-preview.1/Chrona-sample-trips.zip) · [地图数据与署名](MAPS.md)*

## 先放进一趟自己的旅行

1. [打开 Windows 版](DOWNLOAD.md)，设置并保存资料库的 **回顾时区**。例如想一直按北京时间划分每天，可以选 `Asia/Shanghai`。
2. 点 **选择轨迹文件**，挑一份熟悉的 GPX 或 CSV。核对日期和点数。CSV 还要确认坐标、时间单位，完成整份文件的校验。
3. 确认保存，点 **全部** 看全程。试试按 **年、月、日** 缩小时间范围，点一条线回放。以后每次旅行回来，再点右上角的 **导入**。

**先留好自己的原件。** 保存前可以取消。保存后，移出回顾仍会保留原文件和轨迹，暂时不能永久删除单趟行程。只想看效果，可以直接看[示例图和文件](examples/README.md)，不用先把它们放进自己的资料库。

## 记录多起来以后

| 想知道什么 | 从哪里开始 |
| --- | --- |
| 上次来这里，是哪一年？ | 从一次停留点 **查这里**，选全部时间，回放当时走过的路。[看一次地点回顾](guide/start.md#找最早的一次停留) |
| 去年走了多远，哪几个月在路上？ | 在 **总览** 看里程、活跃日和出行方式，点日期回到地图。[看历年变化](guide/map.md#这一年去了哪里) |
| 那张没记位置的照片是在哪儿拍的？ | 在 **照片地图** 按拍摄时间查当时的记录，由你决定是否采用。[看照片匹配](guide/start.md#加一张没有定位的照片) |
| 怎样把几天的路、照片和小记放在一起？ | 在地图选择日期，建一份 **旅程簿**。不连续的行程也可以放进 **经历合集**。[整理一趟旅行](guide/map.md#把几天收进旅程簿) |
| 换电脑后，十年的记录和整理还在吗？ | 定期做整库备份，再导出用过的五类本机整理，另存照片原片。[按清单备份与恢复](guide/your-data.md) |

## 电脑和手机

Windows **1.12.0** 适合集中导入、整理与回顾。[Android **1.11.0**](ANDROID.md) 可以在路上主动记录，也能导入文件。两端各自保存，暂时没有自动同步。用手机记录后，可以[把 GPX 带回电脑](guide/android.md#手动带到电脑)。

两版都提供闭源预览。使用本地底图可以离线回顾。选用在线街道或卫星地图时，服务商会收到所看区域的图块请求。[数据和隐私](PRIVACY.md)

## 告诉我们，你还想找回哪一段路

说说你想做什么、卡在哪里，或者哪种设备的文件还读不进来。**不用提供真实轨迹。** 可以发两行虚构数据，或只说列名和时间单位。

[提交反馈](https://github.com/Sense-Uesugi/Chrona-Windows/issues/new/choose) · [反馈指南](CONTRIBUTING.md) · [私下报告安全问题](SECURITY.md)

---

由 [Sense-Uesugi](https://github.com/Sense-Uesugi) 维护 · [使用条款](TERMS.md) · [第三方声明](THIRD-PARTY.md) · [地图署名](MAPS.md) · 闭源试用，请分享仓库链接，勿转发软件包。
