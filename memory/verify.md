# 完成标准与验证清单（原创千禧年规则怪谈生成项目）

## 1. 结构与数据校验（切片 1）
- 运行 `python3 原创_千禧年规则怪谈/scripts/validate_timeline.py`，退出码为 `0`：
  - `ep01_timeline.json` 为合法 JSON 数组；
  - 所有事件时间戳 `t` 非负且单调非递减；
  - 所有引用的图片路径在 `assets/images/` 下实际存在；
  - 包含冷开场、日常打字（含拼音删改停顿）、网页查证/规则展示、技术排查（CMD `ping`）、视觉异常与高潮硬切死寂全部关键阶段。

## 2. 视觉素材与模拟器冒烟校验（切片 2–3）
- `assets/images/` 下 4 张核心图片均非空、可正常解码，且无穿帮现代元素（智能手机、现代高楼、高清电影级滤镜）。
- 通过本机 `Google Chrome` 无头模式加载 `studio/index.html`，控制台零 `console.error` / 未捕获异常；调用 `window.__seekTo(t)` 抓取 6 个关键时间点截图（冷开场、日常打字拼音框、贴吧乱码规则页、CMD `ping`、双窗证件照对比、红叉弹窗风暴）检查布局完整、无文字截断或破图。

## 3. 音频合成校验（切片 4）
- `ffprobe` 验证 `assets/audio/ep01_audio.wav` 为 `44100 Hz` 立体声 PCM WAV，时长与 `ep01_timeline.json` 声明的总时长误差不超过 `0.1 秒`。
- `ffmpeg -i assets/audio/ep01_audio.wav -af volumedetect -f null -` 验证：
  - 整体 `mean_volume` 处于 `-24 dB` 至 `-35 dB` 区间（保持静默与干脆拟音张力）；
  - 高潮峰值 `max_volume` 处于 `-5 dB` 至 `-0.3 dB` 区间且无严重削波破音；
  - 结尾最后 3–4 秒平均音量低于 `-60 dB`（确认高潮后实现零尾音硬切绝对静默）。

## 4. 最终 MP4 成片验收（切片 5）
- `ffprobe` 验证 `原创_千禧年规则怪谈/output/ep01_final.mp4`：
  - 视频流：`h264`、`yuv420p`、`960×720`（4:3）、`30 fps`；
  - 音频流：`aac`、`44100 Hz`、双声道；
  - 音视频时长差小于 `0.2 秒`，文件可正常播放。
- 使用 `ffmpeg` 从 `output/ep01_final.mp4` 均匀抽取 12 帧拼成 `output/ep01_qa_sheet.jpg`，核对全片起承转合、镜头推拉、乱码侵蚀与弹窗风暴均按剧本正确呈现（视觉检查仅在用户明确要求或用于程序化验收产物时按 `AGENTS.md` 执行；如未执行视觉检查需在交付中如实说明验证范围）。

## 5. Git 与协作文档边界检查
- 确认 `原创_千禧年规则怪谈/` 全部文件仅保留在本地，未被 `git add` 暂存或推送。
- 确认 `docs/CHANGELOG.md`、`memory/progress.md` 与 `context/YYYY/MM/DD/HH-mm-ss/对话.md` 同步更新并推送至 `origin main`。
