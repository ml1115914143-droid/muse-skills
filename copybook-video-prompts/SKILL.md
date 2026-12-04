# Copybook 视频提示词（AI 视频三件套）

## 来源

- X 帖子：Patrick 老派 @laopai1990，2026-11-28 21:24，https://x.com/laopai1990/status/2126668461237842254
- 网站：Copybook https://copybook.page/，作者 Vox（@Voxyz_ai），160 条提示词/技能，全部免费、不用登录、一键复制；skill 文本 CC BY 4.0
- 仓库：https://github.com/Heyvhuang/copybook-skills（83 stars，2026-11-14 v1.0.0，含 134 条，网站 160 条）
- 核实（2026-11-29）：160 条里只有 3 条对老大有用，下面 3 条的全文都已点进去逐字核对过；其余 157 条基本是给 Claude Code / Codex 写代码用的（代码库、评审、模型成本、长任务），不用管

## 这是什么

就 3 个能直接用到 AI 视频上的法子，拼起来用：

1. **改写爆款视频提示词**：照抄一条爆款视频提示词的结构，只换主体，时间轴、节奏、运镜都留着
2. **运镜写进提示词**：视频像幻灯片，就是因为提示词里没写运镜；把运镜的名字、秒数、速度写进去
3. **配音先测量再配**：别凭感觉配音乐，先测 BPM 和响度，把转场、字幕出现点对到鼓点上

对老大的用处：变装视频、月亮打工猫 Vlog、X / 抖音的 AI 视频，提示词不知道怎么写、写出来像幻灯片、配音卡不上点的时候，用这 3 条

## 先说清的实话

- Copybook 那 160 条不是条条有用，对老大只有这 3 条有用，别被“1000+”“大神级”这种词唬住；Pro 付费（30 天 $9、一年 $59）没必要买，免费版已经够了
- 第 1 条说的 703 条视频，本身是 Opus 5.5 用代码（Canvas / SVG / Three.js）写出来的 HTML 动画，录屏才变成视频，不是 Sora / Kling / 即梦那种直接生成的视频。但“照抄结构、只换主体”的改写法，对所有视频生成模型都管用，这才是要学的
- 703 条的库在站外，不在 Copybook 站内：https://github.com/yihui-dev/awesome-opus5-5-videos ，分 4 类——369 条动态图形、117 条 3D 场景、116 条讲解动画、101 条游戏互动，一共 703 条；其中 496 条有完整提示词，207 条只有一部分，文件里会标出来。挑的时候只挑完整的那 496 条
- 第 2 条正文只列了 6 种运镜，完整的 24 种在原帖图片里，正文没展开；下面先给正文的 6 种，再补几个最常用的
- 第 3 条默认在 Claude Code 里跑 ffmpeg / librosa，不写代码的人要自己换工具测；测节拍那部分和已有的“视频配乐卡点”skill（librosa）是同一套东西，别重复装

## 怎么用

### 1. 改写爆款视频提示词（最有用）

**一句话：** 先找一条你觉得好的爆款视频提示词，结构一字不改，只把主角/产品换成你的。

**5 步：**

1. 去 703 条库里挑：先看原帖视频，觉得好再拿提示词；只拿 `prompt_partial` 是 false 的完整提示词
2. 从 motion（动态图形）、explainer（讲解动画）、3D、interactive（互动）里挑 5 条最适合你产品的，列出来自己先选一条
3. 选定那条，打开它的提示词文件，把 `Prompt` 下面那段整段复制下来
4. 只替换和产品/主角有关的元素，时间轴、节奏、运镜、镜头结构一个字都别动
5. 输出两样东西：改写后的完整提示词 + 一句话总结（改了什么、保留了什么）

**原文提示词（给 Claude Code 用的，照抄就能用）：**

```
Read data/videos.json in https://github.com/yihui-dev/awesome-opus5-5-videos and use only the entries where prompt_partial is false. First read this project's README to understand the product, then pick the 5 entries from motion, explainer, 3d or interactive that would best introduce it, and list their original post links so I can watch them first. Once I choose, open that entry's prompt file, copy the block under Prompt, swap the subject for my product, keep the original pacing and frame structure, and render it as a single HTML file I can open directly, saved in this project.
```

**不用 Claude Code 时，直接套这个中文套路（给 Sora / Kling / 即梦 / 可灵也一样）：**

```
照抄下面这条爆款提示词的结构，只把主角换成 [你的主角/产品]，
时间轴、每段几秒、运镜、节奏全部保留，一个字都别改：
[粘贴爆款提示词原文]
```

**例子（原文给的对照）：** 原版是 15 秒机器人穿越森林、dolly-in 推近、金色光线，带时间戳的分镜；改写版是 8 秒“代码文件变成立体建筑”，时间戳和运镜原样保留，只换了主体。老大用的时候就是：原版是“猫穿越森林”，改写版就是“月亮穿过办公室”，结构不动。

### 2. 运镜写进提示词（最短、最通用）

**一句话：** 出视频前先问自己一句：这段用哪种运镜最合适？把运镜的名字、几秒、多快写进提示词，别直接点生成。

**格式（每次都这样写）：**

```
运镜名，X 秒，速度 + 方向
例如：dolly in, 3 seconds, slowly toward the person.
中文就是：推进，3 秒，慢慢推向人物
```

**正文列出的 6 种（已核对原文）：**

- dolly zoom（变焦推拉）：人大小不变，背景被拉远或压近，有眩晕感
- rack focus（移焦）：焦点从前景移到背景，或反过来
- FPV drone shot（第一人称无人机）：像无人机一样往前冲
- whip pan（甩镜）：镜头猛地横甩，带模糊切到下一个画面
- match cut（匹配剪辑）：两个镜头靠同样的形状或动作接起来
- J-cut（J 型剪辑）：先听到下一个画面的声音，画面再切过去

**再补几个写视频提示词时最常用的：**

- dolly in（推进）：慢慢推向人物/主体
- dolly out（拉远）：慢慢拉远，露出环境
- orbit 360°（环绕）：绕着主体转一圈
- crane up（升起）/ crane down（下降）：镜头升起来或降下去
- handheld micro-shake（手持微晃）：轻微手持晃动，像手机自拍，不那么“假”

**老大做月亮 Vlog 时直接能用的组合：** 地铁那镜用 handheld micro-shake；下班夕阳伸懒腰用 dolly out 拉远露夕阳；办公室那镜用 dolly in 慢慢推向月亮的脸。

### 3. 配音先测量再配（做后期时用）

**一句话：** 别凭感觉说“这音乐挺有劲”，先测出来 BPM（速度）和响度，再把画面对上去。

**6 步（原文已核对）：**

1. 只用有版权的音乐：你自己给的曲子，或 Mixkit 免费许可的；记下来源和许可，别用代码合成音乐和音效
2. 用 librosa 找鼓点：它有时会锁错，锁到反拍上；办法是把 120Hz 以下的波形和鼓点网格画出来对照放大看几小节，底鼓对不上就把整个网格平移（原文举例：有一次整整偏了 0.22 秒，就是这么发现的）
3. 大动作对鼓点：场景切换、标题出现这些大动作，落在鼓点上；动画能改就改动画，改不了就挪音乐开始的位置
4. 每个剪切和大动作配一个现成音效：移动用 whoosh、出现用 pop、点击用 click、打字用打字声；先用项目里已有的音效库，没有再问你要
5. 音量层次：有人声时人声最响，音乐降下去；音效在音乐上面；整体目标约 -16 LUFS，峰值低于 -4 dBFS，这样转 AAC、手机单声道外放都不会爆；用 ffmpeg 的 ebur128 测导出的 MP4，别测 WAV
6. 验收别靠感觉：用 ffmpeg 从导出的 MP4 里每个提示点前后各抓一帧、画波形对照，然后挑 5 个时间点，戴耳机自己听；别跟 AI 说“听起来不错就行”

**老大电脑上怎么落地（不用 Claude Code 也能做）：** 测 BPM 和鼓点用已有的 librosa（`pip install librosa`，见“视频配乐卡点”skill）；测响度用 ffmpeg 的 loudnorm / ebur128；剪辑软件里按测出来的鼓点时间排时间轴，变装变化点先定在 3–4 秒，再找离它最近的鼓点微调。

**什么时候用哪条：**

- 提示词不知道怎么写 → 用第 1 条，抄爆款结构
- 视频出来像幻灯片、一动不动 → 用第 2 条，加运镜
- 音乐和画面各玩各的、卡不上点 → 用第 3 条，先测再配

## 红线

- 音乐只用标了可商用/免费许可的，别把来路不明的歌用在接单成片里；Mixkit 免费许可的也要记下来源
- 703 条里 207 条是不完整的，别拿半截提示词去生成，生成出来会缺东西
- 别把 Claude Code 专用的部分（比如装 skill、跑子智能体、$50 套餐）硬套到老大不写代码的工作流上，学思路就行
- 配音验收要自己戴耳机听 5 个时间点，别让 AI 自己说“听起来不错”就过了

## 链接

- 第 1 条原文：https://copybook.page/t/remake-an-opus-5-5-video-prompt-for-your-product
- 第 2 条原文：https://copybook.page/t/camera-moves-to-name-in-video-prompts
- 第 3 条原文：https://copybook.page/t/add-sound-to-a-video-by-measuring-not-guessing
- 703 条库：https://github.com/yihui-dev/awesome-opus5-5-videos
- Copybook 首页：https://copybook.page/ ，站内搜 video 的 7 条：https://copybook.page/tips?q=video

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
