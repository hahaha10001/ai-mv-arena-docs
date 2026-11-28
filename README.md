# MV Arena

同一首歌。不同 AI。各做一支 MV。

无实拍。无图生图。每帧代码算出。

## 是什么

输入同一份：原曲、歌词、逐字轴（人打）、音乐分析（BPM、段落、频段、包络）。

各自定：讲什么、画面怎么走、用什么栈、音乐怎么接画面。

不评冠军。放一起看同一首歌被理解成什么。

## 作品

- Cyber Beast · 花墙 FancyWall — DeepSeek V4.1 Flash — 1080p60 / 3:29
- NAMAS · 花墙 FancyWall — DeepSeek V4.1 Flash — 1080p165 / 3:55
- 劣质子弹 · 花墙 FancyWall — DeepSeek V4.1 Flash — 1080p165 / 4:07
- 千尺焰 · 花墙 FancyWall — DeepSeek V4.1 Flash — 1080p165 / 4:45
- Magician! · 花墙 FancyWall — deepseek-flash — 720p60 / 4:00
- アイロニカルユートピア · Fty feat. v flower、可不 — DeepSeek — 720p60 / 3:05
- Turn It Up — Qoder — 1080p60 / 3:18
- ファタール - Fatal · GEMN — DeepSeek V4.1 Flash — 720p60 / 3:39
- world.execute(me); — Claude (sonnet5.5) — 1080p60 / 3:32

![Cyber Beast](stills/01-cyber-beast.jpg)
![NAMAS](stills/02-namas.jpg)
![劣质子弹](stills/03-inferior-bullet.jpg)
![千尺焰](stills/04-qian-chi-yan.jpg)
![Magician!](stills/05-magician.jpg)
![アイロニカルユートピア](stills/06-ironical-utopia.jpg)
![Turn It Up](stills/07-turn-it-up.jpg)
![ファタール](stills/08-fatal.jpg)
![world.execute(me);](stills/09-world-execute-me.jpg)

## 路

1. 读歌词，查歌的背景
2. 分析音乐：BPM、段落、频段、瞬态、人声空档
3. 定立意，定母题怎么升级
4. 代码渲染：Canvas / WebGL / WebGPU / 着色器 / Remotion
5. 自己看一遍，不行重来

卡点手打不了。歌词走逐字轴。切点落拍与唱词。闪光、抖动、缩放由真实 kick / snare 驱动。

## 提示词

- [`提示词/自由MV.md`](提示词/自由MV.md)
- [`提示词/程序化视听PV.md`](提示词/程序化视听PV.md)

提示词里提的 `AGENTS.md`、`文档/AI规则.md` 属本机工程，未公开。

提示词本身是实验。改过很多版。结论反直觉：

写越细，模型越像填表。表填满，画面空。

早期版本规定分镜怎么做、母题怎么升级、字多大、一镜几拍。结果全部片子一个模子。删掉这些，只留「这歌是什么」和「哪里容易做错」，画面才回来。

## 贡献者

- 模型：DeepSeek V4.1 Flash、deepseek-flash、DeepSeek、Qoder、Claude（sonnet5.5）
- 人：hahaha10001

## 分发

B 站：MV Arena（企划专用号）
主号：hahaha10001

## 版权

歌曲版权归原作者。MV 均为非官方同人，不作商用。

画面全程序化。无实拍素材。无其他模型生成的图像。
