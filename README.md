# 第七哨所 | The Seventh Outpost

**AI 游戏全栈工程师个人作品** · Godot 4.7 / GDScript / Python · Windows x64 · v0.1

[下载双模式试玩包](https://github.com/Acessssssss/Seventh-Outpost/raw/main/SeventhOutpost-Win64.zip) · [观看或下载五场实机录屏（45 秒）](https://github.com/Acessssssss/Seventh-Outpost/raw/main/Battles.mp4)

我用一个像素战棋原型验证了从 AI 辅助美术生产到可运行游戏的完整流程。最核心的问题是：**棋盘上一个队伍只有一个单位，进入战斗后，怎样让五名士兵各自行动，再把战果准确写回棋盘？**

![实机录屏截帧：近战、射击、分队交锋和骑乘分离](showcase.jpg)

**[系统架构与战斗案例](ENGINEERING.md) · [AI 美术、调试工具与开发记录](WORKFLOW.md)**

我负责玩法与规则、技术方案、生成素材筛选、动画调帧、问题复现和验收。Codex 辅助编写与修改代码、整理测试和打包，Nano Banana 与 PixelLab 参与角色设计和像素动画生产。项目范围是单机游戏客户端、内容工具与交付，不包含服务端。

核心原型阶段为 2026 年 7 月 6 日至 8 月 19 日，跨度 **45 个自然日，352 次本地提交**。本仓库只记录公开展示版本。

### 45 秒看什么

| 视频位置 | 对战 | 观察点 |
|---|---|---|
| 00:00 | 阿什伍德对黄狼 | 一个指挥官如何逐个处理多个目标 |
| 00:11 | 米娅对黄狼 | 箭离弦、目标接近、命中反馈的先后关系 |
| 00:19 | 民兵对黄狼 | 三条交战线上的分散寻敌与收拢 |
| 00:29 | 弓兵对骑兵 | 多箭齐射与不中途停步的骑兵冲阵 |
| 00:39 | 阿什伍德对维兰 | 骑手被击飞后，坐骑继续前冲并消散 |

### 如何试玩

解压整个 ZIP，双击 SeventhOutpost.exe，保持同名 PCK 在同一目录。

### 第一章地图试玩
选择「第一章 地图试玩」。左键选择我方单位，选择移动，再点击目的格。靠近敌人后选择攻击或待机，右键取消选择。滚轮缩放。战斗结束后回到棋盘并保留血量变化。重新布阵会重置局面，Esc 返回菜单。

当前为自由测试地图，未开放完整战役、敌军回合 AI 和存档。

### 战斗演示
点选单场或连续播放。五场依次展示剑士近战、游侠射击、多人寻敌、弓兵对骑兵和骑士落马。使用预设数值和固定随机种子，游戏实时演算。Esc 返回，F11 切换全屏。

This playable prototype includes an interactive tactical map and five real-time battle showcases. Extract the archive and run SeventhOutpost.exe. Chinese UI.

此仓库仅用于试玩展示，不包含开发工程及其版本历史。
