<p align="center">
  <img src="https://img.shields.io/badge/Python-3.14-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Whisper-large--v3-green" alt="Whisper">
  <img src="https://img.shields.io/badge/FFmpeg-N124986-red?logo=ffmpeg" alt="FFmpeg">
  <img src="https://img.shields.io/badge/Status-Active-success" alt="Status">
</p>

<h1 align="center">🎬 AI 视频制作全流程</h1>

<p align="center">从录音/录屏到成片 — 口型动画 + 字幕配时，全程本地 Python 脚本驱动</p>

---

## 📦 项目结构

```
video-skillls/
├── AI视频制作全流程参考.md    ← 完整参考手册（踩坑记录、锚点示例、常用命令）
├── AI视频制作流程.md          ← 精简流程指南（工具链、人物库、角色表情）
└── README.md
```

---

## 🧰 工具链

| 环节 | 工具 | 说明 |
|------|------|------|
| 🎞️ 音视频处理 | **FFmpeg** N-124986 | `D:\视频制作\声音提取\ffmpeg.exe` |
| 🎙️ 语音转写 | **faster-whisper large-v3** | 3.1GB 模型，中文词级精度 |
| 👄 口型动画 | Python (PIL + numpy + scipy) | 30ms 帧 RMS(dB) 判定张嘴/闭嘴 |
| 📝 字幕烧录 | FFmpeg drawtext | 微软雅黑，字号=高×5% |
| ⏱️ 自动配时 | large-v3 词级匹配 + 锚点覆盖 + 插值 | 三级优先级，3-4 分钟视频仅需 2-3 锚点 |

---

## 👥 人物库（13 个角色）

| 角色 | 外貌 | 尺寸 | 风格 | 表情变体 |
|------|------|------|------|----------|
| 1不服 🐱 | 男/正面偏左/抱胸/不满 | 2880×1800 | 吐槽/不满 | — |
| 2哈 🐶 | 男/正面/meme表情 | 2880×1800 | ⚠️ 仅闭合图 | — |
| 3右 | 男/正面/平静/蓝帽衫 | 2880×1800 | 中性解说 | — |
| 4右强调 | 男/戴眼镜/右手比划 | 2880×1800 | 强调/教学 | — |
| 5右优 🤷 | 男/戴眼镜/耸肩摊手 | 2880×1800 | 无奈/摊手 | — |
| 6正 | 男/正面/平静/白T恤 | 2880×1800 | 中性解说 | — |
| 7左 | 男/正面/平静/蓝帽衫 | 2880×1800 | 中性解说 | — |
| 8左强调 | 男/正面/指上方 | 2880×1800 | 强调/教学 | — |
| 9无奈摊双手 | 女/戴眼镜/耸肩摊手/蓝上衣 | 2560×1600 | 无奈/摊手 | — |
| 10思考 🤔 | 男/正面/抱胸/平静思考 | 2560×1600 | 思考/解说 | `疑惑`（头略低/张嘴） |
| 11惊讶 😮 | 男/正面/双手抓头/惊讶 | 2560×1600 | ❌ 禁用 | — |
| 12捂脸 🤦 | 男/正面/捂脸/黑衣 | 2560×1600 | 无语/搞笑 | — |
| 13招手 | 男/招手/示意 | ? | 教学/示意 | — |

> **自动选角**：基于关键词情绪匹配，上限 3 个角色，按连续块分配。新角色只需 `角色名.png` + `角色名张.png` 放入 `D:\视频制作\人物\` 即可自动识别。

---

## 🎯 两种项目类型

### 类型 A：音频 + 图片 → 口型动画

```
项目目录/
├── N.mp3              ← 配音
├── 文案稿.txt         ← 人工校正版
├── generate.py        ← 一键生成
└── gozo/
    ├── N.mp4          ← 动画（无字幕）
    ├── N_字幕.mp4     ← 成品
    └── segments.json  ← 分段角色时间表
```

**流程**：`python generate.py` → large-v3 转写 + 口型动画 + 字幕一次性完成。

### 类型 B：录屏 → 直接烧字幕

```
项目目录/
├── 原视频.mp4
├── 文案稿.txt         ← 一行一句
├── anchors.json       ← 锚点时间（可选）
├── sub.py
└── gozo/
```

**流程**：`python sub.py --dry-run` 预览 → 补锚点 → `python sub.py` 正式编码。

---

## ⏱️ 字幕配时（三级优先级）

```
🥇 锚点精确锁定  →  anchors.json 无条件覆盖
🥈 large-v3 自动匹配 → 词级时间戳 vs 文案字符归一化匹配
🥉 字符比例插值  →  剩余行按字符数均匀分配
```

> 落在静音区的行自动缩到 **0.5s** 保底。推荐工作流：先 `--dry-run` 看自动匹配 → 只修正不准的行 → 正式编码。

---

## 👄 口型动画原理

```
音频 → 16kHz WAV → 30ms 帧 → RMS(dB)
                                   ↓
            静音阈值 (<10%分位+2dB) → 闭嘴
                                   ↓
            0.75s 滑动窗口 → 逐帧原始判定
                                   ↓
            0.83s 多数投票 → 平滑去闪烁
                                   ↓
            200ms 下降 >6dB → 快速闭嘴
```

| 参数 | 值 | 说明 |
|------|-----|------|
| `frame_ms` | 30ms | 33.33fps |
| `window_frames` | 830ms | 平滑窗口 |
| `silence_threshold` | 10%分位+2dB | 静音阈值 |
| `decay_frames` | 200ms | 尾部检测 |
| `decay_db` | 6dB | 快速闭嘴触发 |

---

## 🚀 常用命令

```bash
# 类型 A（自动选角）
cd D:\ai视频工作文件\2\xN && python generate.py

# 类型 A（指定角色顺序）
cd D:\ai视频工作文件\2\xN && python generate.py --chars "10思考,9无奈摊双手"

# 类型 B
cd D:\ai视频工作文件\2\xN && python sub.py --dry-run   # 预览
cd D:\ai视频工作文件\2\xN && python sub.py              # 正式编码

# 编辑锚点
notepad anchors.json
```

## 📦 依赖

```bash
pip install faster-whisper pillow numpy scipy
```

- **FFmpeg**: `D:\视频制作\声音提取\ffmpeg.exe`
- **Whisper 模型**: large-v3 手动部署到 `D:\yy\sy-large`（hf-mirror.com 国内镜像）

---

## ⚠️ 注意事项

| 类别 | 说明 |
|------|------|
| FFmpeg | drawtext 用 `-vf` 命令行传参，不用 `-filter_script`（UTF-8 被当 GBK） |
| 文案 | 逗号处自动拆短句，不堆屏，单句 ≤18 字 |
| 锚点 | 相邻锚点时间不能反向，起点用 `prev_end` 非 whisper 原始时间 |
| MuMu 录屏 | 带 VR 元数据 → `-c copy -map_metadata -1` 剥离 |
| 尾部延伸 | 仅末段 >10s 才延到视频结尾 |

---

> 📖 详细参考见 [`AI视频制作全流程参考.md`](AI视频制作全流程参考.md) — 包含完整的踩坑记录、x7 锚点示例和项目目录结构。
