---
title: 'ChatGPT app / Codex 懶人包：安裝 gpt-image-2 生圖'
date: '2026-07-11'
type: 懶人包
version: v1.0
status: Codex 實測版
tags:
  - ChatGPT
  - Codex
  - OpenAI
  - gpt-image-2
  - image-generation
---

# ChatGPT app / Codex 懶人包：安裝 gpt-image-2 生圖

這份文件把原本的 Claude Code 生圖懶人包，改寫成 **ChatGPT app / Codex** 專用版。

Codex 版做法是建立一個本機 `draw` skill，呼叫 OpenAI Python SDK 使用 `gpt-image-2` 產生圖片，並把 PNG 存到專案的 `slides/generated/` 或 `generated/`。

---

## 官方狀態確認

OpenAI 官方 Image generation 文件目前支援 `gpt-image-2`。Image API 可用 `client.images.generate(model="gpt-image-2", ...)` 產生圖片，並可設定 `size`、`quality` 等輸出選項。

官方也提醒 GPT Image models 可能需要先完成 API Organization Verification。

---

## 先備條件

- OpenAI Platform 帳號
- API Billing 可用
- 必要時完成 Organization Verification
- 建立 OpenAI API key
- 不要把 API key 放進 GitHub

API key 建議放在：

```text
~/.openai.env
```

內容：

```text
OPENAI_API_KEY=sk-...
```

權限：

```bash
chmod 600 ~/.openai.env
```

---

## 安裝 Codex draw skill

建議位置：

```text
~/.codex/skills/draw/
```

包含：

```text
SKILL.md
draw.py
.venv/
```

安裝依賴：

```bash
python3 -m venv ~/.codex/skills/draw/.venv
~/.codex/skills/draw/.venv/bin/python -m pip install --upgrade pip openai
```

---

## 使用方式

```bash
~/.codex/skills/draw/.venv/bin/python ~/.codex/skills/draw/draw.py "一張中文課活動封面，明亮、溫暖、學生正在討論文本" --name chinese_class_cover
```

預設：

- model：`gpt-image-2`
- size：`1024x1024`
- quality：`low`
- n：`1`
- output：如果有 `slides/`，輸出到 `slides/generated/`；否則輸出到 `generated/`

---

## 常用參數

```bash
--size 1024x1024
--size 1536x1024
--size 1024x1536
--quality low
--quality medium
--quality high
--quality auto
--n 1
--name cover
--outdir ./generated
--edit ./image.png
--mask ./mask.png
```

---

## Thomas 目前這台機器的實測狀態

截至 2026-07-11：

- Codex draw skill 檔案已建立
- OpenAI Python SDK 已安裝在 skill 專用 venv
- `draw.py --help` 可執行
- `draw.py` 已調整為 macOS 內建 Python 3.9 相容寫法
- 尚未偵測到 `~/.openai.env`
- 因缺少 API key，本次未實際消耗額度產生圖片

---

## 最小驗收標準

完成後至少通過：

1. `~/.codex/skills/draw/.venv/bin/python ~/.codex/skills/draw/draw.py --help` 正常
2. `~/.openai.env` 存在且權限為 600
3. 實際產生一張低品質測試圖
4. 圖片出現在 `generated/` 或 `slides/generated/`

---

## 常見錯誤

| 狀況 | 原因 | 處理 |
|---|---|---|
| `Missing OPENAI_API_KEY` | 沒有 `~/.openai.env` 或環境變數 | 建立 `~/.openai.env` |
| `401 Invalid API key` | key 錯誤或失效 | 重新建立 API key |
| `403 Organization must be verified` | Organization Verification 未完成 | 到 OpenAI Platform 完成驗證 |
| `429 Rate limit` 或 quota | 額度不足或太多請求 | 檢查 Billing / 等待額度恢復 |
