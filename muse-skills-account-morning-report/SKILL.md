# 账号数据早报

## 来源

- 推文：jackluos @jackluos3lpo，2026-11-23，https://x.com/jackluos3lpo/status/2124712341002498152
- 仓库：https://github.com/jasonbitsmith/muse-skills
- 仓库条目：099 账号数据早报，2026-11-28 核对过原文
- 仓库原意：每天早上把昨天的播放、互动、涨粉汇总成三行，哪条跑得好、为什么顺手写一句

## 这是什么

- 给老大做账号用的数据早报 skill，不是自动拉后台数据的 skill
- 覆盖小红书测试题账号（初二月）和 X 账号（蓝梦 @ml1115914143），以老大在手机 App 里看到的数字为准

## 先确认的三件事

- 数据来源：老大发来的截图或报的数字，小红书和 X 都没有直连接口，不要假装自己登后台拉到了
- 时间口径：汇总的是昨天的数据，今天的还没跑完不要提前下结论
- 没有变化就不发：数据没变化就不用报，有爆的立刻告诉老大

## 汇总的方法

- 每次只报三行：总览（浏览/互动/涨粉）、最好的一条、最差的一条
- 最好和最差各写一句原因猜测，必须标明是猜测，不要把猜测写成数据
- 对照上一次的数，涨跌说清楚，不要只报绝对值
- 小红书重点看浏览、点赞、收藏、评论和出单；X 重点看浏览、回复和转推，回复权重高于点赞
- 数字以老大报的为准，没有核实到的数据不要编，缺哪项就写缺哪项

## 实话

- 这条仓库原文没有代码和接口，只是一段提示词做法，这里把它落成了可执行的汇总流程
- Muse 看不到小红书和 X 的后台，老大不发截图或数字就没法报
- 小红书重启计划和 X 每日发帖在 2026-11-28 都处于暂停状态，没有老大明确说继续，不要擅自排期和发帖

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
