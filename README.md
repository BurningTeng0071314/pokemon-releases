# 冠军助手

**面向《宝可梦冠军》的 Windows 单打与双打对战记录工具。**

[**下载 V0.1.2 · Windows x64**](https://github.com/BurningTeng0071314/pokemon-releases/releases/download/v0.1.2/Champions-v0.1.2-win64.zip)　·　[版本说明与校验值](https://github.com/BurningTeng0071314/pokemon-releases/releases/tag/v0.1.2)　·　[项目反馈](https://github.com/BurningTeng0071314/pokemon-releases/issues/new)　·　[自愿赞助](./SPONSOR.md)　·　[致谢 Veyra](https://github.com/Likely7/Veyra-NRVideo)

我用采集卡把 Nintendo Switch 2 画面接到电脑上。打到第六回合时，谁先出手、上次吃了多少伤害、光墙还能挡几回合，光靠记忆很容易混。于是我做了冠军助手，把这些信息放在游戏画面旁边，打完也能逐回合回看。

## 下载与启动

下载 [**Champions-v0.1.2-win64.zip**](https://github.com/BurningTeng0071314/pokemon-releases/releases/download/v0.1.2/Champions-v0.1.2-win64.zip)，完整解压，双击 **冠军助手 V0.1.2.exe**。适用于 Windows 10 / 11 x64。启动时如提示缺少 WebView2，请安装 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/) 的 Evergreen 版。

本仓库用于发布程序、说明和接收反馈，助手工程源码保留在私有仓库。GitHub 的「Code → Download ZIP」和发行页自动生成的两个 Source code 压缩包只含本仓库的说明和配图。请下载上面的 Windows 程序包。下载和使用免费，赞助完全自愿。

## 接入游戏画面

**游戏区推荐横屏 16∶9、1920 × 1080、30 或 60 FPS。** 建议至少 1280 × 720，支持更高分辨率。这里指的是游戏本身占用的像素。小窗口外面再套一个 1080p 桌面，识别清晰度仍由小窗口决定。

| 画面来源 | 连接方法 |
| --- | --- |
| USB 采集卡 | 点「采集卡 → 授权查找」，选设备、分辨率和帧率，再点「连接并预览」。 |
| [Veyra](https://github.com/Likely7/Veyra-NRVideo) | 在独立的 Veyra 里连接采集卡、设置补帧，再到「窗口 / 投屏 → Veyra」选择它的播放窗口。 |
| [OBS](https://obsproject.com/) | 在 OBS 里右键预览或来源，打开窗口投影，再选择投影窗口。使用 [OBS 虚拟摄像机](https://obsproject.com/kb/virtual-camera-guide) 时，在「采集卡」里选择 OBS Virtual Camera。 |
| 手机投屏 | 先用自己的投屏工具把手机横屏镜像到电脑，再到「窗口 / 投屏 → 手机投屏」选择镜像窗口。 |
| 其他窗口或录像 | 用「其他窗口」共享播放器或屏幕，或从「本地视频」打开对战录像。 |

点「选择窗口或屏幕」后，在系统弹窗里确认要共享的画面。优先只共享游戏窗口，避免展示私人通知。请保持来源窗口播放且不要最小化。如果有黑边、标题栏或工具面板，点预览下方的「裁切」，检测黑边或手动调整，保留姓名、血条和战斗消息。确认预览后点「下一步」选择单打或双打。

视频展示了旧版的内嵌画面。**V0.1.2 使用独立窗口接入**，不捆绑 Veyra、OBS 或手机投屏软件。窗口沿用来源软件的输出。采集卡直连和本地录像可选兼容光流补帧。请避免让两个程序同时占用一台采集卡。

## 一场对战里能看到什么

| 阶段 | 可以做什么 |
| --- | --- |
| 准备队伍 | 扫描招式页和能力点页，核对配招、道具和数值，保存为自己的队伍。 |
| 选择首发 | 查看双方阵容和可能的首发对位，试算选出与后排组合。 |
| 对战进行中 | 查看双方招式的预计伤害范围、本局速度线、血量、异常状态、天气、场地与墙的剩余回合。 |
| 复盘 | 按回合查看出招、换人、掉血、回复和能力等级变化，找出对局的转折点。 |

### 实战示例

录屏第 6 回合，赛富豪和甲贺忍蛙在场。助手在同一屏里列出两个方向的伤害估算。

| 攻击方 | 招式 | 目标 | 预计伤害占目标满血的比例 |
| --- | --- | --- | ---: |
| 赛富豪 | 加农光炮 | 甲贺忍蛙 | **83.2%–98.7%** |
| 甲贺忍蛙 | 恶之波动 | 赛富豪 | **32.6%–38.9%** |

这是当时配置和场地条件下的估算。配点、道具、特性和能力等级改变后，结果也会变化。识别到的阵容可以手动校正。

## 画面与资料

- **采集和补帧**　补帧只改变电脑预览，可能增加延迟。F 全屏，H 收起或显示分析，R 校正阵容，M 静音。单打和双打可从顶栏切换。
- **队库与图鉴**　按宝可梦查找公开队伍、比赛与配置，查看冠军图鉴或全国图鉴。对战资料来自公开数据和历史样本，未接入 Pokémon HOME 官方实时数据库。
- **使用范围**　尽量从选人页开始。中途接入从看见的回合起算。未确认配招、道具、特性或能力点时，伤害表会采用参考配置。采集和识别在本机进行。3D 立绘和 2D 像素图内置，GIF 与公开资料更新需联网。
- **非官方工具**　画面识别和伤害估算可能有误，参加赛事请遵守主办方规则。

## 反馈与致谢

软件内也可找到[赞助页](./SPONSOR.md)。在赛前设置页点击右上角「？」，或在对战页打开「设置与帮助」，点顶部「自愿赞助」即可在系统浏览器中查看。只有主动点击才会打开链接。

欢迎[指出 Bug、提出修改意见](https://github.com/BurningTeng0071314/pokemon-releases/issues/new)。如果方便，请附上单打或双打、视频时间点、当时的操作和助手显示的结果。公开截图前请遮住个人信息。

特别感谢 **[Likely7](https://github.com/Likely7)** 和 [Veyra-NRVideo](https://github.com/Likely7/Veyra-NRVideo) 的所有贡献者，感谢你们开源并维护视频预览和补帧工具。

单打阵容参考 [PokeDB Tokyo](https://champs.pokedb.tokyo/guide/opendata)。单打统计使用 [PokéKit](https://poke.itlibra.com/en/opendata) 整理的 Smogon 与 Pokémon Showdown 样本。双打配置及使用率参考 [MetaRoll](https://metaroll.app/)，模拟引擎使用 [Pokémon Showdown](https://github.com/smogon/pokemon-showdown)。各项目、商标和素材的权利归相应权利人所有。

---

如果你想支持我下个月的 AI 订阅，欢迎[赞助一下](./SPONSOR.md)。
