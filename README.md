# MV Arena

**同一首歌，交给不同的 AI，各做一支 MV。**

不是「AI 生成视频」。这里没有实拍，没有图生图——每一帧都是代码算出来的，最后合成原曲音轨。

---

## 这是什么

每个模型拿到的是**同一份输入**：

- 原曲音频、官方歌词
- 逐字时间轴（人打的，不是机器对齐）
- 音乐分析：BPM、拍、小节、段落边界、频段、能量包络

然后它们各自决定：这首歌在讲什么、画面怎么走、用什么技术栈、怎么把音乐接进画面。

这里不评冠军。把九支片子放在一起，看的是**同一首歌被不同的模型理解成了什么**——这才是这个企划想展示的东西。

## 作品

| 曲目 | 模型 | 规格 |
|---|---|---|
| Cyber Beast · 花墙 FancyWall | DeepSeek V4.1 Flash | 1920×1080 / 60fps / 3:29 |
| NAMAS · 花墙 FancyWall | DeepSeek V4.1 Flash | 1920×1080 / 165fps / 3:55 |
| 劣质子弹 · 花墙 FancyWall | DeepSeek V4.1 Flash | 1920×1080 / 165fps / 4:07 |
| 千尺焰 · 花墙 FancyWall | DeepSeek V4.1 Flash | 1920×1080 / 165fps / 4:45 |
| Magician! · 花墙 FancyWall | deepseek-flash | 1280×720 / 60fps / 4:00 |
| アイロニカルユートピア · Fty feat. v flower、可不 | DeepSeek | 1280×720 / 60fps / 3:05 |
| Turn It Up | Qoder | 1920×1080 / 60fps / 3:18 |
| ファタール - Fatal · GEMN | DeepSeek V4.1 Flash | 1280×720 / 60fps / 3:39 |
| world.execute(me); | sonnet5.5 | 1920×1080 / 60fps / 3:32 |

![Cyber Beast](stills/01-cyber-beast.jpg)
![NAMAS](stills/02-namas.jpg)
![劣质子弹](stills/03-inferior-bullet.jpg)
![千尺焰](stills/04-qian-chi-yan.jpg)
![Magician!](stills/05-magician.jpg)
![アイロニカルユートピア](stills/06-ironical-utopia.jpg)
![Turn It Up](stills/07-turn-it-up.jpg)
![ファタール](stills/08-fatal.jpg)
![world.execute(me);](stills/09-world-execute-me.jpg)

## 一个模型要走完的路

```
原曲 + 歌词 + 逐字轴
        │
        ├─ 读懂歌词，查这首歌的背景与用意
        ├─ 分析音乐：BPM、段落、频段、瞬态、人声空档
        ├─ 定立意：这首歌在讲什么，画面用什么母题升级
        ├─ 用代码渲染：Canvas / WebGL / WebGPU / 着色器 / Remotion
        └─ 自己看一遍成片，不满意重来
```

卡点不是手打的：歌词走逐字时间轴，切点落在拍和唱词上，闪光、抖动、缩放由真实的 kick / snare 瞬态驱动。

## 提示词

两个模型的入口提示词都公开在这里：

- [`提示词/自由MV.md`](提示词/自由MV.md)
- [`提示词/程序化视听PV.md`](提示词/程序化视听PV.md)

提示词里提到的 `AGENTS.md`、`文档/AI规则.md` 属于本机工程的一部分，是入口与赛制，没有一并公开。

这些提示词本身也是实验的一部分。它们改过很多版，最后得出的结论有点反直觉：

> **写得越细，模型越像在填表；表格填满了，画面反而空了。**

早期版本会给出分镜怎么做、母题怎么升级、字多大、一镜几拍——结果所有片子都往同一个模子里长。后来把这些一条条删掉，只留下"这首歌是什么"和"哪里容易做错"，画面才回来。

## 分发

B 站：**MV Arena**（这个企划的专用号）
主号：**hahaha10001**

## 版权

所有歌曲版权归原作者所有。这里的 MV 均为非官方同人创作，不作商用。

画面全部由程序化生成，不含实拍素材、不含其他模型生成的图像。
