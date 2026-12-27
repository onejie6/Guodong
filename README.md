# 过冬 · 1846

仅供娱乐，非授权禁止商用 qwq

![《过冬》标题画面，暮色中亮着灯的帆船被封在冰湾里](images/winter.jpg)

一八四六年，你的船冻在了海湾里。船壳破了，舵轮丢了，主帆也被风撕开了。太阳下山前，你得先给自己盖一间能生火的屋子。

《过冬》是一款第一人称单人生存游戏。你可以顺着蹄印去追驯鹿，在冰上凿洞钓鱼，也可以把雪橇串起来，把一整片林子的木头运回家。等船修好、冰面裂开，就轮到你掌舵了。

## 下载游戏

| 版本 | 适用电脑 | 解压后打开 |
| --- | --- | --- |
| [下载 Windows 版](https://github.com/onejie6/Guodong/releases/download/v1.3.0/Guodong-1.3-Windows-x64.zip) | Windows 10 / 11，Intel 或 AMD 64 位，支持 Vulkan | `Guodong.exe` |
| [下载 Mac 版](https://github.com/onejie6/Guodong/releases/download/v1.3.0/Guodong-1.3-macOS-arm64.zip) | Apple 芯片，macOS 12 或更高版本 | `过冬.app` |

[预告片 · 1 分 47 秒 · 英文旁白与中英字幕](https://github.com/onejie6/Guodong/releases/download/v1.3.0/Guodong-1.3-trailer.mp4)　·　[发布说明与文件校验](https://github.com/onejie6/Guodong/releases/tag/v1.3.0)　·　[完整玩法指南](GUIDE.md)

只需下载对应系统的游戏压缩包。这个仓库用于发布成品和指南，GitHub 自动生成的 Source code 压缩包里没有游戏。

- **Windows** 请先完整解压，保留同一文件夹里的 `Guodong.exe` 和 `Guodong.pck`。这个版本在 Wine 环境下验证过，尚未在实体 Windows 电脑上测试。
- **Mac** 目前仅支持 Apple 芯片。应用采用本地签名，未经 Apple 公证。Windows 程序也未使用商业代码签名，系统可能提示无法验证发布者。
- **首次启动** 显卡需要准备光影，画面下方的小船会标出加载进度。有些步骤需要等一会儿。进入主菜单后可以切换画质、中文或英文配音，也可以关闭配音、保留中文字幕。

## 第一个冬天

1. **上岸找补给。** 靠近货箱，按住 E 撬开，按空格全部拿走。左边是你身上的东西，右边是箱里的物资。
2. **天黑前盖好屋子。** 砍倒一棵树，按 E 扛起木头。按 B 选图纸，用左键摆好，再按 E 填料。地板一根木头，木墙两根。记得留门，封好屋顶再砌壁炉。
3. **给远航备粮。** 寻找鹿蹄印，或带着鱼竿去凿冰。把猎物和鱼烤熟，留八份挂在甲板的口粮架上。
4. **赶在破冰前修船。** 开局默认 15 天，想慢慢探索可以选 30 天。补船壳、换舵轮、补帆、备好口粮。提前完成后睡上一晚，第二天早上就能起航。错过破冰日也能继续修船。

| 岸边的货箱 | 极光下的家 |
| --- | --- |
| ![货箱边铺开了背包里的物资和随身工具](images/supplies.jpg) | ![雪夜里亮着灯的三层木屋](images/cabin.jpg) |

## 常用按键

| 按键 | 动作 |
| --- | --- |
| WASD / Shift / Ctrl / 空格 | 移动、跑、蹲下、跳 |
| E / G | 互动、放下木头或停放整串雪橇 |
| 1 / 2 / 左键 | 切换斧头或弓、使用手里的工具 |
| B / 滚轮 / R / 右键 | 打开图纸、切换、旋转、拆除 |
| I / Q / F | 背包与制作、吃东西、提灯 |
| P / Esc | 拍照、暂停与存档 |

左下角三枚圆表分别显示体温、饱腹和生命。下方白条是体力，跑步、挥斧和拉弓都会消耗它。耗尽后慢走一会儿，白条回到金色标记就能再跑。

## 存档与反馈

每天早上自动存档。也可以按 Esc 选择「存好，离开」。更新前可以先备份存档。

| 系统 | 存档 |
| --- | --- |
| Windows | `%APPDATA%\过冬\save.json` |
| macOS | `~/Library/Application Support/过冬/save.json` |

遇到问题可以[提交反馈](https://github.com/onejie6/Guodong/issues)，写上操作系统、显卡型号、出现问题前的操作。截图或日志片段中如有个人信息，请先遮掉。

## 制作与许可

使用 Godot 4.8 制作。模型与贴图部分来自 Poly Haven。题字取自 Ma Shan Zheng，正文使用思源宋体。游戏包含合成配音，载入画面为生成插画。

游戏与预告片配乐由 [Scott Buckley](https://www.scottbuckley.com.au/) 创作，采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。预告片使用 [Vanguard](https://www.scottbuckley.com.au/library/vanguard/) 和 [Decoherence](https://www.scottbuckley.com.au/library/decoherence/)，经过剪辑与混音。所有音乐曲目、声音来源、字体和引擎许可详见[完整署名与许可](CREDITS.txt)。
