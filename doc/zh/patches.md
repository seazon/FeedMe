### 4.13.2
###### 2026-12-7
- [修复] 修复 Android 17 无法访问内网自建服务的问题。（#293）

### 4.13.1
###### 2026-12-6
- [新增] 新增「极简」布局。（#281）
- [优化] 优化播客下载支持。（#174）
- [优化] 文章列表小组件支持透明度设置。
- [修复] 修复使用「全部标记已读」后，已读文章仍未隐藏的问题。（#209）
- [修复] 修复 HTTPS 网页中 HTTP 图片无法显示的问题。（#288）
- [修复] 修复时间解析失败的问题。
- [其他] 其他界面细节优化与已知小问题修复。

# 4.13.0
###### 2026-11-28
- [新增] 新增阅读统计界面，入口位于侧栏顶部。
  - 支持谷歌 Drive 同步。
- [新增] 新增播客下载管理界面，入口位于侧栏播放列表项目下面。
  - 可在 `设置` - `界面` - `自定义导航栏项目` 隐藏该入口。
- [新增] 自定义应用图标，在 `设置` - `个性化` - `更换应用图标` 切换。
- [优化] 在线音频增加缓存能力。
  - 新增在线音频缓存清理项：`设置` - `缓存` - `清除缓存` - `其他缓存的播客音频`。
- [优化] 订阅管理页支持一键复制订阅源链接。
- [优化] 播放器进度条下方增加标识，区分流媒体 / 本地音频。
- [优化] 点击通知栏播放控件、桌面播放小组件，直接唤起播放器。
- [修复] 输入框无法拖动光标滚动。
- [修复] 提示词保存后界面不刷新。
- [修复] 未下载完成的音频播放无声音。
- [其他] 多项界面细节优化。

### 4.12.10
###### 2026-11-22
- [修复] 修复同步后重置订阅源布局的问题。(#262)
- [修复] 修复订阅源设置项目重置无效的问题。(#285)
- [修复] 修复点击链接会导致列表动作条隐藏的问题。(#282)
- [修复] 修复当在同步时阅读，同步完会自动刷新当前阅读文章的问题。(#254)
- [其他] 其他界面优化。

### 4.12.9
###### 2026-11-13
- [修复] 修复 Local RSS 同步不起作用的问题。https://github.com/seazon/FeedMe/issues/277
- [修复] 修复 YouTube 视频不能播放的问题。https://github.com/seazon/FeedMe/issues/276
- [修复] 修复`标记1天前已读`，`标记一周前已读`失效的问题。
- [其他] 其他界面优化。

### 4.12.8
###### 2026-11-9
- [修复] 修复无故创建额外类别的问题。https://github.com/seazon/FeedMe/issues/266
- [修复] 恢复被删除的`界面`-`标记为已读`设置。https://github.com/seazon/FeedMe/issues/274

### 4.12.7
###### 2026-11-7
- [优化] 重新打开应用后，分类目录会保持上次的展开状态，不用再逐个点开。https://github.com/seazon/FeedMe/issues/242
- [优化] 优化`订阅源设置`中 Mobilizer 的相关提示。https://github.com/seazon/FeedMe/issues/273
- [修复] 修复本地 RSS 导入 OPML 文件失败的问题。https://github.com/seazon/FeedMe/issues/269
- [修复] 修复`设置`-`服务`-`系统分享`勾选状态不更新、操作栏重复出现多个相同入口的问题。
- [修复] 修复底部提示条弹出时，点击会穿透、误触到下层内容的问题。https://github.com/seazon/FeedMe/issues/271
- [其他] 其他界面细节优化与已知小问题修复。

### 4.12.6
###### 2026-10-30
- [优化] 临时退出应用后再次返回时，分类列表保持展开状态。https://github.com/seazon/FeedMe/issues/242#issuecomment-6067114242
- [优化] 图片视图新增卡片（Card）布局；卡片布局在无图片时不显示图片区域。https://github.com/seazon/FeedMe/issues/263
- [修复] 收藏（星标）图标采用强调色。https://github.com/seazon/FeedMe/issues/264

### 4.12.5
###### 2026-10-25
- [优化] 优化 Feed 标题彩色显示效果。https://github.com/seazon/FeedMe/issues/255
- [修复] 修复 Folo 服务下 Feed 分类列表下拉刷新时，未读文章被误标为已读的问题。https://github.com/seazon/FeedMe/issues/250
- [修复] 修复部分文章图片链接含转义字符导致无法正常显示的问题。https://github.com/seazon/FeedMe/issues/253
- [其他] 设置 - 服务 - AI 中移除 Embedded 选项。
- [其他] 其他UI优化和小问题修复。

### 4.12.4
###### 2026-10-18
- [新增] `设置`-`服务`-`AI`新增`Embedded`，支持安卓AICore，无需下载模型，支持设备查看：https://developers.google.com/ml-kit/genai#prompt-device
- [修复] 修复图片浏览界面菜单不显示的问题。https://github.com/seazon/FeedMe/issues/249
- [其他] 一些崩溃问题修复。

### 4.12.3
###### 2026-10-12
- [修复] 修复打开图片拦截对话框时导致的崩溃问题。

### 4.12.2
###### 2026-10-11
- [优化] 用户可以自定义使用GPU还是CPU加速器。
- [修复] 修复"Can not find OpenCL library on this device"的问题。https://github.com/seazon/FeedMe/issues/243#issuecomment-6018788859
- [修复] 修复布局设置在重启应用后失效的问题。
- [修复] 修复键盘快捷键失效的问题。
- [修复] 修复长按url弹出的对话框未显示url的问题。https://github.com/seazon/FeedMe/issues/244#issuecomment-6028547337
- [其他] 其他UI优化和小问题修复。

### 4.12.1
###### 2026-10-7
- [修复] 修复删除模型但是没有删除缓存的问题。https://github.com/seazon/FeedMe/issues/243#issuecomment-6018788859
- [修复] 修复打开浏览器失败的问题。https://github.com/seazon/FeedMe/issues/245
- [其他] 其他UI优化和小问题修复。

# 4.12.0
###### 2026-10-6
- [重要‼️] 代码层面大量更新（Java代码全部转成Kotlin,99% UI使用了Compose），如果发现已有功能不能正常工作，请及时反馈，会第一时间进行修复。
- [新增] `设置`-`服务`-`AI`除了设置Cloud AI API，还增加了本地AI模型的支持，可以无网络使用AI能力。
- [新增] `设置`-`界面`新增`布局设置`，为不同内容设置不同的布局。
- [新增] 新增`FeedMe Neo` mobilizer，采用不同技术抓取全文，并支持账户登录来获取文章。
- [新增] `设置`-`备份`增加加星条目导出到CSV，JSON和Markdown文件。https://github.com/seazon/FeedMe/issues/176
- [新增] 支持与Folo双向同步Feed布局。https://github.com/seazon/FeedMe/issues/234
- [新增] 文章列表`查看`菜单增加`显示作者`的选项，默认不显示作者。
- [新增] `设置`-`界面`增加`保持分组展开`的选项。https://github.com/seazon/FeedMe/issues/242
- [优化] AI总结支持流式输出，减少等待时间。
- [优化] 优化清理缓存，可以清理更多缓存的图片以及显示部分缓存数据的大小。
- [优化] 播放器界面章节对话框现在高亮显示当前播放章节。
- [修复] 修复图片获取失败时分享微信失败的问题。
- [修复] 修复分享Karakeep失败的问题。https://github.com/seazon/FeedMe/issues/236
- [其他] 重写设置页及多个对话框的代码。
- [其他] 其他UI优化和小问题修复。

### 4.11.2
###### 2026-9-22
- [优化] 优化上拉的体验并增加`显示下个订阅／类别`选项。https://github.com/seazon/FeedMe/issues/214
- [优化] 在`主题`设置中增加强调色`精确颜色`的开关。https://github.com/seazon/FeedMe/issues/230
- [其他] 其他UI优化和小问题修复。

### 4.11.1
###### 2026-9-13
- [修复] 修复AI总结出现转义字符的问题。https://github.com/seazon/FeedMe/issues/228

# 4.11.0
###### 2026-9-12
- [新增] 音频播放功能翻新
  - 重写播放器界面，适配更大屏幕。
  - 统一的音频播放通知栏。
  - 修复单集播放结束后未自动续播下一集的问题。
  - 修复播放列表丢失的问题。
- [新增] 付费功能：文章页支持全文翻译。
- [新增] 付费功能：新增 Sepia、Solarized 主题。
- [优化] 支持全局禁止下载图片。https://github.com/seazon/FeedMe/issues/227
- [优化] 支持缓存文章摘要。
- [修复] 修复文章内图片显示顺序错误的问题。https://github.com/seazon/FeedMe/issues/164
- [其他] 多项体验改进与细节修正。
- [其他] 重写图片浏览页、内置浏览器页面及多个对话框的代码。

### 4.10.3
###### 2026-9-5
- [优化] 增加上拉标记已读的设置项，在`设置`-`操纵`-`上拉标记已读`。 https://github.com/seazon/FeedMe/issues/214
- [优化] 本地缓存增加`无限制`的选项。https://github.com/seazon/FeedMe/issues/217

### 4.10.2
###### 2026-8-29
- [优化] 文章列表支持底部上拉标记已读。
- [优化] 文章列表增加滚动指示条。
- [优化] 优化文章列表预加载文章，保证有足够的内容来翻页。https://github.com/seazon/FeedMe/issues/215#issuecomment-5432205618
- [修复] 修复文章页滑动会把前面的文章标记已读的问题。https://github.com/seazon/FeedMe/issues/220
- [修复] 修复隐藏的菜单也显示在菜单栏的问题。https://github.com/seazon/FeedMe/issues/221#issuecomment-5380594511

### 4.10.1
###### 2026-8-21
- [新增] 新选项：文章列表是否展示更多条目，在`设置`-`界面`-`在宽度足够时显示更多条目`。https://github.com/seazon/FeedMe/issues/216
- [优化] 同步完成提示框移到底部。https://github.com/seazon/FeedMe/issues/202
- [修复] 修复翻页不准确的问题。https://github.com/seazon/FeedMe/issues/215
- [修复] 修复底部动作条高度太小的问题。https://github.com/seazon/FeedMe/issues/218
- [修复] 修复文章列表为空时下拉刷新不可用的问题。
- [修复] 修复一些崩溃问题。

# 4.10.0
###### 2026-8-7
- [新增] 文章列表宽度足够时展示更多内容（作用于除`通知`和`社交媒体`外所有布局）。
- [新增] `界面`下新增文章列表详情页面比例设置，这一设置同样作用于`订阅`和`探索`页面。https://github.com/seazon/FeedMe/issues/200
- [新增] 支持DPlayer。https://github.com/seazon/FeedMe/issues/207
- [新增] 播客章节读取支持流，支持从Show Notes读取章节信息。
- [新增] `操纵`下新增禁止文章详情页面左右滑动的选项。
- [优化] `通知`布局调整，现在会展示更多条目。https://github.com/seazon/FeedMe/issues/181
- [优化] `卡片`布局标题最多显示7行，支持摘要。https://github.com/seazon/FeedMe/issues/159#issuecomment-5093209716
- [优化] FreshRSS 认证信息发送更安全。https://github.com/seazon/FeedMe/issues/168
- [修复] 修复最后一个项目没有播放的问题。
- [其他] 重写订阅页面，探索页面，荧光标签页面及多个对话框的代码。
- [其他] 删除统计功能。
- [其他] 其他UI优化和小问题修复。

### 4.9.16
###### 2026-8-7
- [修复] 修复当列表中有已读条目时，标记全部已读后仍会显示之前的已读条目的问题。https://github.com/seazon/FeedMe/issues/209 

### 4.9.15
###### 2026-7-26
- [修复] 修复切换文章时，菜单栏的已读、加星状态没有更新的问题。
- [修复] 修复一些崩溃问题。

### 4.9.14
###### 2026-7-22
- [修复] 修复文章详情页无法切换feed/web的问题。https://github.com/seazon/FeedMe/issues/201#issuecomment-5013273961
- [修复] 修复某些设备上数据库问题。
- [其他] 其他UI优化。

### 4.9.13
###### 2026-7-18
- [修复] 修复Web页加载后不能正确显示的问题。https://github.com/seazon/FeedMe/issues/201
- [修复] 修复部分文字字体没有适配系统字体的问题。
- [修复] 修复特定情况下社交布局下文本链接标签没有正确显示的问题。
- [其他] 重写荧光标签编辑对话框和同步对话框。
- [其他] 调整文章列表和详情页的宽度，现在各占一半。
- [其他] 其他UI优化。

### 4.9.12
###### 2026-7-16
- [修复] 修复了在文章详情页切换文章，回到文章列表页文章不匹配的问题。https://github.com/seazon/FeedMe/issues/189
- [修复] 修复文章列表和文章详情页不能打开订阅源管理页面的问题。
- [修复] 修复某些情况下文章列表页崩溃的问题。https://github.com/seazon/FeedMe/issues/195
- [修复] 切换文章时重新显示动作条。https://github.com/seazon/FeedMe/issues/196
- [其他] 其他性能及UI优化。

### 4.9.11
###### 2026-7-14
- [修复] 当启用分动作条时不需要显示FAB。
- [修复] 修复底部菜单高度太小的问题。
- [修复] 修复底部菜单和底部导航栏重叠的问题。https://github.com/seazon/FeedMe/issues/180#issuecomment-4962012415

### 4.9.10
###### 2026-7-12
- [优化] 优化阅读时间。https://github.com/seazon/FeedMe/issues/188
- [修复] 修复文章列表为空时不能下拉刷新的问题。https://github.com/seazon/FeedMe/issues/180#issuecomment-4934758822
- [修复] 修复标记已读后当前选中订阅源在侧栏不显示的问题。https://github.com/seazon/FeedMe/issues/190
- [修复] 修复搜索时标题没有更新的问题。

### 4.9.9
###### 2026-7-10
- [优化] 优化文章列表的滑动流畅性。
- [优化] 缓存文章的滚动位置。https://github.com/seazon/FeedMe/issues/180#issuecomment-4884672544
- [优化] 社交媒体布局支持链接。
- [优化] 文章列表上下滑动列表时，现在更不容易触发列表条目的左右滑动。
- [优化] 列表为空时仍可以下拉刷新。https://github.com/seazon/FeedMe/issues/180#issuecomment-4887250458
- [优化] 优化视觉小组件没有图片时文字看不清的问题。
- [优化] 其他微小的 UI 细节优化。
- [修复] 有时会出现留下几个已读的，点击标记全部已读没有反应。https://github.com/seazon/FeedMe/issues/186
- [修复] 修复标记已读没有自动跳下一个订阅源的问题。
- [修复] 小组件标记已读如果碰到保持未读的文章就无法更新的问题。
- [修复] 修复侧栏荧光标签全部被选中的问题。

### 4.9.8
###### 2026-7-5
- [优化] 取消文章列表默认选中第一项的行为。
- [修复] 修复 Widget 图片在特定场景下无法显示的问题。https://github.com/seazon/FeedMe/issues/137
- [修复] 修复 Widget 点击文章在某些情况下无法打开文章的问题。https://github.com/seazon/FeedMe/issues/128
- [修复] 修复标记已读后 UI 未同步刷新的问题。
- [修复] 修复菜单功能失效问题（文章列表 AI 总结、页面导航等）。
- [修复] 修复深色模式切换后文章页不刷新的问题。
- [修复] 修复若干 UI 交互细节问题。

### 4.9.7
###### 2026-7-3
- [修复] 修复打开错误文章的问题。 https://github.com/seazon/FeedMe/issues/160#issuecomment-4861429918
- [修复] 修复文章列表没有记住滚动位置的问题。 https://github.com/seazon/FeedMe/issues/180#issuecomment-4872091347
- [修复] 修复一些小问题。

### 4.9.6
###### 2026-7-3
- [修复] 修复在开启`自动标记已读`的情况下，滑动到底部快速闪烁的问题。https://github.com/seazon/FeedMe/issues/160#issuecomment-4866625955
- [修复] 修复`界面`-`布局`不起作用的问题。https://github.com/seazon/FeedMe/issues/181#issuecomment-4863699955
- [修复] 修复FAB的位置，并且还原了形状和颜色。https://github.com/seazon/FeedMe/issues/182
- [修复] 在文章详情页的标题栏显示计数。https://github.com/seazon/FeedMe/issues/184

### 4.9.5
###### 2026-7-2
- [重要‼️] 重写文章列表和文章详情页代码，如果发现已有功能不能正常工作，请及时反馈，会第一时间进行修复。https://github.com/seazon/FeedMe/issues/180
- [新增] 在文章列表的查看对话框中增加内边距设置。

### 4.9.4
###### 2026-6-29
- [修复] 修复显示下一个订阅源无效的问题。https://github.com/seazon/FeedMe/issues/161

### 4.9.3
###### 2026-6-21
- [修复] 修复 TTRSS API 的问题。https://github.com/seazon/FeedMe/issues/177

### 4.9.2
###### 2026-5-13
- [优化] 更新简体中文。
- [修复] 修复 Gemini API 的预览模型调用失败的问题。https://github.com/seazon/FeedMe/issues/165

### 4.9.1
###### 2026-5-8
- [修复] 修复标记已读会回到列表顶部的问题。https://github.com/seazon/FeedMe/issues/160
- [修复] 修复标记全部已读不能显示下个条目的问题。https://github.com/seazon/FeedMe/issues/161
- [修复] 不再翻译空标题。
- [修复] 修复小问题。

# 4.9.0
###### 2026-5-5
- 侧栏改动
  - [新增] 侧栏增加视图筛选条（需付费解锁：购买`橙子`），默认不筛选，显示全部内容。https://github.com/seazon/FeedMe/issues/117
  - [新增] 在`设置`-`界面`中增加`自定义导航项目`，支持侧栏隐藏部分项目：播放列表，标签，荧光标签，视图筛选条。https://github.com/seazon/FeedMe/issues/113
  - [新增] 长按侧栏的订阅源可以直接进行设置。
- 文章列表
  - [优化] 布局名称更新：
    - `文章`：适合阅读以文字为主的内容，老布局对应`列表`。
    - `社交`：适合阅读社交媒体的内容，通常没有标题，老布局对应`微博`。
    - `音频`：适合播客内容，提供下载，加入播放列表，播放等按钮，老布局对应`播客`。
    - `图片`，适合以图片为主的内容，老布局对应`视觉`。
    - `视频`，适合以视频为主的内容，老布局对应`视频`。
    - `通知`，适合高频更新或快速浏览标题的内容，老布局对应`极简`。
  - [优化] 移除`卡片`布局。
  - [优化] 文章列表图片显示优化，现在可以显示更多图片，并且列表显示的图片进入文章页同样可以显示。
  - [修复] 修复播客布局下载按钮显示问题。
- AI
  - [新增] 文章列表增加AI总结来总结当前列表（需付费解锁：购买`猕猴桃`）。当文章数量超过50篇时，只总结前50篇。
  - [优化] AI API设置`enable_thinking=false`。
- 订阅源管理
  - [新增] 智能探测支持sourcefeed。
  - [优化] 添加/编辑订阅页添加布局设置，默认文章布局，类别不再支持多选。
  - [修复] Folo支持编辑订阅，同时修复Folo编辑订阅时传入feedId错误的问题。https://github.com/seazon/FeedMe/issues/152
  - [修复] 修复从订阅源添加订阅，打开探索页后url中参数丢失的问题。https://github.com/seazon/FeedMe/issues/152
- 应用内支付
  - [新增] 增加`橙子`付费商品来解锁视图筛选功能。
  - [优化] 优化应用内支付界面。
- [优化] 部分底部弹窗UI统一化。
- [其他] 文章列表，订阅源管理页，订阅源添加/编辑界面代码重写。

### 4.8.6
###### 2026-4-17
- [修复] 修复部分订阅源虽已禁用同步却仍在同步的问题。https://github.com/seazon/FeedMe/issues/136
- [修复] 修复文章获取计数异常虚高的问题。

### 4.8.5
###### 2026-4-6
- [优化] 更新荷兰语。
- [修复] 修复Folo同步超时问题。
- [修复] 修复获取图标时崩溃的问题。

### 4.8.4
###### 2026-3-29
- [优化] 加载更合适的Favicon。https://github.com/seazon/FeedMe/issues/134
- [优化] AI配置对话框添加`测试`按钮。https://github.com/seazon/FeedMe/issues/141
- [修复] 修复NAV数量没有更新的问题。https://github.com/seazon/FeedMe/issues/142
- [修复] 修复AI类型无法更改的问题。https://github.com/seazon/FeedMe/issues/144
- [修复] 修复某些情况下无法下载图片的问题。
- [修复] 修复一些崩溃和小问题。

### 4.8.3
###### 2026-3-21
- [优化] 更新德语。
- [优化] 调整未解锁小部件功能时的显示。
- [优化] 更新应用内支付相关的说明文字。
- [优化] 调整默认主题为`跟随系统`。
- [修复] 修复同步加星异常的问题。https://github.com/seazon/FeedMe/issues/135
- [修复] 修复Folo不能同步加星文章的问题。
- [修复] AI配置对话框`base url`改为`url`。

### 4.8.2
###### 2026-3-15
- [优化] 支持QWen、MiniMax、OpenAI。
- [优化] AI模型支持手动填写。
- [优化] 新增文章布局：视频。

### 4.8.1
###### 2026-3-9
- [修复] 修复保存非自定义AI时也检查付费解锁的问题。
- [修复] 修复错误触发启动时同步的问题。

# 4.8.0
###### 2026-3-6
- [新增] AI新选项：智谱和自定义。
- [新增] 自定义提示词。
- [新增] 支持保存到Karakeep。
- [修复] UI优化。
- [其他] 新水果：猕猴桃，可以解锁自定义AI和自定义提示词。

### 4.7.1
###### 2026-3-1
- [优化] 优化提示。 https://github.com/seazon/FeedMe/issues/127
- [优化] 对本地RSS应用智能检测。
- [优化] 为 Mastodon 添加新的匹配域名。
- [优化] 为订阅用户显示新的emoji。
- [修复] 修复仅购买葡萄时付费功能仍然锁定的问题。
- [修复] 修复文本输入字段样式。

# 4.7.0
###### 2026-2-22
- [新增] 改进探索页面。https://github.com/seazon/FeedMe/issues/131
  - 智能检测
- [新增] 新小部件：文章大图。https://github.com/seazon/FeedMe/issues/131
- [优化] 调整小部件背景。https://github.com/seazon/FeedMe/issues/120

### 4.6.4
###### 2026-2-2
- [优化] AI设置改进，需要重新设置。https://github.com/seazon/FeedMe/issues/127
  - 合并AI翻译和摘要的设置。
  - 支持模型选择。
  - 支持火山方舟。
- [优化] 添加内购免费试用提示。
- [修复] 修复免费用户的应用内购买页面崩溃的问题。
- [修复] 修复AI总结在RTL语言中文本方向不正确的问题。https://github.com/seazon/FeedMe/issues/64#issuecomment-3298471826
- [修复] 修复RSS解析字符集错误的问题。https://github.com/seazon/FeedMe/issues/124

### 4.6.3
###### 2026-1-25
- [优化] 文章列表和播放器小部件改进。 https://github.com/seazon/FeedMe/issues/120
  - 新选项（`设置`-`个性化`-`动态配色`）可启用Material You动态配色，支持 Android 12+。
  - 修复图片不显示的问题。
  - 修复文章项目不显示的问题。
- [优化] 改进嵌入的X内容。 https://github.com/seazon/FeedMe/issues/119
- [优化] 更新中文。
- [修复] 修复一些崩溃和小问题。

### 4.6.2
###### 2026-1-11
- [其他] 修改`应用内支付`页面并添加订阅付款类型。https://github.com/seazon/FeedMe/issues/115

### 4.6.1
###### 2026-1-4
- [修复] 如果未设置AI Summary的API key，隐藏文章页面中的`AI summary`。https://github.com/seazon/FeedMe/issues/109#issuecomment-3707562538
- [修复] 当显示标签的文章列表时，隐藏`订阅设置`菜单。
- [修复] 修复再次打开加载过AI summary的文章不显示AI summary的问题。

# 4.6.0
###### 2026-1-3
- [新增] 在导航栏显示标签列表。https://github.com/seazon/FeedMe/issues/71#issuecomment-3707037852
- [优化] 增加触发单个AI摘要的按钮。https://github.com/seazon/FeedMe/issues/109
- [优化] 增加显示刷新提示的选项。https://github.com/seazon/FeedMe/issues/110
- [优化] 自定义分享模板也适用于第三方应用。https://github.com/seazon/FeedMe/issues/100
- [修复] 修复Folo订阅失败的问题。
- [修复] 修复日期解析问题。https://github.com/seazon/FeedMe/issues/97

### 4.5.16
###### 2025-12-8
- [优化] 荧光笔支持字母排序。https://github.com/seazon/FeedMe/issues/94
- [修复] 修复Gemini API无法工作的问题。https://github.com/seazon/FeedMe/issues/96

### 4.5.15
###### 2025-12-7
- [优化] 支持通过类别过滤。https://github.com/seazon/FeedMe/issues/87
- [优化] 同步完成后始终显示刷新列表提示。
- [修复] 修复 InoReader 无法获取一些加星文章的问题。 https://github.com/seazon/FeedMe/issues/93
- [修复] 修复第3方应用菜单图标不显示的问题。https://github.com/seazon/FeedMe/issues/81

### 4.5.14
###### 2025-11-16
- [修复] 修复Folo搜索失败的问题。
- [修复] 修复第3方应用菜单图标不显示的问题。https://github.com/seazon/FeedMe/issues/81
- [修复] 修复下拉菜单背景问题。https://github.com/seazon/FeedMe/issues/82
- [修复] 修复一些小问题。

### 4.5.13
###### 2025-9-12
- [优化] 当主题设置为跟随系统时，切换主题能更新小部件的主题。
- [优化] RTL优化。https://github.com/seazon/FeedMe/issues/64

### 4.5.12
###### 2025-8-29
- [优化] RTL优化
  - 如果文本具有任何RTL文字，显示为RTL。https://github.com/seazon/feedme/issues/64
  - 更新一些图标以支持RTL方向，例如播放图标。
- [修复]修复发烧API同步问题。https://github.com/seazon/feedme/issues/68

### 4.5.11
###### 2025-8-22
- [优化] 添加Folo Star和Unstar API。https://github.com/seazon/feedme/issues/59
- [优化] AI摘要可以单独为订阅源或者类别设置了。https://github.com/seazon/feedme/issues/35
- [优化] 本地RSS的最大订阅数量增加到1000。
- [修复] 修复丢失在同步后保持未读状态。https://github.com/seazon/feedme/issues/61
- [修复] 修复自动切换到黑暗模式无效的问题。https://github.com/seazon/feedme/issues/57 https://github.com/seazon/feedme/issues/58

### 4.5.10
###### 2025-8-16
- [修复] 修复Fever API同步问题。https://github.com/seazon/FeedMe/issues/53
- [修复] 重新支持Armeabi-V7A的芯片。https://github.com/seazon/FeedMe/issues/54
- [修复] 修复Folo显示带有空白标题的问题。
- [修复] 修复系统标签没有隐藏的问题。
- [其他] 移除Pocket。

### 4.5.9
###### 2025-8-10
- [修复] 修复同步问题。

### 4.5.8
###### 2025-7-27
- [修复] 修复The Old Reader订阅API请求超时问题。https://github.com/seazon/feedme/issues/50

### 4.5.7
###### 2025-7-18
- [修复] 修复Feedly不能加星的问题。https://github.com/seazon/feedme/issues/44
- [修复] 修复Folo同步相关的问题。
- [修复] 修复崩溃问题。

### 4.5.6
###### 2025-7-15
- [修复] 修复使用Fever API登录失败的问题。
- [修复] 修复FeedMe Mobilizer返回406错误问题。https://github.com/seazon/feedme/issues/41

### 4.5.5
###### 2025-7-14
- [修复] 修复按键翻页不能准确滚动一页的问题，和错误地在上划时显示动作条的问题。https://github.com/seazon/feedme/issues/39
- [修复] 修复了一些Feedbin API不起作用的问题。
- [修复] 修复Feedbin Feed缺少类别的问题。
- [修复] 修复登出并重新登录后文章/订阅源显示不正确的问题。

### 4.5.4
###### 2025-7-10
- [修复] 修复崩溃问题。https://github.com/seazon/FeedMe/issues/38

### 4.5.3
###### 2025-7-9
- [其他] 升级第三方库。

### 4.5.2
###### 2025-7-7
- [优化] 现在使用翻译和摘要功能必须配置API key。如果没有配置会显示提示。
- [优化] 如果文本小于280字时停止调用AI摘要。
- [修复] 修复文章页面无法切换显示feed视图的问题。
- [修复] 修复修改订阅源标题错误的问题。
- [修复] 修复文档链接错误。
- [其他] 升级第三方库。

### 4.5.1
###### 2025-7-2
- [新增] Folo支持订阅和取消订阅。
- [优化] Folo支持播客RSS。

# 4.5.0
###### 2025-6-27
- [新增] 支持Folo。https://github.com/seazon/FeedMe/issues/24
- [新增] 支持文章页面上的AI摘要。
- [优化] 默认情况下文章列表标题的翻译不再需要API key/token。

### 4.4.9
###### 2025-6-25
- [修复] 修复同步中断的问题。

### 4.4.8
###### 2025-6-3
- [修复] 修复Local RSS同步失败的问题。https://github.com/seazon/FeedMe/issues/30
- [修复] 修复崩溃问题。

### 4.4.7
###### 2025-5-18
- [修复] 修复GoogleReader和TTRSS同步失败和崩溃的问题。https://github.com/seazon/FeedMe/issues/20

### 4.4.6
###### 2025-5-17
- [修复] 修复同步失败和崩溃的问题。https://github.com/seazon/FeedMe/issues/20

### 4.4.5
###### 2025-5-16
- [优化] 清除缓存时提供可选项。https://github.com/seazon/FeedMe/issues/10 https://github.com/seazon/FeedMe/issues/13
- [修复] 修复同步失败和崩溃的问题。https://github.com/seazon/FeedMe/issues/20

### 4.4.4
###### 2025-5-7
- [修复] 修复Fever同步失败和崩溃的问题。https://github.com/seazon/FeedMe/issues/20

### 4.4.3
###### 2025-5-6
- [修复] 修复同步失败和崩溃的问题。https://github.com/seazon/FeedMe/issues/20

### 4.4.2
###### 2025-5-6
- [修复] 修复TTRSS同步失败和崩溃的问题。https://github.com/seazon/FeedMe/issues/20

### 4.4.1
###### 2025-4-30
- [修复] 修复一个登录时的崩溃问题。

# 4.4.0
###### 2025-4-30
- [新增] 文章列表标题翻译。https://github.com/seazon/feedme/issues/9
- [优化] 更新西班牙语/俄语。https://github.com/seazon/feedme/issues/2
- [修复] 修复了文章的耗时加载问题。https://github.com/seazon/feedme/issues/14
- [修复] WebP映像不显示问题。https://github.com/seazon/feedme/issues/4

### 4.3.10
###### 2025-3-29
- [优化] 更新西班牙语。
- [修复] 修复打开微信公众号链接的web页面失败的问题。 https://github.com/seazon/feedme/issues/8
- [修复] 解决一些小问题。

### 4.3.9
###### 2025-3-8
- [优化] 更新中文和德语。 https://github.com/seazon/feedme/issues/639#issuecomment-2609741358
- [修复] 修复同步从未完成问题。 https://github.com/seazon/feedme/issues/778
- [修复] 修复崩溃问题。 https://github.com/seazon/feedme/issues/809

### 4.3.8
###### 2025-2-22
- [新增] 文章列表页面新增菜单`Play list (title only)`。
- [优化] 新增隐藏Favicon的选项。https://github.com/seazon/feedme/issues/444
- [优化] 文章列表小部件的标题最大行数增加至3行。
- [修复] 修复小部件图像不显示问题。https://github.com/seazon/feedme/issues/600
- [修复] 修复崩溃问题。

### 4.3.7
###### 2025-2-4
- [优化] 更新图片下载和显示逻辑。https://github.com/seazon/FeedMe/issues/796
- [优化] 在文章列表中显示 favicon。https://github.com/seazon/FeedMe/issues/444
- [修复] 修正缩略图在`Modern`和`微博`视图中不显示的问题。https://github.com/seazon/FeedMe/issues/795 https://github.com/seazon/FeedMe/issues/784
- [修复] 点击带有链接的图片时打开图片。https://github.com/seazon/FeedMe/issues/782
- [修复] 修复某些 Android 15 设备上缺失小部件圆角的问题。

### 4.3.6
###### 2025-1-8
- [优化] 新字体：Atkinson Hyperlegible。 https://github.com/seazon/FeedMe/issues/779
- [优化] 点击文章页面音频图标时在FeedMe中播放音频。 https://github.com/seazon/FeedMe/issues/653
- [修复] 修复与 Commafeed/Fever API 同步时的 JSON 解析错误。 https://github.com/seazon/FeedMe/issues/695
- [修复] 修复崩溃问题。

### 4.3.5
###### 2024-12-2
- [修复] 在大屏设备上点击`设置`、`探索`和`订阅`不能跳转的问题。https://github.com/seazon/FeedMe/issues/772

### 4.3.4
###### 2024-12-1
- [修复] 修复大屏设备上的崩溃问题。https://github.com/seazon/FeedMe/issues/772

### 4.3.3
###### 2024-11-30
- [优化] 支持 Http 代理。https://github.com/seazon/FeedMe/issues/749#issuecomment-2439908378
- [优化] 改进深色主题中 feed 标题的颜色。https://github.com/seazon/FeedMe/issues/767
- [优化] 支持在 `设置`->`服务` 中自定义 Listen Note API token（用于在探索页面中`搜索`播客）。
- [修复] 修复阅读时间不正确的问题。https://github.com/seazon/FeedMe/issues/761 / https://github.com/seazon/FeedMe/issues/764
- [修复] 修复导航栏计数不更新的问题。https://github.com/seazon/FeedMe/issues/768

### 4.3.2
###### 2024-11-13
- [优化] 订阅源设置中的新选项可显示/隐藏文章的附件图像。 https://github.com/seazon/FeedMe/issues/170
- [优化] 支持HTTP基本认证。 https://github.com/seazon/FeedMe/issues/345
- [修复] 修复崩溃问题。

### 4.3.1
###### 2024-10-20
- [优化] 文章列表控件数量可配置。https://github.com/seazon/FeedMe/issues/600
- [优化] 文章页面显示小图片占位符。https://github.com/seazon/FeedMe/issues/740
- [修复] 修复文章deeplink问题。https://github.com/seazon/FeedMe/issues/755
- [修复] 修复播放器节目 show note 时间解析错误。
- [修复] 修复崩溃问题。

# 4.3.0
###### 2024-9-27
- [新增] 新小部件：文章列表。
- [优化] 改进文章页的NAV面板。 https://github.com/seazon/FeedMe/issues/642
- [修复] 修复了尽管设置仅 Wi-Fi 选项，图像仍会通过移动数据下载的问题。 https://github.com/seazon/FeedMe/issues/740
- [修复] 修复标记为全部已读但仍然可以已读文章的问题。 https://github.com/seazon/FeedMe/issues/743
- [修复] 修复某些集成的应用菜单始终显示在菜单中的问题。 https://github.com/seazon/FeedMe/issues/729
- [修复] 修复电子墨水主题逻辑问题。

### 4.2.10
###### 2024-8-24
- [优化] 文章详情页增加透明触摸区域可上下滚动，仅作用于电子墨水主题。 https://github.com/seazon/FeedMe/issues/642
- [优化] 分享模板支持作者和日期。 https://github.com/seazon/FeedMe/issues/732
- [修复] `Modern`视图中不应显示缩略图开关。 https://github.com/seazon/FeedMe/issues/728
- [修复] 优化NAV侧栏切换片段时的延迟。
- [修复] 修复崩溃问题。

### 4.2.9
###### 2024-7-19
- [优化] 优化图片加载逻辑，解决部分问题：
  - 注意：此版本会影响已下载图片的显示，请更新版本后清除缓存重新同步，以获得更好的体验。
  - 加快文章页面中图像的显示速度。 https://github.com/seazon/FeedMe/issues/721
  - 修复图像不显示问题。 https://github.com/seazon/FeedMe/issues/686
  - 修复点击任意图片时显示第一张图片的问题。 https://github.com/seazon/FeedMe/issues/379
- [修复] 修复 RSS URL 解析问题。

### 4.2.8
###### 2024-7-12
- [修复] 修复侧栏选中的类别被展开的问题。

### 4.2.7
###### 2024-7-11
- [优化] 在`实验室`中添加`防误触`选项。 https://github.com/seazon/FeedMe/issues/720
- [修复] 修复标记全部已读时不会移动到下一个订阅源/类别的问题。 https://github.com/seazon/FeedMe/issues/713
- [修复] 修复订阅源图标不显示的问题。 https://github.com/seazon/FeedMe/issues/714
- [修复] 删除 Google Web Light mobilizer。 https://github.com/seazon/FeedMe/issues/719
- [修复] 修复一些小问题。

### 4.2.6
###### 2024-7-7
- [修复] 降低了崩溃概率。https://github.com/seazon/FeedMe/issues/718

### 4.2.5
###### 2024-7-4
- [修复] 新选项（设置 -> 实验室 -> 禁用启用浏览器 JavaScript）禁用 JavaScript，暂时解决 webview 空白页问题。https://github.com/seazon/FeedMe/issues/700
- [修复] 修复崩溃问题。

### 4.2.4
###### 2024-6-22
- [优化] Feed设置页面显示feed url。
- [修复] 修复点击导航栏时崩溃的问题。
- [修复] 修复导航栏图标不可点击的问题。 https://github.com/seazon/FeedMe/issues/693#issuecomment-2145085680
- [其他] 升级第3方库。

### 4.2.3
###### 2024-6-3
- [优化] 支持按作者和文本搜索。 https://github.com/seazon/FeedMe/issues/703
- [优化] Feed 过滤器也适用于文章文本。 https://github.com/seazon/FeedMe/issues/672
- [修复] 修复点击导航栏图标时不正确的展开行为。 https://github.com/seazon/FeedMe/issues/693
- [修复] 修复自动标记已读不适用于按钮导航的问题。
- [修复] 修复视频无法播放的问题。 https://github.com/seazon/FeedMe/issues/708
- [修复] 修复崩溃问题。

### 4.2.2
###### 2024-5-11
- [修复] 修复文章页面使用对讲工具时播放文章列表内容的问题。
- [修复] 修复图像块不起作用的问题。 https://github.com/seazon/FeedMe/issues/701
- [修复] 修复WebView在全屏模式下软键盘可见时不支持调整布局的问题。
- [修复] 修复登录屏幕中的重复项目。 https://github.com/seazon/FeedMe/issues/688#issuecomment-2020040906

### 4.2.1
###### 2024-3-9
- [新增] 添加新选项以禁用阅读后自动标记为已读。 https://github.com/seazon/FeedMe/issues/531
- [修复] 修复订阅问题。 https://github.com/seazon/FeedMe/issues/683
- [修复] 修复订阅详细信息屏幕上的崩溃和性能问题。

# 4.2.0
###### 2024-3-4
- [新增] 支持本地RSS。
- [新增] 添加Miniflux服务。
- [新增] 部分界面重新设计。
  - 登录界面。
  - 订阅列表和详细信息界面。
  - 新的 OPML 提要选择对话框。
  - 将`设置`-`同步`-`高级`移至订阅列表界面。
- [新增] Feedly 支持编辑订阅。
- [优化] FeedMe 不再响应来自外部应用的 http/https URL 意图。 https://github.com/seazon/FeedMe/issues/678
- [优化] 增加全屏播放视频时禁用自动横向的选项(`设置` - `界面` - `Full Screen Playback`)。 https://github.com/seazon/FeedMe/issues/661
- [优化] 支持Feedbin缩略图。 https://github.com/seazon/FeedMe/issues/646
- [优化] 调整视频高度。 https://github.com/seazon/FeedMe/issues/675
- [优化] 始终在导航侧显示同步图标。 https://github.com/seazon/FeedMe/issues/682
- [优化] 调整加载图标偏移。 https://github.com/seazon/FeedMe/issues/681
- [修复] 修复 OPML 导入在 Android 14 上不起作用的问题。
- [修复] 其他小更新。

### 4.1.8
###### 2024-1-18
- [修复] 修复导航上一篇或下一篇文章时滚动冻结的问题。 https://github.com/seazon/FeedMe/issues/671

### 4.1.7
###### 2024-1-5
- [修复] 修复崩溃问题。

### 4.1.6
###### 2023-12-31
- [修复] 修复视频全屏后异常退出的问题。 https://github.com/seazon/FeedMe/issues/665

### 4.1.5
###### 2023-12-07
- [优化] 优化 HTML code 标签的样式。
- [优化] `设置`-`操纵`中新增选项：禁止在文章页面打开图片。
- [修复] 修复 HTML code 标签中的解析错误。 https://github.com/seazon/FeedMe/issues/659
- [修复] 修复一些崩溃问题。

### 4.1.4
###### 2023-11-27
- [修复] 修复在 Android 14 上播放音频时崩溃的问题。
- [修复] 修复`Split Action Bar`描述错误。 https://github.com/seazon/FeedMe/issues/660

### 4.1.3
###### 2023-11-12
- [修复] 修复LED颜色配置问题。https://github.com/seazon/FeedMe/issues/654

### 4.1.2
###### 2023-11-9
- [优化] 改进NAV侧标顶部布局。
- [优化] 改进确认弹窗。
- [修复] 修复pre标签格式问题。https://github.com/seazon/FeedMe/issues/652

### 4.1.1
###### 2023-10-23
- [修复] 更新库版本。

# 4.1
###### 2023-10-21
- [新增] FeedMe Mobilizer 选择器。 https://github.com/seazon/FeedMe/issues/622
- [新增] 新的小部件：播放器小部件。
- [优化] `设置`-`界面`优化`紧凑布局`，支持更多布局选项。
- [优化] 更新开关样式。
- [修复] 修复 FeedMe Mobilizer 的图像解析错误问题。 https://github.com/seazon/FeedMe/issues/364

### 4.0.4
###### 2023-10-8
- [优化] 在备份中包含荧光标签数据。 https://github.com/seazon/FeedMe/issues/615
- [修复]修复 Feedbin mobilizer 的问题。 https://github.com/seazon/FeedMe/issues/602 https://github.com/seazon/FeedMe/issues/577

### 4.0.3
###### 2023-10-6
- [修复] 修复不能设置同步间隔为4小时的问题。 https://github.com/seazon/FeedMe/issues/630
- [修复] 修复内置浏览器深色模式不起作用的问题。
- 
### 4.0.2
###### 2023-9-15
- [优化] 支持设置文章列表卡片的边距。
- [修复] 修复启动时没有显示侧栏的问题。 https://github.com/seazon/FeedMe/issues/612
- [修复] 修复启动时同步不起作用的问题。 https://github.com/seazon/FeedMe/issues/607
- [修复] 修复后退动作错误逻辑。

### 4.0.1
###### 2023-9-2
- [优化] 文章页边距最小值调整。
- [修复] 修复文章页边距过大的问题。
- [修复] 修复当打开app时自动滚动到上次阅读位置的问题。 https://github.com/seazon/FeedMe/issues/591
- [其他] 移除广告。

### 4.0.0
###### 2023-8-30
- [修复] 修复导入导出 OPML 失败的问题。

### 4.0.0-Canary-11
###### 2023-8-20
- [DE-BUFF] 在文章列表中显示广告。
- [优化] 添加忽略电池优化白名单的提示。 https://github.com/seazon/FeedMe/issues/91#issuecomment-1683809364
- [优化] 同步间隔新增选项：10分钟。
- [优化] 禁用“紧凑布局”将始终显示单屏。 https://github.com/seazon/FeedMe/issues/556#issuecomment-1660290318
- [修复] 修复图像以音乐格式显示。 https://github.com/seazon/FeedMe/issues/364
- [修复] 修复蓝牙控件不起作用的问题。 https://github.com/seazon/FeedMe/issues/581
- [修复] 修复到达底部时无法自动标记已读的问题。 https://github.com/seazon/FeedMe/issues/574

### 4.0.0-Canary-10
###### 2023-8-2
- [fix] Fix mobilizer not work issue. https://github.com/seazon/FeedMe/issues/567

### 4.0.0-Canary-9
###### 2023-8-1
- [新增] 添加紧凑布局选项。 https://github.com/seazon/FeedMe/issues/556
- [修复] 修复更新同步间隔时崩溃的问题。<b>如果您从 Canary 8 升级，需要更新`设置` - `缓存` - `阅读列表`以避免再次崩溃。</b> https://github.com/seazon/FeedMe/issues/561
- [修复] 修复图像显示为音乐icon的问题。 https://github.com/seazon/FeedMe/issues/364
- [修复] 修复从`加星条目”切换到“所有条目”后菜单栏消失的问题。 https://github.com/seazon/FeedMe/issues/560
- [修复] 修复退出全屏视频后侧边栏不可点击的问题。 https://github.com/seazon/FeedMe/issues/554

### 4.0.0-Canary-8
###### 2023-7-29
- [优化] 添加翻页百分比选项。
- [优化] 用于强调色和荧光标签颜色的新颜色选择器。
- [优化] 确认框按钮垂直摆放。
- [优化] 在 url 对话框中显示 url。 https://github.com/seazon/FeedMe/issues/517#issuecomment-1629953259
- [优化] 导航现在可以通过滑动关闭。 https://github.com/seazon/FeedMe/issues/546
- [优化] 优化选中条目的颜色。 https://github.com/seazon/FeedMe/issues/538
- [修复] 修复双面板情况下无法标记已读的问题。 https://github.com/seazon/FeedMe/issues/543
- [修复] 关闭沉浸模式时始终显示工具栏。
- [修复] 增加导航栏底部空间。 https://github.com/seazon/FeedMe/issues/553

### 4.0.0-Canary-7
###### 2023-7-14
- [优化]记住文章阅读位置。 https://github.com/seazon/FeedMe/issues/526
- [优化]更好的处理界面和导航栏的关系当导航栏位于屏幕左侧或右侧时。
- [修复]修复内置浏览器分享时崩溃的问题。 https://github.com/seazon/FeedMe/issues/522#issuecomment-1605891128
- [修复]修复无法加载文章列表第二页的问题。 https://github.com/seazon/FeedMe/issues/542

### 4.0.0-Canary-6
###### 2023-6-22
- [修复]修复文章列表中出现大空白的问题。 https://github.com/seazon/FeedMe/issues/532

### 4.0.0-Canary-5
###### 2023-6-21
- [修复] 修复操作栏菜单显示不正确的问题。 https://github.com/seazon/FeedMe/issues/517#issuecomment-1594359875
- [修复] 修复文章列表从其他屏幕返回时自动滚动的问题。 https://github.com/seazon/FeedMe/issues/528

### 4.0.0-Canary-4
###### 2023-6-17
- [新增] 点击文章页面的feed标题可以进入该feed的文章列表页面。 https://github.com/seazon/FeedMe/issues/523
- [优化] 更新沉浸模式。 https://github.com/seazon/FeedMe/issues/517#issuecomment-1590289087
- [修复] 修复 Tiny Tiny RSS 无法同步到未读条目的问题。 https://github.com/seazon/FeedMe/issues/525
- [修复] 修复旋转屏幕后视频停止播放的问题。 https://github.com/seazon/FeedMe/issues/517#issuecomment-1586380529
- [修复] 修复分享到微信崩溃的问题。 https://github.com/seazon/FeedMe/issues/522#issuecomment-1593792701

### 4.0.0-Canary-3
###### 2023-6-15
- [优化]更新中文。 https://github.com/seazon/FeedMe/issues/517#issuecomment-1590312904
- [修复]修复文章页菜单没有更新的问题。 https://github.com/seazon/FeedMe/issues/517#issuecomment-1589336638
- [修复]修复下拉刷新不起作用的问题。 https://github.com/seazon/FeedMe/issues/517#issuecomment-1589351824

### 4.0.0-Canary-2
###### 2023-6-13
- [修复]文章列表中的强调背景色问题。 https://github.com/seazon/FeedMe/issues/517#issuecomment-1586292674
- [修复]左右滑动功能名称与实际功能不匹配的问题。 https://github.com/seazon/FeedMe/issues/517#issuecomment-1587651850

# 4.0.0-Canary-1
###### 2023-6-11
#### 基于 Material You 的新界面
- 卡片扁平化，圆角化 *
- 强调色在深色模式下使用低饱和度颜色
- 启动图标支持 Material You (Android 13+)
#### 大屏适配
- 根据屏幕尺寸展示不同布局
- 键盘快捷键支持 *
#### 音频
- 支持直接流媒体播放，不需要下载
- 音频支持跳过静音
- sleep time 支持单集结束
- 支持播放搜索到的，未订阅的单集
- 移除播放界面的加星功能
- 播客下载可配置
#### 视频
- 视频支持全屏播放
#### 订阅
- 输入某些网站地址时，自动转成rss地址 *
#### 其他
- 标记已读优化
  - 长按标记所有已读时，弹出更多选项（标记一天前为已读，标记一周前为已读）
  - 长按文章除了 标记以上已读外，新增 标记以下已读
- 移除文章页图片占满宽度的特性及设置项，现在总是和文字对齐
- 优化favicon显示 *
- 文章段落目录TOC *
- 新应用内支付商品：榴莲
- 内置浏览器打开外部链接时，会有提示，并且可以记住你的选择。你也可以在设置-缓存-清除默认操作 重置。

`*` 表示功能可用，但未来版本中还会继续完善