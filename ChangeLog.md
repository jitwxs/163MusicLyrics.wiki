## 7.x Version

### 2025.08.11 Release 7.2

（1）Feature

- [#272](https://github.com/jitwxs/163MusicLyrics/issues/272) [#280](https://github.com/jitwxs/163MusicLyrics/issues/280) 新增 windows-x86 架构应用
- [#274](https://github.com/jitwxs/163MusicLyrics/issues/274) 逐字歌词新增 A2 模式
- [#276](https://github.com/jitwxs/163MusicLyrics/issues/276) Windows 安装包改用 ZIP 格式上传
- [#285](https://github.com/jitwxs/163MusicLyrics/issues/285) 支持 QQ 音乐分享链接进行搜索功能

（2）Fix Bugs

#268 修复 MacOS 图标丢失问题
- [#270](https://github.com/jitwxs/163MusicLyrics/issues/270) [#286](https://github.com/jitwxs/163MusicLyrics/issues/286) 修复 QQ 音乐部分歌词开头乱码问题
- [#275](https://github.com/jitwxs/163MusicLyrics/issues/275) 修复 Windows 图标丢失问题
- [#277](https://github.com/jitwxs/163MusicLyrics/issues/277) 修复网易云音乐部分歌词时间轴无法解析问题
- [#281](https://github.com/jitwxs/163MusicLyrics/issues/281) 修复网易云音乐批量搜索潜在的保存失败问题

### 2025.06.06 Release 7.1

（1）Feature

- [#246](https://github.com/jitwxs/163MusicLyrics/issues/246) 新增 “中文处理” 配置，支持强制简体或强制繁体
- 新增 “主题” 功能，支持跟随系统、亮色和暗黑模式
- [#259](https://github.com/jitwxs/163MusicLyrics/issues/259) 完整的 MacOS 支持
- 配置文件现在存储在用户目录，“应用设置” 中新增配置文件功能，快捷打开目录
- 日志文件路径改为与应用同级目录下，不再放置在 Logs 目录中

（2）Fix Bugs

- [#244](https://github.com/jitwxs/163MusicLyrics/issues/244) 优化大数据量情况下无法获取的问题
- https://github.com/jitwxs/163MusicLyrics/issues/256
- #255 修复部分场景下 QQ 音乐搜索失败问题
- https://github.com/jitwxs/163MusicLyrics/issues/261 
- [#262](https://github.com/jitwxs/163MusicLyrics/issues/262) 文件名后缀修复为小写
- [#263](https://github.com/jitwxs/163MusicLyrics/issues/263) 修复 Linux 和 MacOS 系统下，配置文件无法正常保存的问题
- https://github.com/jitwxs/163MusicLyrics/issues/264
- 修复信号灯、歌词匹配的已知问题

### 2025.06.02 Release 7.0

（1）Feature

- https://github.com/jitwxs/163MusicLyrics/issues/179
- https://github.com/jitwxs/163MusicLyrics/issues/199
- https://github.com/jitwxs/163MusicLyrics/issues/221
- https://github.com/jitwxs/163MusicLyrics/issues/231
- https://github.com/jitwxs/163MusicLyrics/issues/237
- https://github.com/jitwxs/163MusicLyrics/issues/243 
- https://github.com/jitwxs/163MusicLyrics/issues/247 
- https://github.com/jitwxs/163MusicLyrics/issues/257 

（2）Fix Bugs

- https://github.com/jitwxs/163MusicLyrics/issues/235
- https://github.com/jitwxs/163MusicLyrics/issues/236
- https://github.com/jitwxs/163MusicLyrics/issues/245
- https://github.com/jitwxs/163MusicLyrics/issues/248
- https://github.com/jitwxs/163MusicLyrics/issues/250 

## 6.x Version

### 2024.12.29 Release 6.5

（1）Fix Bugs

- 修复网易云音乐，歌单搜索功能，查询结果不全问题 [#224](https://github.com/jitwxs/163MusicLyrics/issues/224) [#233](https://github.com/jitwxs/163MusicLyrics/issues/233)

- “更多设置” 中部分配置项不再需要开启 “参数记忆” 功能才能保存 [#225](https://github.com/jitwxs/163MusicLyrics/issues/225)

（2）Feature

- 应用窗口支持等比例缩放，兼容不同分辨率设备 [#178](https://github.com/jitwxs/163MusicLyrics/issues/178) [#204](https://github.com/jitwxs/163MusicLyrics/issues/204) [#227](https://github.com/jitwxs/163MusicLyrics/issues/227)

- 对于多个歌手的歌曲，支持自定义分隔符 [#215](https://github.com/jitwxs/163MusicLyrics/issues/215)

### 2024.12.24 Release 6.4

（1）Fix Bugs

- 解决网易云 API 更新后匿名状态无法使用功能的问题 [#229](https://github.com/jitwxs/163MusicLyrics/issues/229)

### 2024.08.25 Release 6.3

（1）Fix Bugs

- 修复 QQ 音乐获取歌名可能不正确的问题 [#212](https://github.com/jitwxs/163MusicLyrics/issues/212)

- 修复扫盘功能可能报错 “您输入的 ID 不合法” 问题 [#213](https://github.com/jitwxs/163MusicLyrics/issues/213)

- 修复 QQ 音乐逐字歌词和 “原始译文” 的兼容性问题 [#214](https://github.com/jitwxs/163MusicLyrics/issues/214)

（2）Optimized

- 优化当输入内容为空或扫盘功能扫盘结果为空时的提示信息：“您输入的ID不合法” --> "查询结果为空，请修改查询条件"

### 2024.07.22 Release 6.2

（1）Fix Bugs

- SRT 字幕时间轴在开启逐字歌词模式下展示错误问题 [#189](https://github.com/jitwxs/163MusicLyrics/issues/189)

（2）Feature

- 新增拼音译文功能

### 2024.02.19 Release 6.1

（1）Fix Bugs

- 修复批量保存时潜在的内存泄漏问题 [#187](https://github.com/jitwxs/163MusicLyrics/issues/187)

（2）Optimized

- 网易云模糊搜索功能，现在需要提供鉴权信息后才可使用 [#186](https://github.com/jitwxs/163MusicLyrics/issues/186)

### 2023.05.14 Release 6.0

（1）Fix Bugs

- 修复搜索专辑时，无法下载封面图片的问题
- 修复使用合并模式导出歌词时，由于歌词数量不足导致的保存失败问题 [#170](https://github.com/jitwxs/163MusicLyrics/issues/170)
- 修复批量保存歌曲直链时，可能出现的程序崩溃问题

（2）Optimized

- 优化自动读取剪贴板功能，更加智能，降低误触率 [#165](https://github.com/jitwxs/163MusicLyrics/issues/165)
- 歌曲直链进行批量保存时，导出文件名保持和导出歌词文件名的规则一致 [#168](https://github.com/jitwxs/163MusicLyrics/issues/168) 

## 5.x Version

### 2023.02.26 Release 5.9

（1）New Feature

- “独立” 歌词格式支持输出到不同文件中 [#163](https://github.com/jitwxs/163MusicLyrics/issues/163)
- 支持聚合模糊搜索功能，查询全部音乐提供商结果 [#161](https://github.com/jitwxs/163MusicLyrics/issues/161)

（2）Fix Bugs

- 修复 QQ 音乐逐字歌词缺少最后一个时间戳问题 [#155](https://github.com/jitwxs/163MusicLyrics/issues/155)

### 2023.01.08 Release 5.8

（1）New Feature

- 输出文件名功能新增 `fillLength` 函数，支持长度填充 [#148](https://github.com/jitwxs/163MusicLyrics/issues/148)

（2）Fix Bugs

- 修复歌词不存在时，查询报错的问题 [#152](https://github.com/jitwxs/163MusicLyrics/issues/152)

### 2023.01.02 Release 5.7

（1）New Feature

- 输出时新增跳过纯音乐选项，批量场景下更友好 [#147](https://github.com/jitwxs/163MusicLyrics/issues/147)
- 支持自定义输出文件名，提供预设元变量 [#148](https://github.com/jitwxs/163MusicLyrics/issues/148)
- 额外提供英文翻译、中文翻译两种翻译类型，满足手动翻译需求，预设百度翻译、彩云翻译两家提供商 [#146](https://github.com/jitwxs/163MusicLyrics/issues/146)
- 重构译文输出排列，允许原生译文、罗马音等多种翻译类型同时输出 [#129](https://github.com/jitwxs/163MusicLyrics/issues/129) [#146](https://github.com/jitwxs/163MusicLyrics/issues/146)

（2）Fix Bugs

- 修复专辑类型模糊搜索时，应用报错的 BUG
- 修复网易云音乐获取歌曲直链，可能应用崩溃的 BUG
- 修复 QQ 音乐获取歌曲时，由于 base64 编码，可能查询失败的 BUG

（3）Optimized

- 升级应用相关依赖版本
- 重构设置窗口 UI，满足新功能需求
- 优化罗马音逻辑，对非日语歌曲不再展示罗马音

### 2022.12.25 Release 5.6

（1）New Feature

- QQ 音乐歌曲支持短链接方式查询 [#144](https://github.com/jitwxs/163MusicLyrics/issues/144)
- 新增 Cookie 功能，实现未公开的歌单查询 [#143](https://github.com/jitwxs/163MusicLyrics/issues/143)

（2）Fix Bugs

- 修复网易云音乐搜索功能失效的问题

（3）Optimized

- 搜索结果页增加“搜索来源”列 [#144](https://github.com/jitwxs/163MusicLyrics/issues/144)
- 对于完整链接输入模式，现在可以自动识别歌曲音乐提供商和搜索类型，不再需要手动设置
- 重构设置窗口 UI

### 2022.12.10 Release 5.5

（1）Fix Bugs

- 修复 QQ 音乐逐字歌词，时间戳漂移的问题 [#140](https://github.com/jitwxs/163MusicLyrics/issues/140)
- 修复网址格式搜索时，关键词提取的 BUG [#139](https://github.com/jitwxs/163MusicLyrics/issues/139)

### 2022.12.05 Release 5.4

（1）New Feature

- 搜索模式支持 “歌单” [#118](https://github.com/jitwxs/163MusicLyrics/issues/118) [#33](https://github.com/jitwxs/163MusicLyrics/issues/33)
- 模糊搜索功能上线，支持 “歌曲”、“专辑”、“歌单” 三个搜索模式，本期暂不支持分页
- 随着功能增加，新增 “快捷键” 说明菜单，帮助用户高效使用

（2）Fix Bugs

- 修复逐字歌词模式下，自定义时间戳规则不生效问题 [#137](https://github.com/jitwxs/163MusicLyrics/issues/137)
- 修复其他已知问题

（3）Optimized

- 优化在批量搜索的场景下，程序的查询性能


### 2022.12.03 Release 5.3

（1）New Feature

- QQ 音乐支持使用纯数字 ID 进行歌曲查询 [#135](https://github.com/jitwxs/163MusicLyrics/issues/135)

（2）Fix Bugs

- 逐字歌词部分歌曲查询失败的问题 [#135](https://github.com/jitwxs/163MusicLyrics/issues/135)
- 修复开启逐字歌词后和罗马音功能冲突的问题

### 2022.11.27 Release 5.2

（1）New Feature

- 逐字歌词模式（仅 QQ 音乐支持，需要安装插件）[#130](https://github.com/jitwxs/163MusicLyrics/issues/130)

### 2022.10.13 Release 5.1

（1）Fix Bugs

- 修复 QQ 音乐歌词不存在时可能报错的问题 [#127](https://github.com/jitwxs/163MusicLyrics/issues/127)

### 2022.09.16 Release 5.0

（1）Fix Bugs

- 修复 "忽略空行" 功能关闭后，译文填充原文功能失效问题 [#122](https://github.com/jitwxs/163MusicLyrics/issues/122)
- 修复批量保存功能，取消后仍然弹出保存结果的问题

（2）Optimized

- 优化系统 DPI 调整后应用模糊问题 [#121](https://github.com/jitwxs/163MusicLyrics/issues/121) 
- 优化 QQ 音乐封面图片画质问题 [#123](https://github.com/jitwxs/163MusicLyrics/issues/123)
- 代码优化 [#125](https://github.com/jitwxs/163MusicLyrics/pull/125)

## 4.x Version

### 2022.09.04 Release 4.9

（1）Fix Bugs

- 修复 QQ 音乐提取歌词可能的报错问题

（2）New Feature

- 译文匹配原文时支持配置毫秒精度容错功能 [#115](https://github.com/jitwxs/163MusicLyrics/issues/115)
- 歌词空白行支持取消忽略的选项 [#117](https://github.com/jitwxs/163MusicLyrics/issues/117)
- 增加歌曲封面获取功能 [#116](https://github.com/jitwxs/163MusicLyrics/issues/116)

### 2022.07.23 Release 4.8

（1）Fix Bugs

- 修复部分译文歌词搜索时数组越界的报错 [#112](https://github.com/jitwxs/163MusicLyrics/issues/112)

### 2022.07.17 Release 4.7

（1）Fix Bugs

- 修复译文缺省功能在部分歌词输出格式中错误的问题 [#108](https://github.com/jitwxs/163MusicLyrics/issues/108)
- 修复歌词时间戳位数截取时的策略错误问题 [#109](https://github.com/jitwxs/163MusicLyrics/issues/109)

### 2022.07.10 Release 4.6

（1）New Feature

- 译文歌词缺省时支持多种处理逻辑 [#106](https://github.com/jitwxs/163MusicLyrics/issues/106)

### 2022.06.19 Release 4.5

（1）New Feature

- 歌词时间戳支持自定义格式 [#99](https://github.com/jitwxs/163MusicLyrics/issues/99)

（2）Optimized

- 优化程序性能

### 2022.05.28 Release 4.4

（1）Fix Bugs

- 修复 SRT 歌词丢失最后一行的问题 [#95](https://github.com/jitwxs/163MusicLyrics/issues/95)

（）New Feature

- 输入框支持输入本地文件夹路径，读取全部子文件名作为输入 [#27](https://github.com/jitwxs/163MusicLyrics/issues/27) [#93](https://github.com/jitwxs/163MusicLyrics/issues/93)

（3）Optimized

- Bump System.Net.Http from 4.3.0 to 4.3.4 [#91](https://github.com/jitwxs/163MusicLyrics/pull/91)
- Bump System.Text.RegularExpressions from 4.3.0 to 4.3.1 [#92](https://github.com/jitwxs/163MusicLyrics/pull/92)

### 2022.05.15 Release 4.3

(1) Fix Bugs

- 修复独立模式导出 SRT 歌词时，时间轴连接部分错误问题 [#86](https://github.com/jitwxs/163MusicLyrics/issues/86)
- 修复 v4.2 版本强制两位功能失效的问题 [#88](https://github.com/jitwxs/163MusicLyrics/issues/88)

(2) Optimized

- 优化 QQ 音乐导出 SRT 歌词时，存在 `//` 的问题 [#85](https://github.com/jitwxs/163MusicLyrics/issues/85)

### 2022.05.02 Release 4.2

(1) New Feature

- 日文歌曲支持展示罗马音（依赖形式） [#20](https://github.com/jitwxs/163MusicLyrics/issues/20)
- 增加 `优先原文（独立）`、`优先译文（独立）`的歌词排列类型，原有类型命名调整： [#81](https://github.com/jitwxs/163MusicLyrics/issues/81)
  - ~~优先原文~~ --> 优先原文（交错）
  - ~~优先译文~~ --> 优先译文（交错）
  - ~~合并显示，优先原文~~ --> 优先原文（合并）
  - ~~合并显示，优先译文~~ --> 优先译文（合并）

(2) Fix Bugs

- 歌词内容预先进行 HTML 解码，解决存在标签问题 [#80](https://github.com/jitwxs/163MusicLyrics/issues/80)
- 修复检查更新页面时间时区错误问题

(3) Optimized

- 优化程序处理性能，增加异步处理逻辑 [#58](https://github.com/jitwxs/163MusicLyrics/issues/58)
- 优化高 DPI 下显示质量 [#82](https://github.com/jitwxs/163MusicLyrics/pull/82)（社区贡献: @hoywu）

### 2022.04.10 Release 4.1

(1) New Feature

- 全新的 检查版本 功能 [#57](https://github.com/jitwxs/163MusicLyrics/issues/57)
- 增加 更多设置 功能，包含以下子功能
  - 自动检查版本 [#59](https://github.com/jitwxs/163MusicLyrics/issues/59)
  - 自动读取剪贴板内容到输入框中 [#60](https://github.com/jitwxs/163MusicLyrics/issues/60)
  - 记住搜索参数配置 [#76](https://github.com/jitwxs/163MusicLyrics/issues/76)

(2) Fix Bugs

- 修复当歌词不存在时，程序崩溃的错误 [#73](https://github.com/jitwxs/163MusicLyrics/pull/73)
- 修复批量下载时未过滤空歌词的问题 [#74](https://github.com/jitwxs/163MusicLyrics/issues/74)

(3) Optimized

- 调整 README 描述，增加捐赠途径 [#69](https://github.com/jitwxs/163MusicLyrics/issues/69)
- DLL 文件打包到 EXE 文件中 [#78](https://github.com/jitwxs/163MusicLyrics/pull/78)
- 不再允许多开应用

### 2022.04.04 Release 4.0

(1) New Feature

- 全新的应用图标与程序名，不再强绑定网易云
- 音乐厂商增加对QQ音乐的支持 [#49](https://github.com/jitwxs/163MusicLyrics/issues/49)
- 接入 NLogs 日志，后续程序异常时可提交错误日志进行排查 [#51](https://github.com/jitwxs/163MusicLyrics/issues/51) （社区贡献: @textGamex ）
- 支持输入网址链接，自动提取歌曲ID或专辑ID [#48](https://github.com/jitwxs/163MusicLyrics/issues/48)

(2) Fix Bugs

- 修复网络返回码不为 200 时错误信息却为成功的 BUG （社区贡献: @textGamex ）
- 修复输入错误专辑ID时程序会崩溃的问题 （社区贡献: @textGamex ）

(3) Optimized

- 项目框架与代码重构
- 命名空间调整 [#55](https://github.com/jitwxs/163MusicLyrics/issues/55)
- Framework v4.5.2 -> v4.8 [#39](https://github.com/jitwxs/163MusicLyrics/issues/39)
- 修复开源协议错误问题 [#50](https://github.com/jitwxs/163MusicLyrics/issues/50)
- 项目第三方依赖版本升级（社区贡献: @textGamex ）

## 3.x Version

### 2022.03.24 Release 3.8

(1) Fix Bugs

- 修复 srt 缺失最后一行问题 [#45](https://github.com/jitwxs/163MusicLyrics/issues/45)

### 2022.03.19 Release 3.7

(1) Fix Bugs

- 修复部分歌曲无法查询歌词的问题 [#43](https://github.com/jitwxs/163MusicLyrics/issues/43)

(2) Optimized

- 增加应用图标 [#42](https://github.com/jitwxs/163MusicLyrics/issues/42)

### 2022.03.12 Release 3.6

(1) New Feature

- 支持 srt 格式输出 [#23](https://github.com/jitwxs/163MusicLyrics/issues/23)

(2) Fix Bugs

- 修复点击搜索不存在的歌曲时，程序报错问题

### 2022.03.05 Release 3.5

(1) New Feature

- 输出区域支持复制
- 保存时新增 `Unicode` 编码格式

(2) Fix Bugs

- 修复点击保存按钮前如果配置发生变更时，需要重新点击搜索按钮才能保存的问题

(3) Optimized

- 提升批量搜索时的程序性能

### 2022.03.02 Release 3.4

(1) Fix Bugs

- 修复 v3.3 版本中，对于单个歌曲，保存时直接报错的问题 [#36](https://github.com/jitwxs/163MusicLyrics/pull/36)
- 修复当输入重复 ID 时，程序报错问题 [#37](https://github.com/jitwxs/163MusicLyrics/pull/37)

(2) Optimized

- 优化输入多个 ID 时，对空格的处理 [#36](https://github.com/jitwxs/163MusicLyrics/pull/36)
- 优化获取 VIP 歌曲直链时的错误提示 [#36](https://github.com/jitwxs/163MusicLyrics/pull/36)
- 优化批量处理时，控制台日志 [#36](https://github.com/jitwxs/163MusicLyrics/pull/36)

### 2022.2.27 Release 3.3

(1) New Feature

- 支持批量处理单个或多个专辑下的所有歌曲 [#3](https://github.com/jitwxs/163MusicLyrics/issues/3)

(2) Optimized

- 优化代码性能
- 网易云接口改为 HTTPS 调用 
- 提升调用 HTTP 接口时的查询性能

### 2020.7.5 Release 3.2

(1) New Feature

- `强制两位` 功能可以指定使用“截位”还是“四舍五入”了。[#17](https://github.com/jitwxs/163MusicLyrics/issues/17)
- 不再单独提供 `批量搜索` 选择框，程序会自动识别是否是批量搜索
- 可以使用 `Enter` 键，替代 `搜索` 按钮

(2) Optimized

- 系统异常处理重构，更加精简

### 2020.6.26 Release 3.1

(1) New Feature

- 增加保存编码 UTF-8-BOM、GBK [#15](https://github.com/jitwxs/163MusicLyrics/issues/15)

### 2020.6.21 Release 3.0

(1) New Feature

- UI 布局重构
- 当修改配置时，结果信息动态渲染
- 增加歌曲直链提取功能

## 2.x Version

### 2020.4.18 Release 2.9

(1) Fix Bugs

- 修改报错提示 [#11](https://github.com/jitwxs/163MusicLyrics/issues/11)

### 2020.4.5 Release 2.8

(1) Fix Bugs

- 搜索报错 [#8](https://github.com/jitwxs/163MusicLyrics/issues/8)
- App 图标 [#10](https://github.com/jitwxs/163MusicLyrics/issues/10)

### 2020.3.26 Release 2.7

(1) Fix Bugs

- 双语歌词空行显示分隔符 [#7](https://github.com/jitwxs/163MusicLyrics/issues/7)

### 2020.3.26 Release 2.6

(1) New Feature

- 支持指定文件编码

### 2020.3.17 Release 2.5

(1) Fix Bugs

- 叠句下载问题 [#6](https://github.com/jitwxs/163MusicLyrics/issues/6)

### 2020.3.10 Release 2.4

(1) Fix Bugs

- 合并显示时，译文顺序错乱 [#5](https://github.com/jitwxs/163MusicLyrics/issues/5)

### 2020.3.8 Release 2.3

(1) New Feature

- 更换HTTP组件，提高可用性

### 2019.3.3 Release 2.2

(1) New Feature

- 增加批量保存输出日志
- 处理文件名非法字符

### 2019.2.10 Release 2.1

(1) Fix Bugs

- 多歌手只能显示第一个的问题

### 2019.1.28 Release 2.0

(1) New Feature

- 自定义双语歌词的输出格式
- 批量保存功能

(2) Remove Feature

- 强制排序功能

## Beta Version

### 2017.10.4

(1) New Feature

- 对于有特殊需求的人，增加强制排序功能。如不开启，默认只对不包含非空时间戳的歌词排序

### 2017.10.3

(1) New Feature

- 支持时间戳强制保留两位小数（测试），如无特殊需求无需开启
- 重构代码
- 绿色版运行需要 `Newtonsoft.Json.dll` 的支持

### 2017.8.19

(1) Fix Bugs

- 因为歌曲id错误导致的程序异常

### 2017.7.27

(1) New Feature

现在保存歌词可以选择命名格式，为以下三种，默认为第一种：

- 歌曲名 - 歌手
- 歌手 - 歌曲名
- 歌曲名

### 2017.5.8

(1) New Feature

- 对中英文歌词结果排序显示
- 输入id号后显示歌词的同时能够显示歌曲名和歌手信息
- 保存文件时默认保存文件名为“歌曲名 - 歌手”的格式

### 2017.3.11

(1) New Feature

- 为歌词增加了翻译歌词
