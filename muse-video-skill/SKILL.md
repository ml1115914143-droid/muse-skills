# Muse 视频前期策划引擎（虚拟剧组，精简版）

## 来源

- X 帖子：Zichao @fzc8848848，2026-11-22，https://x.com/fzc8848848/status/2124381369669152827
- 仓库：https://github.com/LuoJiangYong/muse-video-skill（250 星、MIT、2026-11-30 更新）
- 核实（2026-11-30，只读验过 SKILL.md 全文 6036 字节，没跑安装命令、没拷脚本）：SKILL.md 里没有 token、密码、API key、联网上传指令，没有可疑命令。作者 Hermes Agent + 钱多多，版本 0.36.7。
- **这是精简版，不是全量安装。** 原仓库共 310 个文件、约 38MB，大头是图片、GIF、示例成片和预览帧，CONSTITUTION.md 一个文件就有 27KB，references/cases、scripts/build_index.py、export_html.py、export_xlsx.py 都没逐个验过，所以这次只装了 SKILL.md 的核心流程，没拷脚本、没拷案例库、没拷图片。用的时候按下面流程走，导出、案例匹配要去原仓库现查。

## 这是什么

一个 AI 视频前期策划引擎，产出 Creative Package（剧本 + 分镜 + 美术 + 提示词），由老大导入下游工具制作。定位是策划，不是生成。

6 个专业角色协作：导演、编剧、摄影、美术、特效、声音。38 个经典广告电影案例做技法库。

对老大的用处：拍电影感广告、品牌大片、产品演示、科幻短片之前，先把创意、分镜、美术方向定下来，再去生成。跟前两个 skill 的区别：前两个是“怎么写提示词、怎么一镜一镜做出来”，这个是“拍之前先策划好”。

## 先说清的实话

- **不做实际视频渲染，不做 AI 生图 / 生视频。** 要生成视频，走前两个 skill 或 Kling、即梦、Seedance 这些下游工具。
- 38 个案例只记了数量和用法，案例原文没拷进来。用的时候要按案例名去原仓库 references/cases/INDEX.md 里现查，别凭印象编案例。
- 导出 HTML 分镜、Excel 分镜表的那几个脚本（export_html.py、export_xlsx.py、build_index.py）这次没装、没验。老大说“导出剧本 / 分镜表”时，先用文字版分镜表交，别直接跑原仓库脚本。
- 模型编译那步提到 Seedance 2.0、arkcli 命令、成本估算，那是原作者的下游对接，没在这边跑通过。编译前先选模型、给老大看编译预览，确认了再动手。

## 路由：先判断老大要的是什么

- “我做了一个视频，帮我修改 / 加特效 / 加字幕” → 不是这个 skill。已配 HyperFrames 等合成工具就路由过去，否则只给分镜脚本做参考。
- “帮我生成一个视频 / 图片” → 不是这个 skill。已配 ComfyUI / image_gen 就在视觉阶段按需调用，否则用文字描述代替。
- “帮我策划 / 设计 / 构思一个视频” → 激活这个 skill。

有参考视频就先拆解：逐镜头拆成拉片表，老大校准后聚合成技法摘要，写进 Project State，后续角色直接用。下载失败就告警 + 问替代方案，不降级、不猜测。

提到具体案例 / 风格，就去查案例索引；没提就按场景关键词匹配：广告 / 棚拍 / TVC / 品牌片、LOGO / 片头、产品 / 演示 / 开箱、科幻 / Cyberpunk / 未来，没匹配上就用通用流程。

复杂度：1 到 2 个场景、无角色、老大催快 → 走 fast-track；多场景、有角色、要深度策划 → 走 default。

## Default 完整管线（8 个阶段）

1. **需求沟通**（导演）：确认比例、用途、场景、约束。
2. **内容梳理**（编剧 + 导演）：故事、场景、叙事结构。
3. **视觉开发**（美术 + 导演）：色调、风格、场景搭建、人物设定。情绪标签要映射成 visual_cause 字段，别只写“很悲伤”这种主观词。
4. **风格定样**（条件性）：生图前先选模型，生成场景 moodboard + 角色概念图，老大看图确认后锁定风格方向。不可用就跳过。
5. **脚本**（编剧 → 摄影 → 导演审）：台词、镜头语言、动作、时长。
6. **声音方向**（声音设计）：配乐风格、音效、旁白基调。
7. **分镜**（分镜组装）：6 / 9 宫格分镜，显式问老大要不要生成分镜图。生成产物登记到 file_registry，全链引用，不转述。
8. **组装 + 调优**（导演）：产出 Creative Pack，HTML 分镜确认是唯一最终确认关卡，确认即锁定。之后是模型编译（条件性）：编译前先选模型，把 Creative Package 编译成模型调用指令（六段式 prompt + 多模态引用 + 成本估算），导出编译预览给老大二次确认。

每阶段：角色产出 → 导演审核，通过进下一阶段，修改最多 2 轮，拒绝就重启该阶段。角色文件按需加载，别一次全载入。

## Fast-track 简化管线

合并阶段 2 + 3 + 4，一稿过，跳过导演多轮审核。只适用于简单需求。

## 产出

Creative Package：剧本 + 分镜 + 美术 + 提示词。下游按 references/downstream-integration.md 对接 HyperFrames / ComfyUI / Kling / 火山引擎等，只引导、不执行，工具选择和费用预估先给老大看。

## 红线

- 这是策划 skill，别拿它当生成器用。
- 案例、角色、场景文件没拷进来就别编，查原仓库。
- 导出脚本没验过，别直接跑。
- 产出验证按原仓库 references/meta/verification-checklist.md 的思路走，数字以工具实际输出为准。

## 链接

- 原帖：https://x.com/fzc8848848/status/2124381369669152827
- 仓库：https://github.com/LuoJiangYong/muse-video-skill
- 核心原文：SKILL.md；宪法：CONSTITUTION.md；案例索引：references/cases/INDEX.md

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
