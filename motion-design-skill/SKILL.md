# 动效设计法则

## 来源

- 推文：Jonny @Jonnyhlkw，2026-11-26 12:00，https://x.com/Jonnyhlkw/status/2125801726603407484（20 个动效开源工具合集第 01 条）
- 仓库：https://github.com/lottiefiles/motion-design-skill
- 仓库核实（2026-11-28）：3,802 stars、MIT 开源；这是仓库里真正带 `SKILL.md` 的 Agent Skill，不是只有代码的库
- 官方安装：`npx skills add LottieFiles/motion-design-skill`，支持 Claude Code、Cursor、Codex、GitHub Copilot 等 40+ agent；文档 https://docs.lottiefiles.com/

## 这是什么

- 一套给 AI agent 用的动效设计方法论：迪士尼 12 项动画法则改编到 UI/视频动效、8 步检查清单、动效人格类型、时长与缓动对照表、属性选择指南、常用动效配方、质量检查表
- 仓库结构：`skills/motion-design/SKILL.md`（主说明，不到 500 行）+ `director/`（三大支柱深挖：法则、情绪到动效的映射、编排、叙事结构）+ `patterns/`（入场/退场、成功/失败/加载/悬停反馈、环境动效、多元素编排的现成配方）+ `reference/`（时长缓动速查表、排错）
- 对老大的用处：变装视频、卡片转盘宣传片、测试题结果页、姿势图库空间里的动效，什么时候该快、什么时候该慢、用哪种缓动、几个元素按什么顺序出场，都按这套法则来，不再凭感觉调；做剪辑单子时也能拿它跟客户讲清楚“为什么这样动”

## 先说清的实话

- 这是方法论 skill，不是动效生成器：它教怎么做动效判断，不会替你把视频渲染出来；真正出视频要配合 Remotion、GSAP 或剪辑软件
- 它原本是写给 UI 动效的（按钮、卡片、弹窗、页面转场），法则能平移到视频上，但别指望它直接给你一段变装视频的分镜——分镜还得按老大的固定主角和 10–12 秒结构另外定
- 导出 MP4、GIF、WebM、dotLottie 要另外接 LottieFiles 的 Creator MCP，不是装了这个 skill 就能导出；MCP 那一步要不要接，等老大决定
- 帖子说的“扔给 Muse 就能装”是夸大：这是一个存进库里的使用 skill，Muse 这个聊天里没有它的直连；用的时候是我按里面的法则给你出方案，不是它在后台自动跑

## 安装（装在 agent 的 skills 目录，不是装在聊天里）

- `npx skills add LottieFiles/motion-design-skill`（自动识别已装的 agent）
- 手动：从仓库 `skills/motion-design/` 下取 `SKILL.md` 及配套目录，放到 agent 的 skills 目录
- 不用装 Node 依赖就能读方法论；要实际做 Lottie 动画才需要相关工具

## 怎么用

- 做任何动效前先过 8 步检查清单：这个动要表达什么情绪、主角是谁、时长多少、缓动哪种、先动哪个后动哪个
- 时长和缓动不要凭感觉：查 `reference/` 里的时长缓动表，入场、反馈、转场各有推荐区间
- 多元素一起动时按编排来：主角先动、配角跟上、背景最后，别所有东西同时动
- 给老大做卡片转盘宣传片时：15 秒、卡片一张张翻，用这里的入场 + 编排配方定节奏，再交给 Remotion 或 Guanmo 模板去渲染
- 做完自己先按质量检查表过一遍：有没有多余的动、有没有抢主角的动、有没有让人晕的动

## 红线

- 动效是配角，主角永远是内容和人：变装视频里变化点在 3–4 秒这条不能动，动效不能抢这个节奏
- 不要为了炫技加动效；用户看不懂的动效就是噪音
- 引用迪士尼法则可以，照搬别人成片的动效分镜不行，结构可以学、画面要自己做

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
