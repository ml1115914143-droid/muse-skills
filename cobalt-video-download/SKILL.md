# Cobalt 公开视频下载

## 来源

- 推文：Jonny @Jonnyhlkw，2026-11-28 18:15，https://x.com/Jonnyhlkw/status/2126621001136161274
- 仓库：https://github.com/imputnet/cobalt
- 官网：https://cobalt.tools
- 仓库核实（2026-11-29，GitHub API + README/文档原文）：47,564 stars、4,286 forks；许可证 AGPL-3.0（帖子配图说的 AGPL-3.0 是对的）；创建于 2022-07-08；主页描述是“best way to save what you love”；monorepo 含 api、web、packages 三部分
- 帖子说法核对：“46K+ Star”是真的（现在 47,564）；“可抓 YouTube、TikTok、X、Ins、B站”是真的，都在支持列表里；“完全开源免会员”是真的，AGPL-3.0、无广告、无追踪、无付费墙；但“一句话自动拉取全网爆款视频”是假的——Cobalt 不会自己发现、搜索爆款，它只能下载你给它的一条具体链接；“丢给 Muse 就能装”也是假的，见下面实话

## 这是什么

- Cobalt 是一个开源的公开媒体下载服务：粘贴一条公开视频链接，它就把视频/音频文件给你，不带水印选项、能选画质和格式
- 架构是两部分：前端网页（web，Svelte 写）+ API 服务（api，Express.js 写），前端只是个贴链接的界面，真正干活的是 API；另外还有一个 GET /tunnel 做文件代理/转码
- 对老大的用处：给变装视频、剪辑接单、起号做参考库——把各平台上爆款的公开视频下到本地，拆解它的钩子、运镜、卡点节奏、字幕排布，学结构不抄内容；剪辑单子客户发来的参考视频，也可以先下到本地再分析；姿势图库出图、Remotion 做视频之前，先拿爆款视频当对标样本

## 先说清的实话

- 这不是 Muse 的 Agent Skill，也不是“丢给 Muse 就能装”：Muse 这个聊天里没有 Cobalt 的直连；Cobalt 是要自己部署的下载服务，不部署就用不了
- Cobalt 不会“自动拉取全网爆款”：它没有搜索、没有推荐、没有爆款榜，你得先在各平台自己刷到爆款、把链接复制过来，它只负责下载那一条
- 没有公开可用的 API：官方明确说了 api.cobalt.tools 用了机器人防护，不许别的项目直接拿去用；想调 API 必须自己部署一个实例，或者找实例主人要权限。不要用网上随便找的陌生 Cobalt 实例传链接——你的链接和下载记录会经过别人的服务器
- 部署要一台能一直开着的机器：推荐 Docker Compose（docker + docker-compose，照官方示例 docker-compose.yml 改自己的 URL，`docker compose up -d`，watchtower 会自动更新）；不用 Docker 也行，api 目录下 Node.js >= 18 + git + pnpm，`pnpm install` 后 `.env` 里只填 `API_URL` 就能跑（`pnpm start`，本地开发用 `http://localhost:9000/`）
- 部署在老大的 Windows 电脑上最省事（Docker Desktop 就能跑）；云端 VM 也可以跑，但这台 VM 出口走代理，下载大文件、走隧道都可能受影响，部署之前要先实测
- 画质上限看原平台给什么：YouTube 支持到 8K/4K/HDR/高帧率，TikTok 支持无水印和原声音频，X 的多媒体帖子可以挑着下，但官方自己说了 X 现在“may not be 100% reliable”
- 官方立场写得很明白：Cobalt 只下免费、公开可得的内容，不是盗版工具；它不缓存任何内容，像个代理一样把文件转给你；出了问题责任在下载的人，不在 Cobalt

## 支持的站点（官方 api/README 原文，2026-11-29）

- 全套支持（视频+音频）：Bilibili、Bluesky、Dailymotion、Instagram、Facebook、Loom、Newgrounds、OK.ru、Pinterest、Reddit、Rutube、Snapchat、Streamable、TikTok、Tumblr、Twitch clips、Twitter/X、Vimeo、VK 视频、YouTube
- 只支持音频：SoundCloud
- 老大最常用的都在里面：B站、抖音对应的 TikTok、X、Instagram、YouTube；微信视频号、小红书、快手不在官方支持列表里，别指望它下这三个
- 细节：TikTok 支持无水印、幻灯片图片去水印、原声音频；YouTube 支持视频/音乐/Shorts、8K、4K、HDR、VR、高帧率、h264/av1/vp9；Instagram 支持 Reels、照片、视频，多图帖子可以挑着下；Facebook 只支持公开可看的视频

## API 用法（部署好自己的实例之后）

- 主接口是 `POST /`，请求头必须带 `Accept: application/json` 和 `Content-Type: application/json`
-  body 里只有 `url` 是必填的，其他都是可选的：`downloadMode`（auto / audio / mute，默认 auto）、`videoQuality`（max / 4320 / 2160 / 1440 / 1080 / 720 / 480 / 360 / 240 / 144，默认 1080）、`audioFormat`（best / mp3 / ogg / wav / opus，默认 mp3）、`audioBitrate`（320 / 256 / 128 / 96 / 64 / 8，默认 128）、`filenameStyle`（classic / pretty / basic / nerdy，默认 basic）、`subtitleLang`（ISO 639-1 语言码）、YouTube 专用的 `youtubeVideoCodec`（h264 / av1 / vp9）、`youtubeVideoContainer`（auto / mp4 / webm / mkv）
- 返回的 `status` 有五种：`tunnel`（Cobalt 代理/转码后给你文件）、`redirect`（直接跳到原站链接）、`picker`（一条帖子有多个媒体，让你挑）、`local-processing`（需要你在本地合并/转码）、`error`（出错，带错误码）
- 实例信息：`GET /` 返回版本、实例 URL、支持的服务列表；文件走 `GET /tunnel`
- 认证（实例主人配了才需要）：`Authorization` 头，Api-Key 或 Bearer JWT（Turnstile 验证通过后发）；自己部署的实例建议配上 Api-Key 再对外，官方文档有专门的“保护实例”教程（Turnstile 或 Api-Key 或两者都用），不要把没保护的实例公开到网上
- 需要登录才能看的公开内容：可以在 docker-compose.yml 同目录放 `cookies.json`（官方有示例格式），但不要把别人的账号 Cookie 贴进去，也不要把自己的 Cookie 发给任何人

## 怎么用（给老大定好的流程）

1. 先在各平台刷到爆款，复制那条视频的链接；一次只下一条，不要批量灌
2. 贴到自己部署的 Cobalt 实例（网页或 API），选好画质（参考用 1080p 就够，`videoQuality: 1080`，`downloadMode: auto`），下到本地参考库
3. 下完先记一笔再分析：原作者是谁、哪个平台、哪天发的、数据怎么样（点赞/评论/转发）、钩子是哪一句、转场和卡点在哪、字幕怎么排的；只记结构和手法，不记原封不动的台词去抄
4. 分析完再动手：变装视频照着它的节奏拍自己的版本；剪辑单子按客户给的参考视频拆出时间线；Remotion 做视频之前先拿爆款的结构当模板
5. 参考库按主题分文件夹存（变装 / 卡点 / 口播 / 产品），文件名用 Cobalt 的 `filenameStyle: pretty`，好找

## 红线

- 只下公开视频：不碰登录、付费、私密、仅好友可见的内容；下不了的就是下不了，不要绕
- 下载的视频只作参考和分析素材：不直接原样搬运、不重发到别的平台、不冒充自己的作品；要借鉴只借鉴结构和节奏，不要整段抄台词、抄画面
- 尊重原作者版权和平台规则：商用之前先确认原视频的授权和平台规定；别人视频里的音乐、人脸、品牌元素不要直接拿来用
- 不要用第三方陌生实例传链接：要自己部署才安全；陌生实例可能记录你的链接、限流、插广告，甚至下到被改过的文件
- 不要在 skill 里、聊天里、任何文件里放邀请码、密码、Cookie、API Key；部署用的 Api-Key 只写在自己机器的 `.env` / docker-compose.yml 里
- 固定主角仍按 18–19 岁成年人口径；X 上不发变装内容这条不变；小红书测试题的离线 HTML 里不要嵌 Cobalt 的链接
- 部署 Cobalt 服务本身要等老大点头：这个 skill 只管“怎么用”，真要部署再单独确认装在哪台机器、公不公开

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
