# GSAP 网页动画

## 来源

- 推文：Jonny @Jonnyhlkw，2026-11-26 12:00，https://x.com/Jonnyhlkw/status/2125801726603407484（20 个动效开源工具合集第 13 条）
- 仓库：https://github.com/greensock/GSAP
- 仓库核实（2026-11-28）：约 31k stars；README 原话“GSAP is FREE!”——被 Webflow 收购后，全部插件（SplitText、MorphSVG 等原来 Club GSAP 会员专属的）现在全部免费，包括商用；零依赖；官网 https://gsap.com/
- 官方 AI 技能库：https://github.com/greensock/gsap-skills（MIT 开源，约 19k stars，8 个 skill：核心 API、时间轴、ScrollTrigger、插件等）
- 官方技能库安装：`npx skills add https://github.com/greensock/gsap-skills`；库本身安装：`npm install gsap`（公开 npm 包，不用会员、不用 token、不用私有源）

## 这是什么

- GSAP（GreenSock Animation Platform）是网页动画的行业标杆 JS 库：时间轴、缓动、滚动触发、文字逐字出现、SVG 变形、拖拽、惯性，写几行代码就能让页面动起来，而且在各大浏览器表现一致
- 对老大的用处：测试系列空间、姿势图库空间、技能展示空间这些网页里的动效——卡片入场、滚动出现、数字滚动、标题逐字显现，都能用它做得比纯 CSS 顺；以后做产品落地页、推广页也用得上；小红书测试题的 HTML 文件里也可以加轻量动效

## 先说清的实话

- GSAP 免费是真的，但它不是开源许可证：用的是 GreenSock 自己的 Standard "No Charge" 许可证，不是 MIT；免费包括商用，但有一条禁令——不能拿它做一个跟 Webflow 竞争的无代码可视化动画编辑器。老大做自己的页面、做客户的落地页都没问题，这条禁令碰不上，但别把它当 MIT 库随便再分发
- 这是 JS 库，不是 Muse 聊天内直连：要用它得写代码、装进网页项目里（npm 装或 CDN 引用），我可以帮老大在空间里写，但页面里动效出了问题要按代码排错，不是喊一声就好
- 帖子说的“现已彻底免费”是对的（以前部分插件要付费会员，现在全免费），但“扔给 Muse 就能装”不对：这是存进库里的使用 skill，真正的 GSAP 代码要装进项目里
- 别在小红书测试题的离线 HTML 里乱加：测试题要求零境外链接、单文件离线，GSAP 从 CDN 引就破了这条；要用就得把 gsap.min.js 内联进文件，并先确认文件体积和打开速度

## 安装

- 项目里用 npm：`npm install gsap`
- 或直接在网页里引用 CDN 的 gsap.min.js（测试题离线 HTML 不许用 CDN，见上条）
- 官方 AI skill：`npx skills add https://github.com/greensock/gsap-skills`（8 个 skill：gsap-core、时间轴、ScrollTrigger、插件等）

## 怎么用

- 最常用三件套：`gsap.to()`（动到某个状态）、`gsap.from()`（从某个状态动进来）、`gsap.timeline()`（排时间轴，多段动画按顺序播）
- 入场动效：卡片 `gsap.from('.card', {y: 30, opacity: 0, stagger: 0.08, duration: 0.6, ease: 'power3.out'})`，一张接一张出现
- 滚动触发：ScrollTrigger 插件，滚到哪、动到哪，适合长页面、测试题结果页
- 文字逐字出现：SplitText 插件（现在免费了），标题一个字一个字蹦出来
- 时间轴是核心：先把一整段动效写成 timeline，再调每段的开始时间和缓动，别一段段零散写
- 动效时长参考 motion-design-skill 里的时长缓动表，别自己瞎定

## 红线

- 不要用 GSAP 做跟 Webflow 竞争的无代码动画编辑器，这是许可证明文禁止的
- 测试题离线 HTML 里不许用 CDN 引 GSAP；要加动效就内联，且先确认大陆无 VPN 能打开
- 动效别喧宾夺主：测试题页面、姿势图库里，动效是让用户更快找到内容，不是让用户看动画

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
