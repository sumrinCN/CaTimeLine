# 时空校准者 · CA Timeline（CaTimeLine）

CA 虚构企划旗下的视觉小说 / 解谜闯关游戏 Demo。世界线出现偏移，玩家扮演「裁决者」，通过回溯过去、观测现在、修正未来，让错位的时间线重新回正。

> 本仓库为 CA 企划内部创作的开源存档。游戏内立绘、照片、音乐与剧情文案的版权归 CA 企划及相关创作者所有，请勿用于商业用途。

## 快速开始

**下载方式**：到 [Releases 页面](https://github.com/sumrinCN/CaTimeLine/releases) 选择压缩包：

每个版本独立发布，在 [Releases 页面](https://github.com/sumrinCN/CaTimeLine/releases) 下载：

| 版本 | 压缩包 | 内容 | 适用 |
| --- | --- | --- | --- |
| [启动器 v1.0](https://github.com/sumrinCN/CaTimeLine/releases/tag/v1.0-launcher) | `CaTimeLine-Launcher.zip` | 启动器（必下） | 想自己导入数据包的玩家 |
| [第一卷 v1.0](https://github.com/sumrinCN/CaTimeLine/releases/tag/v1.0-vol1) | `CaTimeLine-Vol1.zip` | 启动器 + 第一卷数据包 | 直接玩第一卷 |
| [抖音特别篇 v1.0](https://github.com/sumrinCN/CaTimeLine/releases/tag/v1.0-douyinsp1) | `CaTimeLine-DouyinSP1.zip` | 启动器 + 抖音特别篇数据包 | 直接玩抖音特别篇 |
| [抖音特别篇·小站版 v1.0](https://github.com/sumrinCN/CaTimeLine/releases/tag/v1.0-douyinsite) | `CaTimeLine-DouyinSite.html` | 单个 HTML，免启动器，仅含抖音特别篇 3 关；通关后引导下载完整版 | 抖音小站 / 网页托管 |
| [Demo v1.0](https://github.com/sumrinCN/CaTimeLine/releases/tag/v1.0-demo) | `CaTimeLine-Demo.zip` | 独立 Demo（无需启动器） | 只想快速试玩 |
| [完整合集 v1.0](https://github.com/sumrinCN/CaTimeLine/releases/tag/v1.0-full) | `CaTimeLine-Full.zip` | 全部文件与素材 | 收藏/二次创作 |

解压后双击 `启动游戏.bat`（Windows）或 `启动游戏.command`（macOS）即可在浏览器中开始游戏，无需安装。使用启动器时，在界面内导入对应的 `.json` 数据包即可。

其他方式：

- **推荐方式**：用浏览器打开 `launcher.html`（启动器），在启动器中加载数据包：
  - `时空校准者-第一卷.json`（CA-VOL1）
  - `时空校准者-抖音特别篇.json`（CA-DY-SP1）
- **直接试玩 Demo**：也可以直接用浏览器打开 `时空校准者-CA-Timeline游戏（demo）.html`。
- 两个 `.json` 是启动器使用的**数据包**（内部为编码后的游戏内容），不要直接双击打开。
- 建议使用最新版 Chrome / Edge / Safari，本地文件即可运行，无需联网与安装。

## 目录结构

```
CaTimeLine/
├── launcher.html                         # 游戏启动器（加载 JSON 数据包）
├── 时空校准者-CA-Timeline游戏（demo）.html  # 独立可玩的 5 关 Demo
├── 时空校准者-第一卷.json                 # 第一卷数据包（CA-VOL1）
├── 时空校准者-抖音特别篇.json             # 抖音特别篇数据包（CA-DY-SP1）
├── 时空校准者-抖音特别篇-小站版.html       # 抖音小站版（单文件、免启动器、通关引导完整版）
├── 《时空校准者·CA Timeline》企划.docx      # 企划设定文档
├── 时光校准.flac                         # 主题曲《时光校准》
├── 时光校准歌词.docx                     # 主题曲歌词
├── Calogo.JPG                             # CA Logo
└── 人物/                                 # 六位角色立绘 / 照片
    ├── 罕明豪（队长）.JPG
    ├── 杰哥（寻迹者）.JPG
    ├── 临滇川（溯光者）.JPG
    ├── 颜值博主（纠错者）.JPG
    ├── 贝贝宝（稳态者）.JPG
    └── Sumr（裁决者）.PNG
```

## 角色

| 角色 | 身份 |
| --- | --- |
| 罕明豪 | 队长 |
| 杰哥 | 寻迹者 |
| 临滇川 | 溯光者 |
| 颜值博主 | 纠错者 |
| 贝贝宝 | 稳态者 |
| Sumr | 裁决者（玩家视角） |

## Demo 关卡

1. **初线偏移** —— 时间线出现第一道裂痕
2. **声序错位** —— 音乐榜的顺序被打乱
3. **事件留白** —— 关键事件从记录中消失
4. **分支紊流** —— 未来的可能性开始失控
5. **基线回正** —— 校准完成，时间线归位

核心规则：**过去与未来只读，只有「现在」可以操作。** 每关需要在三条线索中找出真相，并在三个修复方案中做出选择；错误选择会触发吐槽结局，正确选择才能推进剧情。

## 鸣谢

感谢所有参与企划的成员，以及每一位愿意陪 CA 把时间线校准回正的人。

## License

本仓库内容采用 **Creative Commons 署名-非商业性使用-相同方式共享 4.0（CC BY-NC-SA 4.0）** 协议，详见 [LICENSE](./LICENSE)。

- 允许下载、安装、个人游玩、转发与非商业性二次创作；
- 禁止任何商业用途；
- 基于本仓库的衍生作品须以相同协议共享。

> 人物照片、立绘与音乐素材仅用于本游戏及 CA 企划的非商业用途，禁止商用、恶意传播或用于 AI 训练；照片中人物的肖像权归本人所有。
