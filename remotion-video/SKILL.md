# Remotion 代码做视频

## 来源

- 推文：Jonny @Jonnyhlkw，2026-11-26 12:00，https://x.com/Jonnyhlkw/status/2125801726603407484（20 个动效开源工具合集第 03、14 条）
- 官方技能库：https://github.com/remotion-dev/skills（Agent Skills）
- 技能库核实（2026-11-28）：8,209 stars；包含 `/remotion-best-practices`（总纲，不确定用哪个就用它）、`/remotion-create`（新建项目/合成）、`/remotion-markup`（写 Remotion React 代码的最佳实践）、`/remotion-studio`（开 Studio 预览）、`/remotion-render`（渲染视频/静帧、导出 OpenTimelineIO 时间线）
- 引擎仓库：https://github.com/remotion-dev/remotion
- 引擎核实（2026-11-28）：约 76k stars、6.5k forks；许可证是 NOASSERTION，不是标准开源协议；免费只到 3 人小团队，再大要付费；文档 https://www.remotion.dev/docs

## 这是什么

- Remotion 是用 React + TypeScript 写代码来做视频的框架：视频内容就是 React 代码，改一行代码、重新渲染就出一版新视频，时间、字幕、转场、音画同步都在代码里定
- 官方 Agent Skills 是教 AI agent 正确写 Remotion 项目的规范：建项目、写合成、排版、动画、字体、音频、渲染
- 对老大的用处：卡片转盘宣传片（15 秒一张张翻卡片）最适合用它做——卡片、文字、节奏全写进代码，换一批测试题就能批量再出一版；小红书测试题的结果展示视频、固定主角的 AI 图做成口播/图文视频，也能用它拼；以后想批量出视频，它比剪辑软件改起来快

## 先说清的实话

- 这是真 skill + 真引擎，不是“扔给 Muse 就能装”：Muse 这个聊天里没有 Remotion 的直连；真正跑起来要装在老大自己的 Windows 电脑上（Node.js + `npx create-video@latest`），云端 VM 只能读文档、不能替老大出成片
- 要会一点 React/TypeScript 才能用好：不会写代码也能让我按模板改，但每换一种版式都要改代码，不是点两下鼠标的事
- 许可证要当心：仓库页面许可证栏是 NOASSERTION，不是 MIT；官方说法是 3 人以内小团队免费，超过要付费。老大现在一个人用是免费口径，但接单子给客户做、团队扩大之前要先去官网核对当时的收费口径，别默认永远免费
- 渲染要花时间：本地渲染靠电脑性能，老大那台 i9-12900H + RTX 3060 够用，但 4K 或长视频渲染不会秒出
- 帖子把第 03 条（技能库）和第 14 条（引擎）分开列了，其实是一套东西：技能库是用法规范，引擎是干活的本体，两个都要有才跑得起来

## 安装（装在老大 Windows 电脑上）

- 先装 Node.js（官网 nodejs.org，LTS 版）
- 新建项目：`npx create-video@latest`，建的时候选加 skills；或建好后在项目里跑 `npx remotion skills add`
- 已有项目没装 Remotion 时：`npx skills add remotion-dev/skills` 或 `gh skill install remotion-dev/skills`
- 不想被问就全装：`npx create-video@latest --skills`
- Studio 预览：`npx remotion studio`，边改边看

## 怎么用

- 新视频先定结构再写代码：时长、分辨率（横 1920×1080 或竖 9:16 要先定，Remotion 横竖都能做）、每秒讲什么、字幕放哪
- 卡片转盘宣传片：一个合成里放多张卡片，用时间轴定每张卡片出现、停留、翻走的时间点，配上 motion-design-skill 里的缓动表
- 批量出同款视频：把标题、价格、测试题名抽成参数，换参数重新渲染，不用每个视频重做一遍
- 渲染：`npx remotion render` 出 MP4；要静帧封面用 render 的 still 模式
- 字幕：先拿 WhisperX 出带时间戳的字幕，再按 Remotion 的字幕写法放进合成里

## 红线

- 只在老大自己电脑上装和渲染；云端 VM 不替老大跑渲染出片
- 付费口径变化要先核对：3 人以上团队、商用大批量出片之前，先去 remotion.dev 看当时的 license/pricing
- 渲染出来的视频里，固定主角仍按 18–19 岁成年人口径，不做未成年人形象；X 上不发变装内容这条不变
- 不要把 Remotion 当剪辑软件用：精细到帧的手工剪辑还是剪映/Premiere 快，Remotion 赢在批量和可复用

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
