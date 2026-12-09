# 任务进度清单（原创千禧年规则怪谈生成项目）

> 对应计划：[plan.md](plan.md) ｜ 验收标准：[verify.md](verify.md)

## 当前状态

- 阶段：规划已完成，等待在新对话中按切片顺序执行。
- 已有前置产物（本地目录 `千禧年规则怪谈/`）：
  - `千禧年规则怪谈_复刻分析与提示词全案.md`（15 集逆向分析与四套通用提示词）
  - `千禧年规则怪谈_15集逐集复刻详细提示词.md`（15 集逐集详细提示词）

## 纵向切片执行清单

- [ ] **切片 1：原创世界观、三源规则与第 01 集时间轴**
  - 编写 `原创_千禧年规则怪谈/story/worldview.md`、`ep01_script.md`、`ep01_timeline.json`
  - 编写并运行 `scripts/validate_timeline.py` 验证通过
- [ ] **切片 2：生成内嵌 2008 年代视觉素材**
  - 调用 `image-generator` 生成桌面壁纸、2008 CCD 雾中老广播站实拍图、蓝底正常一寸证件照与恐怖谷畸变对照图
  - 校验全部图片存在且尺寸比例符合要求
- [ ] **切片 3：构建 `960×720` Windows XP 桌面模拟器与确定性引擎**
  - 编写 `studio/index.html`、`xp.css`、`engine.js`、`apps.js`
  - 在 Chrome 无头模式下冒烟测试 6 个代表时间点，确认零 JS 报错与零布局错位
- [ ] **切片 4：构建 JSON 驱动离线高动态声景合成器**
  - 编写并运行 `scripts/build_audio.py` 生成 `assets/audio/ep01_audio.wav`
  - 使用 `ffprobe` 与 `ffmpeg volumedetect` 验证音轨时长与动态响度达标
- [ ] **切片 5：Chrome CDP 管道渲染、MP4 封装与端到端验收**
  - 编写并运行 `scripts/render_video.mjs` 导出 `output/ep01_final.mp4`
  - 完成 `ffprobe` 规格核查、`volumedetect` 响度核查与 `output/ep01_qa_sheet.jpg` 抽帧校验
  - 按 `AGENTS.md` 更新 `memory/progress.md`、`docs/CHANGELOG.md`、`context/` 归档并提交推送协作文档
