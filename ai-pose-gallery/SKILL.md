# AI 姿势图库

## 来源

- 推文：Felix（好运圣体）@Feljoy_ix，2026-11-27 19:03，https://x.com/Feljoy_ix/status/2126270740605603968
- 在线直接用：https://ai-pose-gallery.anhao.app/
- 仓库：https://github.com/anhao/ai-pose-gallery-zh
- 仓库核实（2026-11-28）：9,549 stars、2,438 forks，2026-10-27 创建，仓库约 1.1 GB；许可证未标明标准开源协议（Other），README 有免责声明：仅供个人学习、人体动态研究、合法艺术创作与技术交流，禁止把图库图片打包倒卖，版权归原作者所有

## 这是什么

- 中文 AI 角色三合一参考库：姿势 1,439 组（素体白模 + 深度图各 1,439 张）+ 服装 3,224 套 + 人像 1,499 位，合计 6,162 条，本地高清图 12,022 张
- 全中文搜索、分类筛选，看中哪张直接下载；合成台可以把人像 + 服装 + 姿势拼成一个配方，一键组好提示词
- 白模和深度图一键切换，深度图可以直接接 ControlNet Depth 用
- 还有原生 ComfyUI 插件：把仓库克隆到 `ComfyUI/custom_nodes/ai-pose-gallery-zh`，画布里就有姿势 / 服装 / 人像 / 三合一配方 4 个节点

## 对老大有什么用

- 变装视频和 AI 美女图最缺的就是姿势和分镜：人物动作老僵、分镜想半天想不出来，就来这里先选姿势，再定服装和发型
- 固定主角是 18–19 岁成年人，约 168 cm，短波波头，紫色蕾丝吊带短裙、黑丝、高跟鞋：选姿势和服装时要按这个人设筛，发型先找短发（人像库短发 727 位）
- 每次做图/做视频前先定一个配方：1 个姿势 + 1 套服装 + 1 个人像，三个都定了再动手，不要边做边换
- 姿势分类有全身标准、上半身这些常规项，优先用这些；分镜构图先看 5 种视角（正面/斜前/侧面/背面/俯视），一个镜头换一个视角就有变化感

## 怎么用

- 不用装，先在线用：打开 https://ai-pose-gallery.anhao.app/ ，先选姿势分类，白模和深度图一键切换，加入合成配方就能生图
- 本地跑网页版：Node.js 20+、pnpm，`pnpm install` 后 `pnpm dev`，构建用 `pnpm build`
- ComfyUI 插件：`git clone --depth 1 https://github.com/anhao/ai-pose-gallery-zh.git` 到 `ComfyUI/custom_nodes/`，重启 ComfyUI，右键新建节点 → AI 角色三合一参考图集
- 合成台直连生图支持 Gemini、GPT Image、阿里百炼 Qwen、火山方舟 Doubao 和本地 ComfyUI，生图要另外配各家的 API Key，不是打开就能免费全用

## 红线

- 图库包含部分 18+ 成人向姿势和性感穿搭，系统默认开安全模式（SFW）隐藏：只用 SFW 模式，只选常规姿势和正常服装，不用“双人缠绵”“性感系”“内衣・睡衣”这些分类
- 老大的底线不变：只做全程穿衣的性感造型，可露肩、臂、腿，可用吊带裙和露肩裙；不做裸露和性内容，不用这个图库去生成违规内容
- 不把图库图片打包倒卖，不把别人的图说成自己的；生图提示词可以参考，成品要按固定主角重新调，不要照搬一张人像的脸
- 仓库约 1.1 GB，克隆到老大 Windows 电脑前先确认磁盘够用；云端 VM 不替老大装 ComfyUI

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
