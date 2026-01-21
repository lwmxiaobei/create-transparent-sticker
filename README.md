# Create Transparent Sticker

Skill create-transparent-sticker 使用 Google Gemini 3 Pro Image API 以及 python脚本生成带透明背景的贴纸工具。

## ✨ 功能特点

- **AI 图像生成**：使用 Google Gemini 3 Pro Image API 根据文本描述生成贴纸图像
- **绿幕移除**：智能 HSV 色彩空间算法，精准移除绿色背景
- **多分辨率支持**：支持 1K、2K、4K 三种分辨率输出
- **透明背景**：输出带有透明背景的 PNG 贴纸，方便二次使用

## 📋 前置要求

- Python 3.8+
- [uv](https://github.com/astral-sh/uv) 包管理器（推荐）
- Google Gemini API Key

## 🚀 快速开始

### 1. 安装Skill

```bash
npx skill add linwmxiaobei/create-transparent-sticker
```

### 2. 配置 API Key

设置环境变量：

```bash
export GEMINI_API_KEY="your-api-key-here"
```

或在命令行中使用 `--api-key` 参数。

### 3. 生成贴纸

**步骤一：生成带绿幕的图像**

```bash
uv run ./scripts/generate_image.py --prompt "可爱的卡通猫咪" --filename "cat.png"
```

**步骤二：移除绿幕生成透明背景**

```bash
uv run ./scripts/remove_green_screen_hsv.py --input-image "cat.png"
```

## 📖 使用说明

### 图像生成脚本

```bash
uv run ./scripts/generate_image.py --prompt "描述" --filename "输出文件名.png" [选项]
```

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `--prompt` | 图像描述文本 | `cat` |
| `--filename` | 输出文件名 | 当前时间戳.png |
| `--resolution` | 分辨率 (1K/2K/4K) | `1K` |
| `--api-key` | Gemini API Key | 从环境变量读取 |

### 绿幕移除脚本

```bash
uv run ./scripts/remove_green_screen_hsv.py --input-image "输入文件.png"
```

| 参数 | 说明 | 必填 |
|------|------|------|
| `--input-image` | 输入图像路径 | ✅ |

## 🖼️ 分辨率说明

| 选项 | 分辨率 | 适用场景 |
|------|--------|----------|
| `1K` | ~1024px | 默认，适合一般用途 |
| `2K` | ~2048px | 中等质量需求 |
| `4K` | ~4096px | 高清打印或大尺寸使用 |

**用户请求映射：**
- 未提及分辨率 → `1K`
- "低分辨率"、"1080p" → `1K`
- "中等分辨率"、"普通" → `2K`
- "高分辨率"、"高清"、"超清" → `4K`

## 🔧 工作原理

1. **图像生成**：使用优化后的 prompt 让 Gemini API 生成带有纯绿色（#00FF00）背景的贴纸图像
2. **绿幕检测**：使用 HSV 色彩空间精准识别绿色像素
3. **背景移除**：将检测到的绿色像素设置为透明
4. **边缘处理**：使用形态学操作清理边缘锯齿

## 📁 项目结构

```
create-transparent-sticker/
├── README.md           # 本文件
├── SKILL.MD            # AI Agent 技能描述文件
└── scripts/
    ├── generate_image.py           # 图像生成脚本
    └── remove_green_screen_hsv.py  # 绿幕移除脚本
```

## 📄 License

MIT License
