# FFmpeg 视频转码导出

## 来源

- 推文：Jonny @Jonnyhlkw，2026-11-26 12:00，https://x.com/Jonnyhlkw/status/2125801726603407484（20 个动效开源工具合集第 20 条）
- 仓库：https://github.com/FFmpeg/FFmpeg（这是 git.ffmpeg.org 的官方镜像）
- 仓库核实（2026-11-28）：68,308 stars；许可证：大部分文件 LGPL v2.1+，个别文件 GPL/MIT/BSD，合起来按 LGPL v2.1+ 走；官网 https://ffmpeg.org/

## 这是什么

- 全能音视频处理命令行工具：转格式、转码、裁剪、拼接、压缩、抽帧、压字幕、转 GIF/MP4/WebM，几乎所有视频活最后都要过它一手
- 对老大的用处：变装视频、宣传片、剪辑单子的成片，最后导出、压制、转码、裁成小红书/抖音/X 各平台要的尺寸和格式都靠它；姿势图库出图后拼视频、Remotion 渲染完再压一遍、字幕烧录进视频，都是它的活

## 先说清的实话

- 这是命令行工具，不是图形软件、不是 skill：没有界面，要在命令行敲命令；Muse 这个聊天里没有 FFmpeg 直连，跑起来要装在老大自己的 Windows 电脑上
- 帖子说的“扔给 Muse 就能装”不成立：GitHub 仓库只是源码镜像，Windows 上要去 ffmpeg.org 下编译好的发行包，或用 winget/choco 装，别从仓库 clone 下来自己编译
- 压制参数很多，调错了会糊、会没声音、会变大：先拿小样试参数，确认了再压成片；不要直接在唯一一份成片上试
- 基础转码不用 GPU；要用显卡加速（NVENC）得装对应驱动，老大 RTX 3060 支持，但命令要另外加参数

## 安装（装在老大 Windows 电脑上）

- 官网发行包：https://ffmpeg.org/download.html → Windows builds，解压后把 `bin` 目录加进系统 PATH
- 或包管理器：`winget install FFmpeg` 或 `choco install ffmpeg`
- 验证：命令行跑 `ffmpeg -version`，能出版本号就是装好了
- 云端 VM 不替老大装重型工具、也不替老大跑压制

## 怎么用

- 看视频信息：`ffmpeg -i 输入.mp4`（先看编码、分辨率、时长、帧率再动手）
- 转格式无损换容器：`ffmpeg -i 输入.mp4 -c copy 输出.mov`
- 压成小红书/抖音常用的 H.264 + AAC：`ffmpeg -i 输入.mp4 -c:v libx264 -crf 23 -preset medium -c:a aac 输出.mp4`（crf 越小越清晰越大，18–23 是常用区间）
- 裁成竖屏 9:16：`ffmpeg -i 输入.mp4 -vf "crop=1080:1920" -c:a copy 输出.mp4`（先确认原片够宽再裁，别硬裁）
- 抽一帧当封面：`ffmpeg -ss 00:00:03 -i 输入.mp4 -vframes 1 封面.jpg`
- 截一段：`ffmpeg -ss 00:00:02 -t 10 -i 输入.mp4 -c copy 片段.mp4`
- 烧字幕进视频：`ffmpeg -i 输入.mp4 -vf subtitles=字幕.srt 输出.mp4`（字幕文件要和视频放一起，中文路径容易出错，先放英文路径试）
- 拼多个片段：先写个 `list.txt`（每行 `file '片段1.mp4'`），再跑 `ffmpeg -f concat -safe 0 -i list.txt -c copy 合成.mp4`
- 压 GIF（小红书不动图少用，X 帖子配图偶尔用）：`ffmpeg -i 输入.mp4 -vf "fps=10,scale=480:-1:flags=lanczos" 输出.gif`

## 红线

- 动手前先备份原片；压制、裁剪、拼接都在副本上做，别覆盖唯一成片
- 给客户交片前先自己全片看一遍：声音、字幕、画面有没有错位，FFmpeg 不会替你检查内容
- 许可证：LGPL 口径下自己用、给客户交片都没问题；不要把 FFmpeg 改了名字当自己的软件卖

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
