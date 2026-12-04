# AI 动画短片工作流（从想法到 MP4 成片）

## 来源

- X 帖子：Zichao @fzc8848848，2026-11-22，https://x.com/fzc8848848/status/2124381369669152827
- 仓库：https://github.com/sonlovinbot-team/Muse-animated-short-film（217 星、MIT、2026-10-03 建、2026-11-30 更新）
- 核实（2026-11-30，只读验过，没跑安装命令、没拷脚本、没下图片）：SKILL.md 全文 7885 字节、references 8 个文件都读过，里面没有 token、密码、API key、联网上传指令，没有可疑命令。仓库共 43 个文件，另有 examples、docs 图片和一个 .github/scripts/expire_ads.py（给文档站清广告用的，跟做片子无关，这次没装）。
- 注意：原仓库全文是越南语，作者 Đặng Hữu Sơn，示例项目是《The Last Lantern》（8 个场景）。下面是中文翻译版，流程、数字、检查清单都按原文翻的，原文的英文 prompt 模板保留英文。

## 这是什么

一条 2D 动画短片的全流程：从一个粗想法到完整 MP4，人物、剧本、关键帧、视频、旁白、剪辑全走完。专治剧情断层，适合动画短片、IP 故事、连续剧情。

对老大的用处：月亮的 IP 故事、连续剧情的动画短片。跟上一个 skill 的区别：上一个是单条提示词 + 拼长片，这个是先定剧本圣经、再定角色、再一镜一镜做，剧情不断。

## 先说清的实话

- 原文是越南语，中文翻译是我翻的，术语以原文的英文 prompt 为准。老大用的时候，问答和剧本都用中文，生成用的 mega prompt 用英文。
- 原文每段按 10 秒算，场景数 = 时长除以 10 向上取整。老大这边 Muse 视频工具单条约 5 秒、个别 10 秒，以这边实际为准，场景数要按实际单条时长重算，别硬套 10 秒。
- 原文里调生成用的 CLI 路径是 /opt/hatch/bin/media-generation，那是原作者的环境。这边用聊天里的媒体生成工具，别直接跑那条命令。
- 示例《The Last Lantern》是 8 场景、人物 on-model、match-cut 连贯的已验证项目，但那是原作者的项目，不是老大这边的实测。老大这边第一次跑，先拿 2 到 3 个场景试，别直接上 8 场景。

## 怎么用

### 阶段 0：先问 3 个问题（强制，问完再动手）

1. **时长？** 场景数 = 向上取整（想要的时长 / 单条时长）。例如想要 60 秒、单条 10 秒就是 6 个场景；单条 5 秒就是 12 个场景。先跟老大 chốt 场景数，后面全按这个数走。
2. **语言？** 中文 / 英文 / 其他。决定旁白语言、VO_SCRIPT.md 语言、讨论剧本用的语言。
3. **画幅？** 16:9 横屏还是 9:16 竖屏。这是强约束，锁死全部参考图。每个生成 prompt 里原样贴：
   > STRICT ASPECT RATIO LOCK: The final output video MUST be [16:9 landscape | 9:16 vertical]. All reference images — character sheets, context sheets, keyframes, first-frame and last-frame images — MUST share this exact aspect ratio. Reference images are not only style and character guides; they directly condition the output framing and composition. Any reference image with a mismatched aspect ratio MUST be regenerated or cropped to the locked ratio before use. NEVER mix aspect ratios within a single project.
   画幅错了就重做，别留到后面。

### 阶段 1：角色定妆表（锁人物）

给每个主角画一张定妆表：正面、侧面、背面、四分之三面，再加 3 张表情特写（开心、难过、坚定），同一套衣服、同一配色、同一比例，纯色中性背景，没字、没水印。画幅必须跟阶段 0 锁的一致。

英文 prompt 模板：

```
Character reference sheet, [16:9 landscape | 9:16 vertical] orientation, soft 2D Disney/Pixar
animation style, clean rounded shapes, warm cinematic lighting.
STRICT ASPECT RATIO LOCK: the sheet MUST be exactly [16:9 | 9:16]. This sheet
will directly condition video output framing — no other ratio is acceptable.
Character: [年龄、性别、头发、眼睛、每件衣服、准确颜色、配饰、识别特征，越细越好]
Show: front view, side view, back view, 3/4 view, plus 3 expression close-ups
(happy, sad, determined). Same outfit and colors in every view, consistent
proportions. Plain soft neutral background, no text, no watermark.
```

检查：画幅对不对（ffprobe 或看图）、各角度服装颜色统不统一。人物描述先让老大 chốt，定了就别中途改。

### 阶段 2：讨论并 chốt 剧本

先跟老大 chốt logline、人物、世界观，再写 Story Bible（STORY.md）：人物锁（原样抄）、风格锁、连续性规则、每个场景（节拍、首尾帧、旁白、音乐）。场景数就是阶段 0 chốt的数。

### 阶段 3：关键帧

画 K1 到 K(N+1) 个关键帧，画幅跟锁的一致，每个关键帧都先加载角色定妆表做参考。上一场景的最后一帧 = 下一场景的第一帧，这是 match-cut 的规矩。

### 阶段 4：每场景一个 mega prompt

一个场景一个能直接复制粘贴的 mega prompt，结构是：

```
<Style lock>, 16:9.
FIRST FRAME: <第一帧 = 该场景第一关键帧>
MOTION: <动作，按时间顺序一步一步写>
CAMERA: <运镜：push-in、orbit、aerial follow...>
LAST FRAME: match <最后一关键帧>
SOUND: <细节音效：风、脚步、火的噼啪...>
MUSIC: <音乐走向>
VO (warm narrator): "<STORY.md 里的旁白句>"
```

开头贴全局锁：

```
Soft 2D Disney/Pixar animation, clean rounded shapes, warm cinematic lighting,
painterly rich backgrounds, [16:9 landscape 1280x720 | 9:16 vertical 720x1280],
no text, no watermark.
STRICT ASPECT RATIO LOCK: the output MUST be exactly [16:9 | 9:16] — the same
ratio locked in project intake. All attached references already share this
ratio; never introduce a mismatched one.
<Character lock 原样抄 STORY.md 里出场人物的那段>
Keep every character exactly on-model with the attached sheets in all frames.
```

加载参考图的顺序是强制的：1. 该场景人物的定妆表，2. 首帧关键帧，3. 尾帧关键帧，再写 prompt 文字。

真实感铁律：MOTION 里每个小物理动作都要符合现实机制。原文的例子：点带玻璃框的灯，要先打开玻璃门 / 面板、把灯芯放进去碰到灯心、再关上门，不能写“隔着玻璃点火”。风吹灭火，是风撕破纸灯、火在晃动的玻璃罩里摇曳然后熄灭。每个动词都问一句“现实里真是这么发生的吗”，不是就重写。

### 阶段 5：生成视频

每个场景按 mega prompt 生成，加载定妆表 + 首尾帧，验 on-model、连续性、画幅（ffprobe）。一个 clip 试 2 到 3 次还偏，问题在 mega prompt，不在运气，回去改 prompt。

### 阶段 6：做旁白

按阶段 0 定的语言写讲故事式旁白，别全程不停地说，大概占 60% 时长就行。用 TTS 或老大自己录。情绪高潮处可以让画面自己说话，旁白退后。

### 阶段 7：ffmpeg 剪辑成片

1. 先查每个 clip 原声：`ffprobe -v error -show_entries stream=index,codec_type -of csv <clip.mp4>`。有背景音就留着，在旁白下压低，别删了浪费。
2. 全部统一规格再拼：16:9 统一 1280x720、9:16 统一 720x1280，24fps，音频 AAC 48kHz。别先拼再统一，会错或变形。
3. 按场景顺序 concat 拼起来。match-cut 的接缝基本看不见，接缝处帧重复太久就先 trim。
4. 旁白按 timecode 混进去，场景 N（每场景 D 秒）旁白起点 = (N-1) x D + 1 秒。
5. 终验：ffprobe 查宽高、帧率、时长，视频 + 音频流都在，总时长 = 场景数 x 每段时长，从头到尾看一遍再交。

## 交付

- STORY.md（剧本圣经，已跟老大 chốt）
- character_sheets/（每个主角一张定妆表，画幅已锁）
- keyframes/（K1 到 K(N+1)）
- MEGA_PROMPTS.md（每场景一个 mega prompt）
- videos/（每场景视频，已验画幅 + 时长）
- audio/ + VO_SCRIPT.md（旁白 + timecode）
- 完整 MP4：画幅已锁、24fps、有音频、ffprobe 验过，总时长接近阶段 0 要的时长

## 原作者的 10 条血泪教训（先读再动手）

1. 先 chốt 剧本再画，改 1 处剧本细节 = 重做所有相关场景的关键帧 + 视频。
2. 人物描述越细越不偏，“穿蓝衣服的男孩”会出 8 种蓝衣服，要写到每件衣服的名字、颜色、扣子。
3. 定妆表永远排在参考图第一位，顺序倒了人物就开始漂。
4. MOTION 每个动词都要合现实物理，别写诗。
5. match-cut 是免费的，但必须从关键帧阶段就按规矩设计，剪辑救不回来。
6. 一个 clip 别重生成超过 3 次，超过就是 prompt 的问题。
7. 混音前先查原声，别假设 clip 是静音的。
8. 先统一规格再拼，绝不先拼再统一。
9. 旁白是调料不是主菜，80 秒片子约 45 秒旁白就够，留白给画面和音乐。
10. 文件名从第一天就起有意义的名字，别用 uuid。

## 红线

- 阶段 0 没问完时长、语言、画幅，不开始。
- 画幅锁死后，任何参考图画幅不对就重画或裁，别凑合用。
- 人物锁、风格锁每个 prompt 都要有，缺了就重写。
- 数字（场景数、时长、分辨率）以工具实际输出或阶段 0 的计算为准，别猜。

## 链接

- 原帖：https://x.com/fzc8848848/status/2124381369669152827
- 仓库：https://github.com/sonlovinbot-team/Muse-animated-short-film
- 8 个分阶段原文：references/01-character-sheets.md 到 references/08-lessons.md；示例：《The Last Lantern》在 examples/the-last-lantern/

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
