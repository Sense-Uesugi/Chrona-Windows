# Chrona 的地图和地名从哪里来

**导入旅行记录、看路线和回放都可以离线完成。** 打开地图，检查底图是否选了 **本地**。如果以前切到过在线底图，应用可能记住上次的选择。想在断网前准备好地图，先切回本地，再放大到打算查看的地方。

## 为什么有些地方只有一条线

Windows 和 Android 都内置了全球参考图，适合看一趟旅行跨过哪些城市、河流和山脉。放大到路口时，有时只剩轨迹、网格和比例尺。可以点开轨迹核对记录时间和点数。底图缺一条小路，不代表导入丢了一个点。

| 你在看什么 | 用到的资料 | 需要联网吗 |
| --- | --- | --- |
| 本地地图、手机记录画面 | Natural Earth 的陆地、主要道路、铁路、河湖和地名，另有 GeoNames 城镇标注 | 不需要 |
| 离线找城市、统计到过的城市 | Natural Earth 城市参考点。地图上能看见的地名不一定都能搜到 | 不需要 |
| Windows 的点亮地图 | 世界和参考城市用 Natural Earth。省级、地市和区县用下方列出的独立边界数据 | 不需要 |
| 高清街道、夜色 | OpenFreeMap 的矢量地图 | 需要 |
| 卫星、混合 | EOX 的 2025 年全球合成影像。混合还叠加 OpenFreeMap 的道路和标注 | 需要 |
| 地形 | EOX Terrain Light 和 OpenFreeMap | 需要 |
| 区域航拍 | 只在选中航拍来源、放大到对应区域后请求 | 需要 |
| 经典街道 | OpenStreetMap 的地图图块 | 需要 |
| 高级设置里的 MapTiler 底图或联网查地名 | 需自己配置密钥，费用取决于所选方案 | 需要 |

## 怎样换底图

电脑右上角点 **街道** 或 **卫星**，点叠层图标看其余选项。手机点日期栏右侧的底图名称，选好后点 **完成**。高清街道、夜色、卫星、混合与地形都无需注册或填写密钥。路线看不清时试试 **突出轨迹**。遇到网络故障，可以点 **重试底图**，也可以切回 **本地**。

**回顾日期只筛选轨迹。** 全球卫星图使用 2025 年的合成影像，分辨率约 10 米。想认清路口，选 **混合** 看路名，或者切到 **高清街道**。在线影像没有打包进应用，覆盖和可用性会随服务而变。

### 卫星、街道和地形的来源

- **卫星与混合的全球影像**　EOxCloudless [https://cloudless.eox.at](https://cloudless.eox.at/) by [EOX IT Services GmbH](https://eox.at/) (Contains modified Copernicus Sentinel data 2025)。仅限非商业使用，适用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)。分享影像时，按 [EOX 署名要求](https://cloudless.eox.at/license-non-commercial)在图内或紧邻图片处保留清晰的署名，线上发布请带上链接。
- **街道与文字**　[OpenFreeMap](https://openfreemap.org/) · [© OpenMapTiles](https://openmaptiles.org/) · Data from [OpenStreetMap](https://www.openstreetmap.org/copyright)。
- **地形**　[EOX::Maps](https://maps.eox.at/) 提供 Terrain Light。Data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors and [others](https://maps.eox.at/#data), Rendering © [EOX](https://eox.at/)。

Chrona 在设备上绘制地图样式，按你的设置调整明暗和饱和度，叠加个人轨迹。

### 需要局部航拍时

航拍增强默认关闭。在 **卫星** 或 **混合** 里选择相应地区，再放大到覆盖范围。未覆盖处仍显示全球影像。拍摄时间和清晰度因地区而异。

| 地区 | 来源 |
| --- | --- |
| 日本 | [国土地理院](https://maps.gsi.go.jp/development/ichiran.html) · GRUS画像（© Axelspace） |
| 瑞士 | [© swisstopo · SWISSIMAGE](https://www.swisstopo.admin.ch/en/orthoimage-swissimage) |
| 法国本土 | [© IGN · BD ORTHO®](https://cartes.gouv.fr/rechercher-une-donnee/dataset/IGNF_BD-ORTHO) |
| 美国本土 | [USDA · USGS The National Map](https://www.usgs.gov/programs/national-geospatial-program/national-map) |

## 为什么同一趟旅行会显示不同的城市

记录旁的“附近”表示在同一参考区域内，找到距记录点 25 公里内最近的参考城市。城镇标注只帮助读图。Windows 的地市和区县则按简化轮廓判断。经过一座城市的郊外，可能点亮了这个地市，却没靠近任何参考城市。

点亮地图默认包括经过和飞越。想回想在哪儿歇过脚，可以勾选 **只看停留**。停留由连续记录推算。边界附近、海面或资料不完整的地方可能漏计或错分。地图用于回顾，不能代替导航、正式界线或到访证明。

## 哪些操作会把信息发到网上

- 切到在线底图后，服务商会收到所看区域和缩放级别对应的图块请求，可能据此推断你在看哪里。切回本地可停止后续在线底图请求。
- 即便底图选了本地，主动勾选联网搜索并提交地名，仍会把搜索文字和密钥发给 MapTiler。想完全离线，可用本地城市搜索或直接输入经纬度。
- 这些请求不会附上整条轨迹、照片、备注或导入原件。搜索文字本身也可能透露住址。不要把服务密钥放进反馈截图。

本预览面向个人行程回顾。项目未声明获得任何特定地区的地图审核批准。使用或分享地图前，请了解所在地及相关服务的适用要求。

## 地图资料与许可

**两端内置的全球参考图。** [Natural Earth](https://www.naturalearthdata.com/about/terms-of-use/) 将地图数据置于公有领域。Chrona 简化了部分名称和轮廓，并按显示范围整理。全球参考表包含 [242 个国家或地区轮廓](https://www.naturalearthdata.com/downloads/50m-cultural-vectors/50m-admin-0-countries-2/)和 [7,342 个城市参考点](https://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-populated-places/)。

**两端内置的城镇标注。** [GeoNames](https://www.geonames.org/) 的 [cities500 数据](https://download.geonames.org/export/dump/readme.txt)按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 提供。Chrona 使用 2026 年 12 月 26 日快照，筛选与去重后选取部分中文别名，调整显示优先级，转换坐标并分块。转载这层地名时，请保留来源、许可链接和改动说明。

**Windows 点亮地图的边界。** © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · [Open Database License 1.0（ODbL）](https://opendatacommons.org/licenses/odbl/1-0/)。使用 [Geofabrik 中国区数据](https://download.geofabrik.de/asia/china.html)的 2026 年 12 月 25 日快照，筛选行政区、拼合闭合轮廓、简化并压缩坐标。台湾的省级轮廓取自 [geoBoundaries](https://www.geoboundaries.org/) 的 [2019 年中国省级数据](https://www.geoboundaries.org/api/current/gbOpen/CHN/ADM1/)，该条目标注为公有领域，原图由 [Newfraferz87 在 Wikimedia Commons 发布](https://commons.wikimedia.org/wiki/File:China_blank_province_map.svg)。仅抽取这一轮廓并转换坐标精度。

> 想复用这份边界数据，可在 Windows 发行附件中查找 [`Chrona-1.12.0-map-data.zip`](https://github.com/Sense-Uesugi/Chrona-Windows/releases/download/v1.15.2-preview.1/Chrona-1.12.0-map-data.zip)。其中的 `china.json` 是完整、可机器读取的衍生数据库，按 ODbL 1.0 提供，含格式说明。Windows 版已内置该数据，日常看图无需另装。Android 版不含这份数据。这个压缩包不提供街道底图，也不含任何人的轨迹。

<details>
<summary>查看参考图版本与点亮范围</summary>

- Natural Earth 国家或地区轮廓采用 1∶5,000 万数据 5.1.1，城市参考点采用 1∶1,000 万数据 5.1.2。其他 1∶1,000 万图层中，海岸线为 5.0.0-pre9，铁路为 4.1.0，道路、湖泊、河流与湖泊中心线、地理区域点和高程点为 5.0.0。
- 点亮地图收录 34 个省级、341 个地级或同级、2,869 个区县或同级单元。地市视图另列 4 个直辖市。带星号的 12 个单元只包含能拼合的下级轮廓，还有 14 个单元没有可闭合轮廓，未单独收录。台湾只补充了省级轮廓。覆盖比例按当前图层收录的单元计算。

</details>

## 如果要分享图片

公开前先检查起点、终点、地名、时间和照片。即使隐藏首尾，路线形状仍可能让人认出位置。只想展示路线时，Windows 的 **足迹海报** 可以直接画轨迹，不叠加街道或卫星影像。

转发带底图的截图时，保留图上的署名。缩小后字太小，可以在图片旁补上来源和许可链接。含 OpenStreetMap 数据的图片请参阅[署名指引](https://osmfoundation.org/wiki/Licence/Attribution_Guidelines)。使用上述衍生边界公开制图时，还要留意 [ODbL 第 4.6 节](https://opendatacommons.org/licenses/odbl/1-0/)对提供数据或完整变更方法的要求。

在线图块和卫星影像没有随应用分发。请遵守 [OpenStreetMap 图块使用规则](https://operations.osmfoundation.org/policies/)，不要批量抓取图块制作离线包。MapTiler 图层、影像和查询结果按[服务条款](https://www.maptiler.com/terms/cloud/)和所选方案使用，另见[数据来源](https://www.maptiler.com/copyright/)及[署名要求](https://docs.maptiler.com/guides/map-design/attribution/add-attribution/)。

地图数据分别沿用各自的许可。Chrona 软件的使用限制不附加到这些开放数据上。分享地图数据无需公开自己的旅行记录。
