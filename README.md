# 海斗选牌助手 HexAssistant

Windows x64 便携版 · 海克斯大乱斗 · 免费非商业社区项目

**[下载最新正式版](https://github.com/Ricarchen/HexAssistant/releases/latest)**

在发布页 Assets 中选择名称以 **Windows-x64.zip** 结尾的完整便携包。解压到新目录，退出旧版后运行 AramAugmentPreview.exe。增量包、签名和更新清单由软件自动处理，不要单独运行。GitHub 的 Source code 压缩包只包含这个发布仓库的文件。

### 从 1.5.0 及更早版本升级

先手动下载一次 1.5.1 或更新的便携包。需要迁移设置时，在程序关闭后将旧版 userdata 复制到新目录合并。留着旧目录方便回退。

### 从 1.5.1 开始

发现新的签名版本时，选择「立即更新」「稍后提醒」或「跳过此版」。后台优先下载增量包，必要时使用完整包。更新会验证签名和文件完整性，保留 userdata，延后到非对局时安装并重新启动。请预留足够磁盘空间。旧程序备份存放在 .hex-update。若遇到联网问题，可改用完整便携包。

## 版本时间线

版本按开发顺序排列。1.5.2、1.6.0、1.6.1 为补发的历史版本，GitHub 显示实际公开时间。

| 版本 | 主要变化 |
| --- | --- |
| [1.5.0](https://github.com/Ricarchen/HexAssistant/releases/tag/v1.5.0) | 共享三卡同持统计，可在启动时同步数据 |
| [1.5.1](https://github.com/Ricarchen/HexAssistant/releases/tag/v1.5.1) | 增加签名验证和应用内更新，改进自动记牌 |
| [1.5.2](https://github.com/Ricarchen/HexAssistant/releases/tag/v1.5.2) | 用点击与画面变化判断选牌，按职责样本量校准队友评级 |
| [1.6.0](https://github.com/Ricarchen/HexAssistant/releases/tag/v1.6.0) | 增加本局战术、历史候选更正、双方阵容和乐队分析 |
| [1.6.1](https://github.com/Ricarchen/HexAssistant/releases/tag/v1.6.1) | 收录 79 位英雄的 178 条路线，可离线查流派、对比同一组候选 |
| [1.6.2](https://github.com/Ricarchen/HexAssistant/releases/tag/v1.6.2) | 换用暗金界面，默认打开本局战术，优化窄窗口导航与选牌提示 |
| [1.6.3](https://github.com/Ricarchen/HexAssistant/releases/tag/v1.6.3) | 刷牌时提示流派，结合已选牌和装备重算推荐，切换流派同步更新核心出装和商店提示 |

从 1.5.1 至 1.6.2 升到 1.6.3 时，在对局外点「设置」→「检查更新」→「立即更新」，无需逐版安装。1.6.2 优先下载约 8.9 MB 增量包，其他支持更新的旧版自动下载约 136 MB 完整包。旧版若无法直连 GitHub，可按上方说明手动安装。

## 使用与更新

- 在「搭配试算」点「流派示例」，分别试选终极刷新和踢踏舞，对比寒冰面对同一组候选时的推荐。试算不改写本局记录。
- 「本局战术」可切换自动推荐和手选玩法。「出装与加点」可查看对应的核心装备，商店提示需在设置中开启。流派加分用于排序，显示的胜率仍来自对局统计。
- 主界面进入「搭配试算」，选择「三卡示例」。已有两张牌时，助手会匹配这位英雄的三卡同持记录。样本没有记录选牌顺序，胜率差异不能解释为选这张牌带来的收益。
- 启用数据更新后，程序启动时在后台检查三卡统计。数据校验失败时保留本地快照，游戏补丁不一致时不套用。设置中的「检查更新」可以手动检查。
- 新程序通过 GitHub Releases 发布。检查更新无需登录 GitHub 或提供 API Key。
- 三卡更新请求只获取同一份汇总文件，不发送玩家昵称、战绩或截图。使用其他联网功能前请阅读随包说明。请不要分享自己使用后的 userdata 文件夹。

## 来源

三卡汇总由 [aramgg.com](https://aramgg.com/zh-CN/api) 提供，按英雄、三卡 ID 和地区保留样本量与胜负统计。仅收录数据源有样本的部分组合。更新取决于上游发布、免费额度与 GitHub Actions 运行情况。

本项目基于 [AramHex](https://github.com/czgreat/aramhex) 独立修改，感谢原作者和 [AramHex 数据项目](https://github.com/czgreat/aramhex-data)（CC BY-NC 4.0）、[ARAMKit](https://aramkit.cn/zh-CN)、Mayhem:Meta 与 [winer](https://github.com/sunerpy/winer) 的贡献。许可与组件说明见便携包中的 LICENSE、NOTICE.md 和 winer-LICENSE.txt。

与腾讯、Riot Games 及各数据提供者无隶属关系。请遵循游戏和所在地区相关规则。
