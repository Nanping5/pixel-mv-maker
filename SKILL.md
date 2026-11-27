---
name: pixel-mv-maker
description: >-
  End-to-end, platform-independent workflow for creating beat-synchronized,
  lyric-aligned pixel-art music videos (MP4) from any audio track using a
  deterministic Python/NumPy/OpenCV/Pillow pixel rendering engine and FFmpeg.
  Use when a user asks to make a pixel-art MV, lyric video, retro 8-bit/16-bit
  music animation, or match a reference pixel video's visual aesthetic for a
  new song.
---

# pixel-mv-maker：通用像素风格音乐视频制作指南

本 Skill 提供一套**平台无关、可复用、全流程可控**的像素艺术音乐视频（MV）制作规范与工具链，适用于 macOS / Linux / Windows。它将音频的时长、节拍（BPM）、频段能量与歌词时间轴转化为高质感、整数倍锐利像素、带柔和光晕与精准同步字幕的 H.264 MP4 成片。

---

## 1. 适用场景

**适用：**
- 为任意歌曲音频（流行、Hip-Hop、摇滚、电子、民谣、国风、纯音乐等）制作**像素风格（Pixel Art）音乐视频或歌词动画 MV**。
- 参考一支已有像素视频的视觉质感（像素粒度、抖动渐变、光影、转场、字幕盒风格），为另一首歌创作**全新原创画面**。
- 需要严格卡拍（Beat-synced）、歌词与画面意象逐段呼应、杜绝 AI 生成视频闪烁形变的程序化像素动画制作。

**不适用：**
- 实拍真人剪辑、写实 3D 渲染或照片级 AI 生成视频。
- 直接复制参考视频原画面像素的换音轨套壳。

---

## 2. 所需输入

| 输入项 | 必需 / 可选 | 说明 |
|---|---|---|
| **目标音频文件** | **必需** | 支持 `mp3 / wav / m4a / flac / ogg` 等任意 FFmpeg 可解码音频。 |
| **输出 MP4 路径** | **必需** | 最终成片导出路径（例如 `./output_pixel_mv.mp4`）。 |
| **参考视频** | 可选 | 若提供，先拆解其分辨率、帧率、色彩、转场与字幕样式，复用质感但原创画面。 |
| **歌词文本或时间轴** | 可选 | 若未提供，需通过短音频切片听写 + 100ms 人声包络精确校准；纯器乐留空 `[]`。 |
| **画幅比例 / 风格偏好** | 可选 | 默认 `960×544`（逻辑画布 `240×136`，`4×` 整数缩放，`30fps`）；支持按需配置 16:9 / 9:16 / 1:1。 |

---

## 3. 所用工具与前置条件

在开始任何制作前，先运行前置条件检测脚本（`<SKILL_DIR>` 为本 Skill 所在目录）：

```bash
python3 <SKILL_DIR>/scripts/check_env.py
```

**必需依赖：**
- **Python** ≥ 3.10
- **FFmpeg & FFprobe**（`ffmpeg`、`ffprobe` 均在 `PATH` 中，支持 `libx264` 与 `aac`）
- **Python 包**：`numpy`、`scipy`、`opencv-python-headless`（或 `opencv-python`）、`Pillow`
  ```bash
  pip install numpy scipy opencv-python-headless Pillow
  ```

**可选增强：**
- **开源中文点阵像素字体**（如 `zpix.ttf` / `fusion-pixel`，可通过 `--font` 或环境变量 `PIXEL_MV_FONT` 指定）。若未安装，引擎会自动探测系统 CJK 字体并以小号点阵二值化 + `2×` 最近邻放大生成锐利像素汉字，**无需联网亦可离线工作**。
- **参考视频拆解工具**（如 `rea-video`）：有参考视频时用于系统化提取切镜、节奏与字幕几何。

---

## 4. 执行步骤（标准 SOP）

### Step 1：环境自检与工作目录准备
1. 运行 `python3 <SKILL_DIR>/scripts/check_env.py`，确认 `ok: true`。
2. 在用户指定的工作区或独立工作目录中创建项目目录（例如 `./mv_project/`），将临时分析文件、预览图与最终成品分离，**切勿将音频/视频临时产物放进 Skill 目录**。

### Step 2：参考视频分析（若提供参考视频）
- 使用 `ffprobe` 读取参考视频的分辨率、帧率与色彩空间；如已安装 `rea-video`，可运行 `rea-video decompose` 并结合人工看图复核，提取像素块尺度、配色、抖动渐变方式、转场与字幕样式。
- **硬原则**：仅复用视觉质感与镜头语言，**绝不复制参考视频的具体画面元素或剧情**。

### Step 3：音频分析与歌词精准对齐
运行通用音频分析脚本：

```bash
python3 <SKILL_DIR>/scripts/analyze_audio.py "<AUDIO_PATH>" \
  -o "<WORK_DIR>/audio_analysis" \
  --fps 30 \
  --export-chunks --chunk-sec 40
```

产出：
- `music_features.npz`：30fps 逐帧 `low / mid / high / kick` 能量、精确 `bpm`、`beat_phase`、`duration`。
- `audio_analysis.json`：分段能量曲线与 BPM 候选。
- `vocal_activity_100ms.txt`：100ms 精度中置人声活动轮廓。
- `chunks/*.mp3`：分段听写切片。

**歌词核对与时间轴规范（保存为 `<WORK_DIR>/lyrics.json`）：**
```json
[
  {"start": 12.40, "end": 16.10, "text": "第一句实际演唱歌词"},
  {"start": 16.20, "end": 19.80, "text": "第二句实际演唱歌词"}
]
```
- 必须逐段核对实际音频演唱内容，结合 `vocal_activity_100ms.txt` 与小节网格（`bar_4beats_sec`）对齐起止时间。
- **严禁编造歌词**：无法可靠听清的片段不要猜测编造；可在 `lyrics.json` 中标记 `"needs_review": true`（`render_mv.py` 默认自动跳过未核对条目，不会将猜测文字烧录进成片；仅在显式传 `--include-unverified` 时才渲染），并在交付报告中明确列出需要人工核对的时间段。
- 纯器乐歌曲使用空数组 `[]`。
- 过长乐句建议按演唱停顿拆分为单行短句（≤ 20 汉字或 ≤ 40 英文字符）；引擎在窄幅或竖屏画布下也会自动缩放字号或两行居中换行以防文字裁切。

### Step 4：主题差异化创意与多元分镜设计
阅读 [references/visual-design-guide.md](references/visual-design-guide.md)，根据**本首歌曲独有的流派、歌词意象、情绪弧线与节奏**设计专属视觉方案（不要对不同歌曲套用同一套剧情或调色板）：
- **始终保留像素艺术基调**：整数倍锐利像素 + Bayer 4×4 抖动渐变 + 适度柔光氛围层。
- **反单一构图原则**：严禁整首歌反复出现“在街上走路”。长歌（≥ 90s）至少规划 **6 种以上**截然不同的空间、机位或视觉形式（如室内特写、交通工具内景、俯视角、自然奇观、抽象频谱/乐器意象、手账/文字卡片、星空/烟花、双人正面特写等）；短歌（< 90s）至少规划 **4 种以上**不同空间/机位。
- **节拍与歌词强耦合**：场景切换、转场、灯光闪烁、粒子爆发或角色律动必须绑定 `feat["beat_pulse"]`、`feat["kick"]`、`feat["low"]` 等实时音频特征。

### Step 5：编写歌曲专属 `scenes.py`
完整 API 签名与最小可运行模板请阅读 [references/engine-api.md](references/engine-api.md)。

在 `<WORK_DIR>/scenes.py` 中直接 `import pixel_engine as pe`（渲染器会自动将 `<SKILL_DIR>/scripts` 加入 `sys.path`），并实现以下入口之一：
- **方式 A（推荐）**：实现 `build_router() -> pe.TimelineRouter`，声明 `(start_sec, scene_fn, transition_type, transition_dur)` 时间线（支持 `wipe_edge_color` 与 `flash_color` 定制主题转场色），每个 `scene_fn(t, local_t, feat) -> np.ndarray` 经 `pe.upscale_pixel_canvas(canvas)` 返回 `(pe.H, pe.W, 3)` RGB `uint8` 帧。
- **方式 B**：实现 `render_frame(t: float, feat: dict) -> np.ndarray`。

`feat` 字典由引擎自动注入每帧实时参数：
`t`, `frame_idx`, `duration`, `bpm`, `beat_pulse` (0..1 拍点脉冲), `low`, `mid`, `high`, `kick` (均已归一化到 0..1)。

### Step 6：快速预览审片（先审片，再全片渲染）
```bash
python3 <SKILL_DIR>/scripts/render_mv.py \
  --scenes "<WORK_DIR>/scenes.py" \
  --features "<WORK_DIR>/audio_analysis/music_features.npz" \
  --lyrics "<WORK_DIR>/lyrics.json" \
  --subtitle-theme light \
  --preview "<WORK_DIR>/preview_grid.jpg" \
  --preview-count 12
```
**常用可选参数（`render_mv.py`）**：
- `--subtitle-theme light|dark`：浅色/暖色调曲目用 `light`（默认白蓝像素盒），暗色/赛博/摇滚曲目推荐 `dark`（深蓝灰高对比像素盒）。
- `--pw 240 --ph 136 --scale 4`：自定义逻辑画布与整数缩放倍数（如竖屏 9:16 可设 `--pw 136 --ph 240 --scale 4`，输出 `544×960`；注意 `pw*scale` 与 `ph*scale` 必须为偶数）。
- `--font <path>` 与 `--native-pixel-font`：指定自定义字体（非像素文件名默认走 2× 锐利二值像素化；若传入原生点阵字体且文件名不含 pixel/zpix 关键词可加 `--native-pixel-font`）。
- `--crf 17`：H.264 画质控制（默认 17，越小画质越高）。
- `--workers 8`：并行工作进程数。

打开 `preview_grid.jpg` 逐格目视审片，重点排查：
1. 是否存在纯色空屏、天际线截断、贴图悬浮或文字/气泡互相遮挡；
2. 场景是否足够多元化、贴合本曲主题与情绪；
3. 像素字幕是否清晰居中、**无多余装饰符号（如 `🌟`）**、无超宽裁切。
发现任何问题，先修订 `scenes.py` 并重跑 `--preview` 确认无误后再进入全片渲染。

### Step 7：多进程渲染导出 MP4
```bash
python3 <SKILL_DIR>/scripts/render_mv.py \
  --scenes "<WORK_DIR>/scenes.py" \
  --features "<WORK_DIR>/audio_analysis/music_features.npz" \
  --lyrics "<WORK_DIR>/lyrics.json" \
  --audio "<AUDIO_PATH>" \
  --output "<OUTPUT_MP4>" \
  --workers 8
```
- 渲染器仅向 MP4 封装 `0:v:0`（H.264 `yuv420p`）与 `1:a:0`（AAC `44100Hz`），**严禁在 MP4 同目录生成 `.srt / .ass / .vtt` 外挂字幕文件**，避免播放器叠加重复字幕。

### Step 8：自动化质量门禁 + 实拍抽帧终审
```bash
python3 <SKILL_DIR>/scripts/verify_mv.py "<OUTPUT_MP4>" \
  --audio "<AUDIO_PATH>" \
  --contact-sheet "<WORK_DIR>/final_verify_3x3.jpg"
```
查看命令退出码、JSON 报告以及 `final_verify_3x3.jpg`，确认全部通过第 6 节的质量检查标准后再交付用户。

---

## 5. 输出内容

- **主交付物**：完整覆盖全曲时长、音画同步、烧录纯净像素字幕的 MP4 文件（H.264 `yuv420p` + AAC）。
- **过程文档（按需）**：分镜说明、验证报告、审片接触表（存放于独立工作目录，不污染最终交付目录或 Skill 源码目录）。

---

## 6. 质量检查标准（QA Gate）

交付前必须同时通过以下**技术门禁**与**视觉门禁**：

### 技术门禁（`verify_mv.py` 必须返回退出码 `0`）
- [ ] 文件存在且可正常播放，编码为 `h264 (yuv420p)` + `aac`，分辨率为偶数尺寸（默认 `960×544 @ 30fps`）。
- [ ] 容器内严格仅含 **1 条视频流 + 1 条音频流 + 0 条内嵌字幕流**。
- [ ] 成片同目录**不存在**同名或同前缀 `.srt / .ass / .vtt` 外挂字幕文件（杜绝双重字幕）。
- [ ] 视频流时长、音频流时长与源音频时长三者误差均 `<= 0.15s`。
- [ ] 全片 `ffmpeg -v error -i <mp4> -f null -` 解码 **0 errors**。

### 视觉与内容门禁（逐格查看 `final_verify_3x3.jpg`）
- [ ] **像素质感统一**：底层图形保持整数倍锐利像素与抖动渐变，无亚像素模糊或损坏帧。
- [ ] **主题差异化与场景多元**：视觉主题契合本曲风格与歌词，场景数量达标（短曲 ≥ 4 种、长曲 ≥ 6 种不同空间/机位），无大段单一重复构图。
- [ ] **字幕规范**：仅保留单一像素风格字幕，居中易读、无多余星标/表情符号、无被界面元素遮挡、与真实歌词一致（未确认段已如实标注，无编造）。
- [ ] **节拍与衔接自然**：转场无黑闪撕裂，关键动画与音乐节拍、能量起伏相呼应。

---

## 7. 常见失败情况与处理方式

详细排查与修复指南见 [references/troubleshooting.md](references/troubleshooting.md)。高频问题速查：

| 常见失败现象 | 原因 | 标准处理方式 |
|---|---|---|
| 播放器出现**双重/重复字幕** | 输出目录残留同前缀 `.srt` 或 MP4 含字幕轨 | 删除同目录 `.srt/.ass/.vtt`，重新运行 `verify_mv.py` 校验 `streams.subtitle == 0` |
| 字幕中文变成方框乱码 | 未配置中文字体或缺少系统 CJK 字体 | 运行 `check_env.py` 查看可用字体；传入 `--font <ttf/ttc>` 或设置 `PIXEL_MV_FONT` |
| BPM 识别为实际值的一半或两倍 | 切分鼓点或柔和无鼓前奏导致倍频误判 | 人工核听后通过 `analyze_audio.py --bpm <精确值>` 覆盖重跑 |
| 某段歌词含糊无法可靠听清 | 人声被伴奏掩盖或特效失真 | **严禁编造**；标记时间段并在交付报告中提醒用户核对 |
| 远景滚动建筑/背景出现半屏空白 | 负数取模偏移计算错误 | 直接调用 `pe.draw_skyline_px()` 或确保无缝循环绘制两个周期 |
| `ffmpeg` 报错奇数宽高 | 自定义 `pw * scale` 或 `ph * scale` 为奇数 | 调整画布尺寸确保输出宽和高均为偶数 |
| 长视频渲染慢或内存飙升 | 单核顺序渲染或将全部帧缓存在内存 | 使用 `render_mv.py --workers N` 流式管道分片渲染，切勿将帧数组常驻内存 |
