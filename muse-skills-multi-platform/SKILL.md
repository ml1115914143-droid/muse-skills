# 自媒体人一稿多平台

## 来源

- 推文：jackluos @jackluos3lpo，2026-11-23，https://x.com/jackluos3lpo/status/2124712341002498152
- 仓库：https://github.com/jasonbitsmith/muse-skills
- 仓库条目：239 自媒体人一稿多平台不用重写三遍，2026-11-28 核对过原文
- 仓库原意：同一条内容发三个平台就要改三版，把原稿丢给 Muse，它按每个平台的习惯改好三版，挑顺眼的发

## 这是什么

- 给老大做账号用的多平台改稿 skill，一篇原稿改成小红书、X、抖音三版，老大挑着发
- 只改稿，不发帖、不排期，每个平台发不发都由老大定

## 先确认的三件事

- 先问原稿是什么、要发哪几个平台，不要默认三个全发
- 小红书重启计划和 X 每日发帖在 2026-11-28 都处于暂停状态，没有老大明确说继续，不要擅自排期和发帖
- 抖音号是个纯刷号（关注 154、粉丝 28、作品 0），改稿可以，发不发、怎么发由老大另外定

## 改稿的方法

- 小红书版：图文口径，标题扎心带钩子，正文反差+悬疑，标签配好；测试题相关按 0.99 元、网盘发货口径写
- X 版：长帖/串帖，不发 3 行短帖；感性、少数据、少 AI 味，第一人称讲故事，有人物、有起伏转折，不用 1. 2. 3. 编号列表；不碰国家和政治话题，不发变装内容
- 抖音版：口语化、短句、开头 3 秒留人，标题和文案按短视频口径改
- 每版标题各写一个，标签按平台习惯配，长短不一样
- 改完先给老大看，选哪版发哪版，不要一次全推出去

## 实话

- 这条仓库原文没有代码和接口，只是一段提示词做法，这里把它落成了可执行的改稿流程
- Muse 没有小红书、X、抖音的直连发帖接口，改稿不等于已发
- 三个平台的受众和规则不一样，同一句话照搬过去效果会打折，必须每版重写

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
