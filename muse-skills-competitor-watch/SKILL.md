# 对标账号动态监控

## 来源

- 推文：jackluos @jackluos3lpo，2026-11-23，https://x.com/jackluos3lpo/status/2124712341002498152
- 仓库：https://github.com/jasonbitsmith/muse-skills
- 仓库条目：100 对标账号动态监控，2026-11-28 核对过原文
- 仓库原意：每天看一眼对标账号的新内容，有明显跑量的立刻发你，拆解完再决定跟不跟

## 这是什么

- 给老大做账号用的对标监控 skill，不是自动爬账号的 skill
- 对标范围：小红书测试题同行（如元缘缘、白瓷梅子汤这类老大发来过的对标），以及 X 上老大关注的 AI 内容账号

## 先确认的三件事

- 对标名单以老大定的为准，先问盯哪几个，不要自己加一堆
- Muse 没有小红书和 X 的后台监控接口，盯的办法是老大发来链接或截图，我来拆解和记录
- 普通更新不用报，周末汇总一次就行，只有互动明显高于平时才立刻报

## 监控的方法

- 收到对标新内容后先记下来：标题、发布时间、浏览/点赞/收藏/评论数
- 互动明显高于该账号平时水平的，立刻发给老大，附链接和一句为什么跑起来了
- 帮老大拆解可抄的点：选题角度、标题钩子、结果标签、封面做法，拆完再由老大决定跟不跟，不要直接替他决定抄
- 抄结构不抄原文，改成自己的话；测试题要做成 10 题 4 结果，价格口径 0.99 元
- 每周汇总一次：这周谁爆了、爆了什么、老大能不能跟

## 实话

- 这条仓库原文没有代码和接口，只是一段提示词做法，这里把它落成了可执行的监控流程
- Muse 不能自动天天刷对标账号，老大不发链接就盯不了，别把“盯着”说成已经盯上了
- 不碰国家和政治话题，不在 X 上发变装内容

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
