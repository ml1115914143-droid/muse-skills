# 每日选题清单

## 来源

- 推文：jackluos @jackluos3lpo，2026-11-23，https://x.com/jackluos3lpo/status/2124712341002498152
- 仓库：https://github.com/jasonbitsmith/muse-skills
- 仓库条目：097 每日选题清单，2026-11-28 核对过原文
- 仓库原意：每天早上把热点和账号相关话题筛一遍，发一份短清单，挑一条就能开写

## 这是什么

- 给老大做账号用的每日选题 skill，不是自动发帖 skill
- 老大的账号方向以小红书 AI 测试题为主，X 做 AI 分析和非政治热点，另有视频剪辑和 AI 视频、健身三分化、安徽合肥美食、搞钱副业这些备用方向
- 每次只给 5 个选题，每个选题一句话说清为什么值得发，再加一个可写的角度和钩子，不堆链接

## 先确认的三件事

- 先问今天为哪个账号找选题，小红书测试题还是 X，还是两个都要
- 先确认今天的日期和发稿时间，热点过期就不要再推
- 不碰国家和政治话题，不在 X 上发变装内容

## 找选题的方法

- 用 `browser.search` 查当天热点，用 `social.search` 看各平台在聊什么，两个来源互相印证再列入清单
- 每个选题只保留和老大账号方向相关的，相关度低的直接丢掉，不要凑满 5 条
- 每个选题写清来源和热度依据，猜测就标明是猜测，不要把猜测写成数据
- 选题要带反差和记忆点，标题方向要扎心，测试题选题要留搜索关键词，结果标签要好分享
- 小红书测试题选题优先看能不能做成 10 题 4 结果的测试，价格口径是 0.99 元，单文件离线 HTML，走国内网盘发货

## 交付和后续

- 交付就是一份 5 条清单，老大挑一条再动手写，不要一次写 5 篇
- 老大挑中后，按 social-publishing 的写法起草，先给草稿再发，不要直接发
- 小红书重启计划和 X 每日发帖在 2026-11-28 都处于暂停状态，没有老大明确说继续，不要擅自排期和发帖
- 存稿不足时提醒老大补稿，低于 3 篇就说一声，告诉他还够发几天

## 实话

- 这条仓库原文没有代码和接口，只是一段提示词做法，这里把它落成了可执行的找选题流程
- 热点变化快，早上查到的热度到晚上可能已经变了，清单只对当天有效
- 没有核实到的数据不要编，账号后台数据以老大手机 App 里看到的为准

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
