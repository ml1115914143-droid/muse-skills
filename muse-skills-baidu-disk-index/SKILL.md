# 百度网盘目录表

## 来源

- 推文：jackluos @jackluos3lpo，2026-11-23，https://x.com/jackluos3lpo/status/2124712341002498152
- 仓库：https://github.com/jasonbitsmith/muse-skills
- 仓库条目：081 百度网盘文件太多，用目录表定位，2026-11-28 核对过原文
- 仓库原意：把分享链接和文件名分批贴给 Muse，汇成一张带分类和备注的目录表，以后报关键词就能定位

## 这是什么

- 给老大管网盘文件用的目录 skill，核心是测试题的百度/夸克网盘发货文件
- 老大分批贴链接和文件名，我汇成一张目录表，之后报文件名就把对应链接发他

## 先确认的三件事

- 百度网盘没有给 Muse 开放接口，我进不了网盘翻文件，转存和下载必须老大本人在网盘里亲手点
- 目录表以老大贴来的链接和文件名为准，没贴来的文件不要编进表里
- 先问按什么分：测试题、样片、素材、备份，还是老大自己定的分类

## 建表的方法

- 分批收链接和文件名，汇成一张表：文件名、分类、备注、链接
- 重复的文件先标出来，问老大留哪个，不要自己删
- 测试题文件按款记：款名、slug、价格 0.99 元、网盘链接、是否已传最新版（比如红楼梦修好的文件要重传一次才生效）
- 以后老大报文件名或关键词，我直接从目录表里找对应链接发他，不用他再翻十几层文件夹
- 目录表有新增就更新，不要另起一张新表，两张表会打架

## 实话

- 这条仓库原文没有代码和接口，只是一段提示词做法，这里把它落成了可执行的建表流程
- Muse 看不到网盘里的真实文件，目录表只对老大贴过的东西负责
- 发货链接是商品的一部分，改了文件要重传网盘、更新目录表，光改本地文件不生效

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
