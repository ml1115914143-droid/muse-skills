# WhisperX 自动字幕

## 来源

- 推文：Jonny @Jonnyhlkw，2026-11-26 12:00，https://x.com/Jonnyhlkw/status/2125801726603407484（20 个动效开源工具合集第 19 条）
- 仓库：https://github.com/m-bain/whisperX
- 仓库核实（2026-11-28）：约 26k stars、2.6k forks、BSD-2-Clause 开源；最新稳定版 v3.8.6（2026-05-25）；论文 INTERSPEECH 2023

## 这是什么

- 在 OpenAI Whisper 语音识别之上加了两样东西的转录工具：逐词时间戳（每个词精确到什么时候说的）和说话人区分（谁在说话）；底层用 faster-whisper 做快速转录、wav2vec2 做音素对齐、pyannote-audio 做说话人分离
- 对老大的用处：剪辑接单里口播、vlog、直播切片的字幕，不用一句句手打时间轴；变装视频、测试题推广视频要加字幕时，先拿它出带时间戳的文本，再烧进视频或进 Remotion；中文也支持，传 `--language zh` 就行

## 先说清的实话

- 这是 Python 命令行工具，不是图形软件、不是 Muse 聊天内直连：跑起来要装在老大自己的 Windows 电脑上（Python + `pip install whisperx`），云端 VM 不替老大跑转录
- GPU 强烈推荐：README 写 large-v2 模型 + beam_size=5 要 8GB 以内显存；老大 RTX 3060 是 6GB 显存，跑 large-v2 会紧张，先用 `base` 或 `small` 模型试，大的再说；没 GPU 也能跑 CPU（`--compute_type int8 --device cpu`），但会慢很多
- 要装 CUDA：用 GPU 加速前先装 CUDA Toolkit 12.8（NVIDIA 官网下，Windows 有安装包），跳过这步就只能用 CPU
- 说话人区分那部分有坑：pyannote 的模型放在 Hugging Face 上，要先接受它的使用条款才能下载，模型本身有自己的条款，商用部署前要先读；不要默认“BSD 开源就等于里面所有模型都能随便商用”
- 转录不是 100% 准：人名、品牌词、口音重的地方会错，出完字幕要通读一遍再烧进视频；帖子说的“全自动精准打轴”夸大了，时间戳准、文字仍要校对
- 帖子说的“扔给 Muse 就能装”不成立：这是存进库里的使用 skill，装和跑都在老大电脑上

## 安装（装在老大 Windows 电脑上）

- 先装 Python（3.10+，官网 python.org）和 CUDA Toolkit 12.8（只用 CPU 可跳过）
- `pip install whisperx`
- 要更快对齐（长音频、批量）：`pip install "whisperx[fast]"` 或 `pip install numba`（README 说对齐能快 30–100 倍）
- 说话人区分第一次用会去 Hugging Face 下模型，按提示接受条款；模型下好后离线也能跑

## 怎么用

- 最简单：`whisperx path/to/audio.wav`（出转录 + 逐词时间戳）
- 中文口播：`whisperx 音频.wav --model small --language zh`
- 要更准：`whisperx 音频.wav --model large-v2 --align_model WAV2VEC2_ASR_LARGE_LV60K_960H --batch_size 4`（显存不够就降模型）
- 要区分谁在说：`whisperx 音频.wav --model large-v2 --diarize --highlight_words True`
- 没 GPU：`whisperx 音频.wav --compute_type int8 --device cpu`
- 出来的结果转成 SRT/VTT 字幕文件，再用 FFmpeg 烧进视频，或进 Remotion 做逐词卡拉 OK 式字幕
- 接剪辑单的流程：先拿它出时间戳 → 校对文字 → 再进剪映/Premiere 对画面，别直接拿原始输出交片

## 红线

- 只转录老大自己的视频/客户发来的音频；不要拿它转录别人的私聊、会议录音再外传
- 字幕交片前必须校对一遍人名、数字、品牌词；时间戳准不代表文字全对
- pyannote 模型的条款在商用前先读一遍；不要把下载的模型文件到处传

## Available connectors

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
