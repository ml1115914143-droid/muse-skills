# 小红书攻略去水分

## 来源

- 推文：jackluos @jackluos3lpo，2026-11-23，https://x.com/jackluos3lpo/status/2124712341002498152
- 仓库：https://github.com/jasonbitsmith/muse-skills
- 仓库条目：150 小红书攻略去水分，评论区才是正文，2026-11-28 核对过原文
- 仓库原意：把笔记链接发给 Muse，它把正文卖点和评论区真实反馈分开看，广告话术标出来

## 这是什么

- 给老大在小红书上找选题、找对标、查攻略用的去水分 skill
- 老大发来笔记链接，我把正文卖点和评论区反馈分开，广告标出来，最后给一句结论

## 先确认的三件事

- 登录后才能看的评论得老大截屏补给我，我没法用老大的账号去刷
- 先问这篇是干嘛用的：找选题、找对标，还是真要去、真要买
- 结论只给一句：值得去/值得跟，还是避雷，不要绕圈子

## 去水分的方法

- 正文部分：把卖点列出来，哪些像广告话术标出来，哪些是干货标出来
- 评论区部分：骂得最多的那点单独列出来，好评里重复出现的话也标出来，可能是水军
- 对照老大已有的测试题方向：能不能做成 10 题 4 结果的测试，标题有没有反差钩子，结果标签好不好分享
- 最后给一句结论：值得去/值得跟，还是避雷，并写清理由
- 有用的结论记下来，选题可以进每日选题清单，对标可以进对标监控

## 实话

- 这条仓库原文没有代码和接口，只是一段提示词做法，这里把它落成了可执行的拆解流程
- Muse 看不到登录后才能看的全部评论，老大不补截图就只能看正文和能看到的部分
- 评论区也有水军和带节奏的，分开看不等于全信

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
