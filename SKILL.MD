---
name: create-transparent-sticker
description: 使用 Google 的 Nano Banana Pro (Gemini 3 Pro Image) API 和脚本生成任何主题的透明背景的贴纸。当用户要求生成或者创建透明背景的贴纸时直接使用此技能，如果用户上传了图片，则跳过 gemini 图片生成, 直接调用脚本生成新的透明背景图像。
---

# Nano Banana Pro 图像生成和透明贴纸生成

使用 Google 的 Nano Banana Pro API (Gemini 3 Pro Image) 生成图像。然后使用脚本生成新的透明背景贴纸。

## 使用方法

以下脚本依赖的包需要预先安装，在当前用户目录下使用python -m venv 创建虚拟环境，然后安装需要的包

**使用 Nano Banana Pro 生成贴纸：**

```bash
uv run ./scripts/generate_image.py --prompt "用户的图像描述" --filename "output-name.png" [--resolution 1K|2K|4K] [--api-key KEY]
```
**生成透明背景图像**：

使用generate_image.py的生成图片作为输入，生成新的透明背景图像：

```bash
uv run ./scripts/remove_green_screen_hsv.py --input-image "output-name.png"
```

**重要提示：** --filename 如果没填写，则默认为 当前时间戳.png，--input-image 为必填，你需要用 --filename 来指定输出文件名。

## 分辨率选项

Gemini 3 Pro Image API 支持三种分辨率（需要大写 K）：

- **1K**（默认）- ~1024px 分辨率
- **2K** - ~2048px 分辨率
- **4K** - ~4096px 分辨率

将用户请求映射到 API 参数：
- 未提及分辨率 → `1K`
- "低分辨率"、"1080"、"1080p"、"1K" → `1K`
- "2K"、"2048"、"普通"、"中等分辨率" → `2K`
- "高分辨率"、"高清"、"高分"、"4K"、"超清" → `4K`

## API 密钥

脚本按以下顺序检查 API 密钥：
1. `--api-key` 参数（如果用户在聊天中提供了密钥）
2. `GEMINI_API_KEY` 环境变量

如果两者都不可用，脚本将以错误消息退出。

## 输出

- 将 PNG 保存到用户的当前目录（不是skills目录）
- 脚本输出生成图像的完整路径