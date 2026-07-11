---
title: 'ChatGPT app / Codex 懶人包：連接 NotebookLM'
date: '2026-07-11'
type: 懶人包
version: v1.0
status: Codex 實測版
tags:
  - ChatGPT
  - Codex
  - NotebookLM
  - MCP
---

# ChatGPT app / Codex 懶人包：連接 NotebookLM

這份文件把原本的 Claude Code / opencode NotebookLM 懶人包，改寫成 **ChatGPT app / Codex** 的安裝與驗證流程。

NotebookLM 目前沒有正式公開 API。這條路線使用 `notebooklm-mcp-cli` 提供的 `nlm` 與 `notebooklm-mcp`，讓 Codex 透過本機 MCP server 操作 NotebookLM。

---

## 先備條件

- ChatGPT app / Codex 可正常使用
- Google 帳號可登入 NotebookLM
- Git 可用
- `uv` 或 `pip` 可用
- Chrome 已安裝，供 `nlm login` 完成 Google 登入

---

## 環境檢查

```bash
git --version
uv --version
python3 --version
python3 -m pip --version
```

如果沒有 `uv`，可先安裝 uv。macOS / Linux：

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

---

## 安裝 NotebookLM MCP CLI

建議使用 `uv tool install`：

```bash
UV_CACHE_DIR=.uv-cache uv tool install notebooklm-mcp-cli
```

安裝後確認：

```bash
nlm --version
notebooklm-mcp --help
nlm doctor
```

第一次執行時，`nlm` 需要建立：

```text
~/.notebooklm-mcp-cli/
```

如果權限卡住，建立資料夾並設為 700：

```bash
mkdir -p ~/.notebooklm-mcp-cli/profiles ~/.notebooklm-mcp-cli/cache
chmod -R 700 ~/.notebooklm-mcp-cli
```

---

## 登入 Google / NotebookLM

執行：

```bash
nlm login
```

這會開啟 Chrome，請在瀏覽器完成 Google 登入。完成後再跑：

```bash
nlm doctor
```

如果看到 `Profiles: none`，代表還沒登入完成。

---

## 設定 Codex MCP

Codex 主要設定在：

```text
~/.codex/config.toml
```

加入：

```toml
[mcp_servers.notebooklm]
command = "/Users/thomas7462/.local/bin/notebooklm-mcp"
args = ["--transport", "stdio"]
startup_timeout_sec = 60
tool_timeout_sec = 180
```

修改後需要重啟 ChatGPT app / Codex，讓 MCP server 載入。

---

## 建立輸出資料夾

建議在文件資料夾下建立：

```text
~/Documents/NotebookLM/
  slides/
  infographics/
  audio/
  video/
  docs/
  sheets/
  mindmaps/
  quizzes/
```

---

## Thomas 目前這台機器的實測狀態

截至 2026-07-11：

- `uv` 已安裝
- `notebooklm-mcp-cli` 已安裝，版本 `0.8.5`
- `nlm` 路徑：`/Users/thomas7462/.local/bin/nlm`
- `notebooklm-mcp` 路徑：`/Users/thomas7462/.local/bin/notebooklm-mcp`
- `~/.notebooklm-mcp-cli/` 已建立
- `~/Documents/NotebookLM/` 輸出資料夾已建立
- `nlm login` 已完成，登入帳號：`thomas.hsiao@tcis.ac.th`
- `nlm doctor` 已確認 saved profile、cookies 與 CSRF token 存在
- `~/.codex/config.toml` 已加入 `mcp_servers.notebooklm`
- 需要重啟 ChatGPT app / Codex，讓 NotebookLM MCP 工具在新會話載入

---

## 最小驗收標準

完成後至少通過：

1. `nlm --version` 正常
2. `notebooklm-mcp --help` 正常
3. `nlm doctor` 不再顯示 `Profiles: none`
4. `~/.codex/config.toml` 有 `[mcp_servers.notebooklm]`
5. Codex 重啟後可看到 NotebookLM MCP 工具
6. 可列出 NotebookLM 筆記本清單
