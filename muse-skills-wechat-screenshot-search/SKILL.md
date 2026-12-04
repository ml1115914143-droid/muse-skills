# 微信聊天记录找东西

## 来源

- 推文：jackluos @jackluos3lpo，2026-11-23，https://x.com/jackluos3lpo/status/2124712341002498152
- 仓库：https://github.com/jasonbitsmith/muse-skills
- 仓库条目：141 微信聊天记录找东西，靠截图别靠翻，2026-11-28 核对过原文
- 仓库原意：微信里谈好的价格、地址、时间翻不到，把关键对话截长图发给 Muse，它把价格、时间、地址抠出来存好，以后问它就行

## 这是什么

- 靠截图找微信聊天记录的 skill，不是直连微信的 skill
- 适用场景是视频剪辑兼职、Boss 直聘、客户谈价、约时间地点这些已经在微信里谈好的事
- 每次只处理老大发来的截图，不主动翻聊天记录，也翻不了

## 实话

- Muse 没有微信连接器，直连不了微信聊天记录，只能读老大发来的截图
- 截图看不清、时间或金额有歧义时直接说看不清，不要猜一个答案填上去
- 涉及别人的截图先提醒老大打码，密码和验证码不要发，也不要存在这里

## 使用方法

- 老大发聊天截图后，先读图，把谈好的价格、时间、地址、对方是谁、事情进展抠出来，用一句话复述给老大核对
- 核对无误再存，长期要记住的事记进 `~/MEMORY.md`，只记老大确认过的事实，不要把截图原文整段抄进去
- 以后老大问这个客户聊到哪了，按存好的记录回他，没有存过的就直说没存过，不要自己编
- 要长期存的聊天，提醒老大自己先在微信里导出备份，这里只存结论，不替微信做备份

## 触发说法

- 这张聊天截图帮我把谈好的价格和时间抠出来存好
- 以后我问这个客户聊到哪，你按存好的记录回我
- 这张图里约的时间和地点是什么

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
