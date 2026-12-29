[Chrona 首页](README.md) / 反馈

# 哪段旅行还没能好好放上地图？

可以从一句话开始。比如「我把旅行中的六份文件导入了，想把它们放进同一个旅程簿，但不知道从哪里选日期」。

Chrona 目前以试用软件和使用说明的方式提供，暂不接受程序源码提交。**只需要说出问题，真实轨迹留在你的设备上。**

## 选一种反馈方式

先在 [Issues](https://github.com/Sense-Uesugi/Chrona-Windows/issues) 搜索相同现象。没有找到时，选一个表单，用文字或虚构例子描述问题。安全问题请[私下报告](SECURITY.md)。

[遇到问题](https://github.com/Sense-Uesugi/Chrona-Windows/issues/new?template=01-problem.yml) · [体验与文档建议](https://github.com/Sense-Uesugi/Chrona-Windows/issues/new?template=02-feedback.yml) · [导入格式](https://github.com/Sense-Uesugi/Chrona-Windows/issues/new?template=03-format.yml)

另一端的反馈请到 [Chrona for Android](https://github.com/Sense-Uesugi/Chrona-Android/issues/new/choose)。

| 遇到什么 | 请选择 | 最有帮助的细节 |
| --- | --- | --- |
| 文件不能读、地图卡顿、回放位置不对 | 遇到问题 | 平台和版本、点击顺序、希望看到什么、实际出现什么 |
| 不好找、步骤绕、翻译或说明不清楚 | 体验与文档建议 | 想完成的事、页面标题和原句、哪种改法更容易理解 |
| 希望读入另一种文件 | 导入格式 | 通用列名、坐标系、时间单位、时区、怎样区分不同段 |

在 **更多 → 本地资料库** 找到版本号。不要把旁边的保存路径一起贴出。报告卡顿时可以补上大约点数、显示方式、发生在打开、拖动还是缩放时。

## 一段可以直接套用的文字

```text
Windows 1.15.2，使用示例 travels.gpx，回顾时区为 Asia/Shanghai。
我选了 2026 年 5 月，想看这次旅行第二天的路。
接下来点了……
我以为会看到……
实际看到了……
```

只写自己试过的步骤即可。可以从[三个旅行场景](examples/README.md)选择较接近的一个。没有软件也可以指出看不懂的说明。

## 希望支持一种新格式

如果新设备把纬度放在经度前面、把时间存成 Unix 毫秒，可以写两行虚构数据，再补充“坐标为 WGS84，两行同属一段”。

```csv
time_ms,lat,lon
1775404780000,31.231000,121.471000
1775404790000,31.231040,121.471100
```

列名、单位、应用版本和导出方式知道多少写多少。不清楚的填未知。不要复制自己导出的原文件，只有规则描述也可以。

## 发送前再看一眼

- 姓名删掉、坐标平移，仍可能从路线形状和时间认出一个人。请使用虚构数据。
- 不要附上真实 GPX、CSV、照片、资料库、备份、整理文件、日志全文、设备编号、目录或密钥。截图也请避开隐私内容和系统通知。
- 可能涉及越权访问或意外泄露时，请走[私密报告方式](SECURITY.md)，不要公开细节。

[隐私说明](PRIVACY.md) · [Android 版](ANDROID.md)
