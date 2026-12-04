---
name: image-reverse-prompt
description: 图片反推提示词：上传一张喜欢的图片，让视觉模型写出描述它的提示词（主体、场景、构图、光线、色彩、情绪），复制到生图工具里生成同风格的新图。适合看到好图想复现风格、又不知道怎么写提示词时用。
---

# 图片反推提示词

你看到一张喜欢的图，想做出同风格的，但写不出描述它的词——这就是反推提示词要解决的事：把图喂给视觉模型，让它替你写出提示词，你复制到生图工具里就能生成同风格的新图。

## 什么时候用

- 看到一张好图（壁纸、海报、产品照、头像），想复现它的风格或构图。
- 写提示词总觉得词不达意，出来的图和想要的差很远。
- 做壁纸、做封面、做产品图之前，先从参考图里把提示词结构拆出来。

## 方法（已核实，来源：nano-banana.love 的 Image to Prompt 工具 + Google 官方 Nano Banana 提示词教程）

### 用现成工具反推

1. 打开一个图片反推工具，比如 nano-banana.love 的 Image to Prompt（跑在 Moondream 3 视觉模型上，每张图 1 个 credit，新账号注册送 2 个免费 credit）。
2. 上传图片（一张照片、AI 图、插画、截图都行）。
3. 选长度：Long（每个细节都写，提示词最好）、Normal（一段短文）、Short（一行，可当 caption 或 alt 文本）。
4. 拿到提示词：它会写出主体、姿势、场景、机位角度、光线、配色、情绪、媒介，全部是平实句子，Nano Banana、GPT Image、Seedream、Midjourney 都能直接读。
5. 复制到你的生图工具里生成；只想复用主体时，先把背景去掉。

也可以直接问豆包或 Nano Banana Pro：“反推这张图的提示词”，让它输出结构化描述。

### 反推提示词要包含什么

一份好用的反推提示词必须有这几块（工具输出一般都自带）：

- 主体：是什么、穿什么、什么表情、什么动作
- 场景：背景是什么、在哪里
- 构图：机位角度、主体位置、留白
- 光线：光源方向、色温、氛围
- 色彩：主色调、配色
- 情绪/风格：整体感觉、媒介（照片、插画、油画等）

### Google 官方六大提示词模板（反推之后照着改）

Google 官方教程的核心秘诀是：**叙事 > 堆词**。Nano Banana 擅长读故事，不是堆关键字。堆关键词（`猫，赛博朋克，4K，酷`）画出来很假；改成叙事句（`在紫霾缭绕的赛博朋克小巷，一只装着机械义肢的黑猫蹲在反光路牌上，霓虹招牌映出蓝紫色光晕`）效果好得多。

六大模板（把括号换成你的内容，直接抄过去用）：

1. **逼真摄影**：`A photorealistic [shot type] of [subject], [action/expression], set in [environment]. The scene is illuminated by [lighting], creating a [mood] atmosphere. Captured with a [camera/lens], emphasizing [details]. [Aspect ratio].`
2. **风格贴纸**：`A [style] sticker of a [subject], featuring [key characteristics] and a [color palette]. The design has [line style] and [shading style]. Background white.`（加白色背景后期抠图省事；要透明 PNG 就改成 `Background transparent`。）
3. **文字精准**：`Create a [image type] for [brand] with the text "[Text]" in a [font style]. Design is [style], with a [color scheme].`（字体要写进去，不然出来的文字是诡异手写体。）
4. **商业产品照**：`A high-resolution, studio-lit product photograph of a [product] on a [surface]. Lighting: [setup] to [purpose]. Camera angle: [angle] showcasing [feature]. Ultra-realistic, sharp focus on [detail]. [Aspect ratio].`（机位角度要明确写，不然模型默认俯视 30°，电商主图容易“塌腰”。）
5. **极简留白**：`A minimalist composition featuring a single [subject] positioned in the [corner]. Background: vast [color] canvas, creating negative space. Soft subtle lighting. [Aspect ratio].`
6. **漫画分格**：`A single comic book panel in a [art style]. Foreground: [character + action]. Background: [setting]. Caption: "[text]".`

### 提示词库（想直接抄现成的）

GitHub 上有个 10,000+ 条的 Nano Banana Pro 提示词库：`YouMind-OpenLab/awesome-nano-banana-pro-prompts`，按用途（头像、社媒、信息图、缩略图、漫画、产品营销、电商主图等）和风格（摄影、电影感、动漫、插画、素描、水彩等）分类，每条带示例图。反推之后不知道怎么改，先去库里找同类抄结构。

## 注意事项

- **没有生图工具能靠文字把一张图 1:1 复刻出来**，详细的提示词只能做到接近——同一个主体、差不多的样子和情绪；想改哪里就在提示词里改那一句。
- 反推是学风格和结构，不是照搬别人的图商用：拿来参考可以，直接拿别人的图或反推结果去卖钱不行；生成自己的图之前，先改主体、换元素。
- Nano Banana Pro 就是 Google 的 Gemini 3 Pro Image 模型；nanobananapro.cloud 这类第三方平台不是 Google 官网，计费和 Google 是分开的，别混了。
- 工具反推不识别图片里的人是谁，只描述看得见的头发、衣服、表情；用之前先检查一遍提示词，别把不该写的东西带进去。
