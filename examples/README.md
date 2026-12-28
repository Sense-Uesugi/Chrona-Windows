[Chrona 首页](../README.md) / 示例文件

# 想先看看导入效果？

有自己的旅行记录，可以直接[导入 GPX 或 CSV](../guide/import.md)。这里的文件是可选的。它们没有使用任何人的行程，也不提供导航或精确道路参考。

**只想看效果，可以直接看图。** 在 GitHub 单个文件页可选 **Download raw file** 保存原始文件。 想打开下面的某个文件，在空白地图点 **选择轨迹文件**，已有行程时点右上角的 **导入**。预览时点 **取消** 就不会新增行程。

空白地图上的 **导入示例轨迹** 会带你查看另一条内置路线的保存提示。只有点 **保存示例到此库** 才会写入当前库。保存过的示例会参与统计，即使移出回顾，原件也会留在资料库里。

## 一张图里看三年的旅行

[查看三年江南旅行 GPX](travels.gpx) · [下载示例合集](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.12.0-preview.1/Chrona-sample-trips.zip) · 3 个行程，6 段，983 个点。

![三年间的三次虚构旅行，轨迹经过江南不同城市。左侧时间线只列最后一天。](../guide/images/travels.png)

地图上点 **全部**，再从右侧调色板选 **时间分色**。把时间条从左拖到右，看看同一张地图怎样从一趟旅行变成三年足迹。点左栏 **只看这一天**，就能只看最近那一天。

| 选哪个月 | 这趟旅程 | 记录点 |
| --- | --- | ---: |
| 2024 年 4 月 | 13 至 14 日，从杭州到宁波 | 218 |
| 2025 年 10 月 | 3 至 4 日，从上海到南京 | 319 |
| 2026 年 5 月 | 1 至 2 日，绕太湖再到上海 | 446 |

每次旅行都有两天，夜间没有记录。每一天是独立的轨迹段，第二天不会用一条直线把整晚连起来。最后一天单独查看是 198 个点。地名来自真实底图，路线为按城市大致位置构造的示意线。示例里的日期按 `Asia/Shanghai` 显示。

<details>
<summary>对照三年的地图和最后一天</summary>

![2024 年春天，从杭州到宁波，两段共 218 个点。](../guide/images/year-2024.png)

![2025 年秋天，从上海到南京，两段共 319 个点。](../guide/images/year-2025.png)

![2026 年五月，绕太湖再到上海，两段共 446 个点。](../guide/images/year-2026.png)

![只看 2026 年 5 月 2 日，剩下一段、198 个点。](../guide/images/last-day.png)

</details>

## 同一个地方，隔了几年再来

[下载三次散步 GPX](three-walks.gpx) · 3 个行程，每次 95 个点，共 285 个点。[看地图和回放](../guide/start.md)

三次散步分别发生在 2024 年 4 月 6 日、2025 年 8 月 16 日和 2026 年 12 月 20 日。每次都是 09:00 至 09:47，都在同一个路口停过，又绕回原处。

[下载示例照片 JPG](morning.jpg) · 一张日出插画，只有模拟拍摄时间 **2026 年 12 月 20 日 09:08** 和时差 `+08:00`，没有定位。只用三次散步时，刚好能匹配冬日散步的第 17 个点。[看看怎样匹配](../guide/start.md#加一张没有定位的照片)

## 跨午夜的 CSV

[下载六个点的 CSV](midnight.csv) · WGS84、Unix 秒。按上海时间查看，午夜前 2 个点，午夜后 4 个点。[对照时间列和分日](../guide/import.md#用六个点试一遍)

## 下载和使用

既可以按上面的链接取一份文件，也可以解压随版的 `Chrona-sample-trips.zip`，按说明挑选。里面还包含一份手机暂停后继续记录的 `two-parts.gpx`，前后两段分别为 80 点和 19 点。手机操作见 [Android 版](../ANDROID.md)。

在 GitHub 文件页可用右上角的下载按钮[保存单个原文件](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-files-from-github#downloading-a-single-file)。不要把网页另存为轨迹。照片请下载原 JPG，转发或截图可能丢掉时间。

上面的点数和日期只对应各自文件。资料库里有其他记录时，全库统计可能不同。请保留你自己的回顾时区，无需为了样例更改它。

## 图片和地图来源

电脑端使用 Windows 1.12.0 预览版的内置地图和虚构轨迹。手机图来自 Android 1.11.0 模拟环境。地图参考资料来自 [Natural Earth](https://www.naturalearthdata.com/) 和 [GeoNames](https://www.geonames.org/)（[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)），城镇资料经过筛选、去重、部分翻译与分块。完整来源见[地图说明](../MAPS.md)。这些示例不包含在线图块。

[导入自己的文件](../guide/import.md) · [反馈导入效果](../CONTRIBUTING.md)
