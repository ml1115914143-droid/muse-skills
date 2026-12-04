# 安卓健康直接问

## 来源

- 推文：jackluos @jackluos3lpo，2026-11-23，https://x.com/jackluos3lpo/status/2124712341002498152
- 仓库：https://github.com/jasonbitsmith/muse-skills
- 仓库条目：121 安卓健康 Health Connect，2026-11-28 核对过原文
- 注意：仓库 120 条是 Apple 健康，老大用的是安卓手机，这里存的是 121 条安卓版，不是 120 条

## 这是什么

- 直接问安卓手机 Health Connect 同步的健康数据，步数、睡眠、锻炼、心率都能问
- 老大练健身三分化，问睡眠和训练恢复最常用，问法就是一句话，不用打开一堆应用翻
- 只做数据查询和趋势总结，不做诊断，不替医生下结论

## 先检查同步状态

- 先用 `device.describe` 看手机是否在线、健康数据权限是否已给，再跑 `/opt/hatch/bin/health-cli status --provider healthconnect` 看哪些类别已同步、日期范围到哪天
- 权限没给并且手机在线时，跑 `/opt/hatch/bin/health-cli auth connect --provider healthconnect`，按提示在手机上同意同步最近 7 天
- 手机离线时直接说同步不了，不要反复要权限

## 查数据的方法

- 每次查询都要带 `--provider healthconnect` 和 `--start-date YYYY-MM-DD`，结束日期默认是今天
- 看趋势用 `query metrics`，看一晚睡眠或一次训练用 `query sessions --category sleep|workout`，看某时段心率等原始点用 `query samples`
- 查之前先用 `--list-fields` 确认字段名，空结果先怀疑字段名错了，不要直接说没数据
- 睡眠从前一晚开始算，查昨晚睡眠要把开始日期往前推一天

## 读结果的规矩

- 先看 `coverage.complete`，不完整就说这段时间只同步了一部分，不要把缺口当成没运动或没睡觉
- 有缺口时先同步对应日期再查一次，同步用手机的 `health.backfill`，不要反复催
- 覆盖完整但结果为空，才说这段时间没有记录
- 汇报只说数据本身和一周对比，睡眠少于 6 小时、体重一个月涨超 2 公斤这类提醒按老大定的线报，膝盖疼这类不舒服直接提醒去医院，不要自己判断病情

## 触发说法

- 我昨晚睡得怎么样，深睡多久
- 我这周平均每天走多少步
- 我上次锻炼是什么时候，练了什么

## Available connectors

- [Health Connect](/opt/hatch/connectors/google_health_connect/CONNECTOR.md) for reading Android Health Connect steps, sleep, workouts and heart rate.
- [Fitness Tracking](/opt/muse/skills/fitness-tracking/SKILL.md) for reviewing activity, sleep and recovery against goals.
- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
