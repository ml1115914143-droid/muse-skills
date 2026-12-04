---
name: muse-mv-react-svg
description: 用 Muse 做动效 MV 视频：给一首歌，让 Muse 用 React+SVG 把画面和音效写成代码，逐帧渲染再合成 MP4，全程不用视频模型。适合想 0 元做一支跟 BGM 同长度的动效 MV 时用。
---

# 用 Muse 做动效 MV 视频

这条路不走 Muse 的视频生成器（那个一次只出约 5 秒片段、还没有音轨），而是让 Muse 把 MV 写成代码：画面用 React+SVG 画，音乐和音效用代码合成，再用无头浏览器逐帧播放、ffmpeg 合成 MP4。每一帧都是时间的函数，循环能完美首尾相接，声音能精确对准某一帧，文字也不会拼错。

## 什么时候用

- 想给一首歌做一支跟 BGM 一样长度的动效 MV，不想花钱、不想等视频模型抽卡。
- 想要风格统一的动效片（比如层叠剪纸风），画面和节奏全由代码控制。
- 做产品展示片、讲解片、作品集动效片。

## 入口提示词（抖音视频原话）

把歌发给 Muse，附上这句：

> 为这首歌，做一个跟 BGM 一样长度的动效 MV

再补上风格要求，例如视频里用的：

> 风格：层叠剪纸（layered paper-cut），画面和音效都用代码生成，切成 9 个镜头，每个镜头对应一段歌词/旋律。

## 做法（已核实，来源：crewmark.ai 的 Opus 动效视频拆解 + 抖音视频方法）

1. **给 Muse 歌和要求**：上传音频文件，告诉它 BGM 长度、风格（层叠剪纸）、镜头数（视频里切了 9 个镜头）。让它先出分镜：每个镜头对应哪段歌词、画面元素、动效节奏。
2. **Muse 写代码**：画面写成 React+SVG（或纯 HTML+SVG+JS、Remotion 项目），音乐和音效用代码合成（不用现成音频文件、不采样）。文字直接写进代码里，所以产品名、歌词不会拼错。
3. **逐帧渲染**：用无头浏览器（Playwright）逐帧播放页面，把每一帧画面抓出来，再交给 ffmpeg 合成视频。参考流程：
   - Deedy Das 的发布片只用了 JavaScript、Playwright 和 ffmpeg，API 费用约 2 美元。
   - 音乐对准节拍：每个转场都落在鼓点上；循环片段保证首尾相接。
4. **看片、提意见、迭代**：第一版节奏太快或音乐弱，直接告诉 Muse 哪里不好（比如“放慢节奏”“换一段免版税风格的旋律”“画面比例改成 9:16”），让它改代码重渲染。

## 常用提示词（已核实，X 上流传的版本）

英文版：

> make a dynamic 15-second motion graphics video that shows what an incredible motion designer you are, like it's your showreel for a résumé. go all out. compose the soundtrack yourself, fully synthesized in code. no samples, no audio files, no VST instruments. every cut and transition must land on the beat. 1920x1080, 60fps. render the final video with the music mixed in as an MP4 and tell me where it's saved.

中文版：

> 做一段 15 秒的动效视频，展示你是个多么厉害的动效设计师，就像简历用的作品集，全力以赴。

后面常加的补充：你的产品或网址（让它先访问页面了解产品再写内容）、参照对象（“苹果风格”“高级开发者工具发布片”）、情绪（“迷幻、催眠”）、限制（“别在角落加边框和小字，那是 AI 视频的典型破绽”）。

## 注意事项

- **这条路和 Muse 视频生成器是两回事**：视频生成器出的是 AI 生成的画面片段；这条路出的是代码画出来的动效，风格更可控、文字更准确，但画面是扁平/矢量风，不是实拍感。
- 复杂 3D 场景（比如精细的鹈鹕骑自行车）成本会上去，有人用 Blender+自写渲染器做过，但那是重活；日常 MV 用 React+SVG 就够了。
- 渲染要装 Playwright 和 ffmpeg，第一次跑先确认环境里有这两个。
- 音乐是代码合成的，别指望它复刻原曲旋律——它是按节拍新写的配乐；要原曲 BGM 的话，成片后再把原音频混进去。
