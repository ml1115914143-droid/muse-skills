# Guanmo Studio — Card Carousel 视频模板 skill

## 来源
- 推文：Levi 卧云 @Leviwoyun，2026-11-19 11:31，https://x.com/Leviwoyun/status/2123257821190062436
- 原作者：观默 @guanmo_ai（2026-11-18 引用推文）
- 仓库：https://github.com/guanmo-ai/guanmo-studio（MIT 许可，0.1 预览版；2026-11-20 查看时 77 stars、18 forks）
- 在线体验：https://guanmo-ai.github.io/guanmo-studio/

## 这是什么
不是 Codex 商店插件，是开源仓库 Guanmo Studio 里的 Card Carousel（卡片转盘）视频模板 + skill 文件 `templates/card-carousel/SKILL.md`（name: card-carousel）。

效果：一叠卡片展开、旋转，再聚焦一个主角。15 秒、1920×1080、60fps，7–31 张图片/文字卡片，6 张精选卡依次展示、1 张主角卡展开；30 组可选色卡，背景、卡片材质、内容、配乐和音效可独立配置，本地预览、逐帧导出、六段剪辑素材包。全部在本地电脑完成，免费开源，不需要登录，也不调用付费模型。

固定节奏（SKILL.md）：0–2 秒开场展开，2–5 秒卡片轮转，5–6 秒飞转到主角，6–10.2 秒展开内容，10.2–13.5 秒漩涡收牌，13.5–15 秒片尾，14 秒盖章。默认暖棕背景（theme.stage 为 warm、background.particles 为 false），默认配乐为随包 120 BPM 合成曲或本地默认曲 `.local/card-carousel/default-music.wav`。

## 有什么用
给开源仓库、产品、商家做 15 秒宣传片。Levi 的例子是给自己的 GIF-factory 仓库做宣传视频，还可用于服装、模特、产品等场景，学会后可接商家宣传片赚钱。

局限：当前只有这一种横版编排，竖版、其他时长、时间线编辑和多用户服务尚未实现。做竖版短视频（抖音/小红书/X）要另外想办法，不能直接出 9:16。

## 安装方法
前置：Node.js 22+、Python 3.10+、FFmpeg（含 ffprobe）。

```bash
git clone https://github.com/guanmo-ai/guanmo-studio.git
cd guanmo-studio
npm ci
npm run setup
npm run doctor -- --render --probe
```

诊断全部显示“通过”即可开始。Linux 首次安装可加 `npm run setup -- --with-deps`；Windows/Linux 遇显卡/WebGL 问题可用 `STUDIO_GL=software` CPU 渲染；也可走 Docker：`npm run container -- doctor --render --probe`。

注意：安装在要出片的那台电脑上（用户是 Windows，要在用户自己的电脑上装，云端 Linux 装了也出不了给用户用的片）。

## 使用方法
1. 先跑样片：
   ```bash
   npm run update -- studio-demo --final
   ```
   成片在 `renders/studio-demo.mp4`；`--draft` 为 960×540 草稿，加 `--edit-pack` 额外导出六段画面、配乐和音效分轨到 `renders/studio-demo-edit/`。

2. 做自己的视频：复制示例项目，改配置：
   ```bash
   cp -r examples/styled-starter examples/my-project
   ```
   Windows PowerShell：`Copy-Item -Recurse examples/styled-starter examples/my-project`
   改 `examples/my-project/config.json`：`brand.wordmark` / `brand.tagline`（项目名和一句话介绍）、`cards`（7–31 张，每张 title/sub，有图用 `front: "image"` 和 `image`）、`featured` / `hero`（6 张精选卡 + 最后展开的主角卡）、`background.preset`（内置背景 ID）。

3. 依次出片：
   ```bash
   npm run update -- my-project            # 快速关键帧
   npm run update -- my-project --draft     # 15 秒连续草稿
   npm run update -- my-project --final     # 高清成片 renders/my-project.mp4
   ```
   关键帧在 `renders/my-project.proof-checks/`。浏览样式：`npm run studio`、`npm run card-studio`。

4. 让 Codex/Claude Code 做：把 `templates/card-carousel/prompt.md` 的完整制作提示词 + 项目链接/素材交给 Codex 等编程助手，它会按 `templates/card-carousel/SKILL.md` 选内容、改配置、检查关键帧并导出；也可从在线体验或本地网页的模板详情复制完整制作提示词。

## 推文原文（要点）
Levi 原文大意：学会了就拿去给商家做宣传片，赚钱又多一条路子；用上这个 skill，Codex 也能做出高质量视频；给 GIF-factory 仓库做了宣传视频，场景不只仓库宣传，还有服装、模特、产品等。
