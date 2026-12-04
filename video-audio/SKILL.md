# 视频配乐卡点

## 来源

- 推文：Jonny @Jonnyhlkw，2026-11-26 12:00，https://x.com/Jonnyhlkw/status/2125801726603407484（20 个动效开源工具合集第 17、18 条）
- librosa 仓库：https://github.com/librosa/librosa
- librosa 核实（2026-11-28）：9,223 stars、ISC 开源、Python 音频分析库；安装 `pip install librosa` 或 `conda install -c conda-forge librosa`
- Openverse 仓库：https://github.com/WordPress/openverse（WordPress 旗下的开放许可媒体搜索引擎）
- Openverse 核实（2026-11-28）：845 stars、MIT 开源；API 地址 https://api.openverse.org/v1/，文档 https://api.openverse.org/v1/

## 这是什么

- 两件套拼起来解决“视频配乐”：librosa 是分析音乐的 Python 库，能抓一首歌的节拍点、速度（BPM）、起音点，让画面卡在鼓点上；Openverse 是搜免费音效和音乐的搜索引擎，搜出来的是开放许可（CC 协议/公共领域）的图片和音频
- 对老大的用处：变装视频 10–12 秒、变化点在 3–4 秒，音乐卡点准了才有冲击力；卡片转盘宣传片 15 秒一张张翻，翻卡时间对上鼓点才顺；剪辑接单的口播、vlog、产品片要配乐或音效时，先拿 Openverse 找能商用的，再拿 librosa 对节拍

## 先说清的实话

- 两个都是工具/服务，不是 Muse 聊天内直连：librosa 要装在老大 Windows 电脑上跑 Python；Openverse 是个公开 API，搜的时候直接调接口，不用在我这聊天里装
- Openverse“免 API Key”是真的，但有限额：匿名调用 20 次/分钟、200 次/天，每页最多 20 条结果，匿名翻页最多到 240 条；超了返回 429。注册一个 OAuth2 应用（名字、描述、邮箱就行）能提到 100 次/分钟、10,000 次/天。批量找音乐别用匿名额度硬刷，先注册
- Openverse 的东西不是全都能商用：每条结果都带许可证和署名信息，要用 `license_type=commercial` 过滤出允许商用的，并且按结果里给的 `attribution` 署名；没标可商用的别直接用在接单成片里
- librosa 只管分析，不管出音乐：它告诉你鼓点在哪，不会替你写歌；找歌还得靠 Openverse 或老大自己的曲库
- 帖子把这两条写得像“装上就能卡点起飞”，实际是：先找歌、再分析节拍、再按节拍排画面，三步都要做

## 安装

- librosa（老大 Windows 电脑，Python 环境）：`pip install librosa`，或 `conda install -c conda-forge librosa`
- Openverse：不用安装，调 API 就行；匿名直接用，要高额度就去 https://api.openverse.org/v1/auth_tokens/register/ 注册应用（填名字、描述、邮箱，验证邮箱后换 token）

## 怎么用

- 找音乐/音效（Openverse）：`GET https://api.openverse.org/v1/audio/?q=whoosh&page_size=10`，关键词换成要找的音效（比如 whoosh、pop、upbeat）；要商用就加 `license_type=commercial`；每条结果看 `license` 和 `attribution` 字段
- 找配图也一样：`GET https://api.openverse.org/v1/images/?q=...`
- 抓节拍（librosa，Python）：
  ```python
  import librosa
  y, sr = librosa.load('配乐.mp3')
  tempo, beats = librosa.beat.beat_track(y=y, sr=sr)
  beat_times = librosa.frames_to_time(beats, sr=sr)
  print('BPM:', tempo, '鼓点时间点（秒）:', beat_times)
  ```
- 卡点排画面：把 beat_times 列出来，变装的变化点、卡片翻页点、字幕出现点对到最近的鼓点上；10–12 秒的视频先定变化点在 3–4 秒，再找离它最近的鼓点微调
- 流程建议：Openverse 找 2–3 首候选 → librosa 各算一遍 BPM 和鼓点 → 挑鼓点最齐、最合视频节奏的那首 → 按鼓点排时间轴

## 红线

- 商用成片只用标了可商用许可证的音频，并且按要求署名；来路不明的音乐别用在接单成片里
- 不要拿 Openverse 的匿名额度批量爬：条款禁 scraping，200 次/天烧完就停，批量用先注册
- librosa 分析的是老大自己的配乐文件，别拿它去批量分析别人的整首商用歌曲再分发

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
