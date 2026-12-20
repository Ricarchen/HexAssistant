# 海斗选牌助手 HexAssistant

Windows x64 便携版 · 海克斯大乱斗 · 免费非商业社区项目

**[下载最新正式版](https://github.com/Ricarchen/HexAssistant/releases/latest)**

在发布页 Assets 中选择名称以 **Windows-x64.zip** 结尾的完整便携包。解压到新目录，退出旧版后运行 AramAugmentPreview.exe。增量包、签名和更新清单由软件自动处理，不要单独运行。GitHub 的 Source code 压缩包只包含这个发布仓库的文件。

### 从 1.5.0 及更早版本升级

先手动下载一次 1.5.1 或更新的便携包。需要迁移设置时，在程序关闭后将旧版 userdata 复制到新目录合并。留着旧目录方便回退。

### 从 1.5.1 开始

发现新的签名版本时，选择「立即更新」「稍后提醒」或「跳过此版」。后台优先下载增量包，必要时使用完整包。更新会验证签名和文件完整性，保留 userdata，延后到非对局时安装并重新启动。请预留足够磁盘空间。旧程序备份存放在 .hex-update。若遇到联网问题，可改用完整便携包。

## 使用与更新

- 主界面进入「搭配试算」，选择「三卡示例」。已有两张牌时，助手会匹配这位英雄的三卡同持记录。样本没有记录选牌顺序，胜率差异不能解释为选这张牌带来的收益。
- 启用数据更新后，程序启动时在后台检查三卡统计。数据校验失败时保留本地快照，游戏补丁不一致时不套用。设置中的「检查更新」可以手动检查。
- 新程序通过 GitHub Releases 发布。检查更新无需登录 GitHub 或提供 API Key。
- 三卡更新请求只获取同一份汇总文件，不发送玩家昵称、战绩或截图。使用其他联网功能前请阅读随包说明。请不要分享自己使用后的 userdata 文件夹。

## 来源

三卡汇总由 [aramgg.com](https://aramgg.com/zh-CN/api) 提供，按英雄、三卡 ID 和地区保留样本量与胜负统计。仅收录数据源有样本的部分组合。更新取决于上游发布、免费额度与 GitHub Actions 运行情况。

本项目基于 [AramHex](https://github.com/czgreat/aramhex) 独立修改，感谢原作者和 [AramHex 数据项目](https://github.com/czgreat/aramhex-data)（CC BY-NC 4.0）、[ARAMKit](https://aramkit.cn/zh-CN)、Mayhem:Meta 与 [winer](https://github.com/sunerpy/winer) 的贡献。许可与组件说明见便携包中的 LICENSE、NOTICE.md 和 winer-LICENSE.txt。

与腾讯、Riot Games 及各数据提供者无隶属关系。请遵循游戏和所在地区相关规则。
