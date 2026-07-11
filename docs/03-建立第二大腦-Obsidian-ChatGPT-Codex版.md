---
title: 'ChatGPT app / Codex 懶人包：建立第二大腦（Obsidian）'
date: '2026-07-11'
type: 懶人包
version: v1.0
status: Codex 實測版
tags:
  - ChatGPT
  - Codex
  - Obsidian
  - MCP
  - 第二大腦
---

# ChatGPT app / Codex 懶人包：建立第二大腦（Obsidian）

這份文件是把原本的 Claude Code 版 Obsidian 懶人包，改寫成 **ChatGPT app / Codex 專用版**。

目標很簡單：讓 Codex 可以直接讀取、搜尋、建立、修改你的 Obsidian 筆記庫，作為教學工作流裡的第二大腦。

---

## 完成後可以做什麼

完成後，Codex 可以：

- 讀取 Obsidian vault 裡的筆記
- 搜尋教學素材、影片筆記、每日筆記、知識庫內容
- 新增或更新 Markdown 筆記
- 幫你整理長期教學資料、課程設計、AI 工作流紀錄

這個連線不需要 Obsidian App 一直開著，因為 Codex 是透過本機 MCP server 直接讀寫 vault 資料夾。

---

## 這份文件和 Claude Code 版的差異

Claude Code 版主要設定位置是：

- `~/.claude/settings.json`
- `.claude/settings.local.json`
- `.mcp.json`

ChatGPT app / Codex 版主要設定位置是：

- `~/.codex/config.toml`

如果你主要在 Codex 裡工作，請把 `~/.codex/config.toml` 當成主要設定來源。`.claude/*` 和 `.mcp.json` 可以保留作為 Claude 相容設定，但不是 Codex 的主路線。

---

## 先備條件

開始前請確認：

- ChatGPT app 已安裝，且 Codex 可以正常使用
- 已有 Google 帳號，並已安裝 Google Drive 桌面版
- Obsidian 已安裝
- Node.js / npm / npx 可用
- `mcpvault` 已安裝或可安裝
- Obsidian vault 已放在 Google Drive 同步資料夾內

---

## 階段一：環境檢查

請 Codex 依序檢查：

```bash
uname -s
sw_vers
node --version
npm --version
npx --version
which mcpvault
```

在 macOS 上，也檢查：

```bash
ls -d ~/Library/CloudStorage/GoogleDrive-* 2>/dev/null
ls -d /Applications/Obsidian.app 2>/dev/null
```

如果 `node`、`npm`、`npx` 不存在，先安裝 Node.js。

如果 `mcpvault` 不存在，安裝：

```bash
npm install -g @bitbonsai/mcpvault
```

安裝後再確認：

```bash
which mcpvault
mcpvault --help
```

---

## 階段二：建立或確認 Obsidian Vault

建議 vault 放在 Google Drive：

```text
~/Library/CloudStorage/GoogleDrive-你的信箱/My Drive/secondbrain
```

建議基本資料夾：

```text
secondbrain/
  教學素材/
  影片筆記/
  每日筆記/
  Templates/
  Clipping/
  創作庫/
  知識庫/
```

在 Thomas 目前這台機器上，實測 vault 路徑是：

```text
/Users/thomas7462/Library/CloudStorage/GoogleDrive-thomas7462@gmail.com/My Drive/secondbrain
```

---

## 階段三：設定 Codex 的 Obsidian MCP

Codex 的主要設定檔是：

```text
~/.codex/config.toml
```

請在設定檔中加入或確認以下內容：

```toml
[mcp_servers.obsidian]
command = "/Users/thomas7462/.local/bin/node"
args = [
  "/Users/thomas7462/.local/lib/node_modules/@bitbonsai/mcpvault/dist/server.js",
  "/Users/thomas7462/Library/CloudStorage/GoogleDrive-thomas7462@gmail.com/My Drive/secondbrain"
]
startup_timeout_sec = 20
tool_timeout_sec = 60
```

如果你的 `mcpvault` 路徑不同，可以用這些指令找出實際位置：

```bash
which mcpvault
ls -la ~/.local/lib/node_modules/@bitbonsai/mcpvault/dist/server.js
npm root -g
```

在 Codex 裡，使用完整路徑比只寫 `mcpvault` 更穩，尤其是 ChatGPT app 啟動時不一定會吃到一般 shell 的 PATH。

---

## 階段四：手動測試 MCP Server

在重啟 ChatGPT app / Codex 前，先測 MCP server 本身能不能啟動：

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | /Users/thomas7462/.local/bin/mcpvault "/Users/thomas7462/Library/CloudStorage/GoogleDrive-thomas7462@gmail.com/My Drive/secondbrain"
```

如果回傳工具清單，代表 `mcpvault` 本身正常。

常見工具包含：

- `read_note`
- `write_note`
- `patch_note`
- `list_directory`
- `search_notes`
- `get_vault_stats`
- `list_all_tags`

---

## 階段五：重啟 ChatGPT app / Codex

修改 `~/.codex/config.toml` 後，需要重新啟動 ChatGPT app / Codex，讓 MCP 設定重新載入。

重啟後請用 Codex 實測：

- `get_vault_stats`
- `list_directory`
- `read_note`

成功時，應該可以看到 vault 裡的資料夾，例如：

```text
.obsidian
Clipping
Templates
創作庫
影片筆記
教學素材
每日筆記
知識庫
```

---

## 階段六：Obsidian App 的 Vault 登記

這一步不是 Codex 必須，但很重要。

如果 Obsidian App 開的是錯的 vault，你會遇到「Codex 寫了筆記，但 Obsidian 裡看不到」的情況。

請檢查：

```bash
sed -n '1,220p' "$HOME/Library/Application Support/obsidian/obsidian.json"
```

確認裡面有 `secondbrain` 的路徑：

```text
/Users/thomas7462/Library/CloudStorage/GoogleDrive-thomas7462@gmail.com/My Drive/secondbrain
```

如果沒有，請用 Obsidian App 開啟 `secondbrain`，或讓 Codex 幫你把這個 vault 路徑補進 Obsidian 設定。

---

## 階段七：建立 Codex 工作規則筆記

原 Claude 版會建立 `CLAUDE.md`。在 Codex 工作流裡，可以保留它，也可以新增更中性的：

```text
AGENTS.md
```

或在 vault 裡建立：

```text
Codex 測試/外部工具連線紀錄.md
```

建議內容包含：

- 使用者語言偏好
- 教學工作重點
- 預設資料夾用途
- Codex 讀寫筆記時的規則
- 已接通的外部工具與驗證日期

---

## Thomas 目前這台機器的實測狀態

截至 2026-07-11，已確認：

- macOS：可用
- ChatGPT app / Codex：可用
- Node.js：`v24.14.0`
- npm：`11.9.0`
- npx：`11.9.0`
- Obsidian App：已安裝
- Google Drive 桌面版：已安裝
- vault：`secondbrain`
- `mcpvault`：已安裝
- Codex MCP 設定：已存在於 `~/.codex/config.toml`
- Obsidian MCP：可列出 vault 目錄

目前 Codex 使用的 Obsidian MCP 設定是：

```toml
[mcp_servers.obsidian]
command = "/Users/thomas7462/.local/bin/node"
args = [
  "/Users/thomas7462/.local/lib/node_modules/@bitbonsai/mcpvault/dist/server.js",
  "/Users/thomas7462/Library/CloudStorage/GoogleDrive-thomas7462@gmail.com/My Drive/secondbrain"
]
startup_timeout_sec = 20
tool_timeout_sec = 60
```

---

## 排錯表

| 狀況 | 可能原因 | 處理方式 |
|---|---|---|
| Codex 看不到 `mcp__obsidian` 工具 | ChatGPT app 尚未重啟 | 重啟 ChatGPT app / Codex |
| `mcpvault` 手動測試失敗 | mcpvault 沒裝好或 vault 路徑錯誤 | 檢查 `which mcpvault` 與 vault 路徑 |
| Codex 可以寫筆記，但 Obsidian 看不到 | Obsidian App 開錯 vault | 用 Obsidian 開啟 Google Drive 裡的 `secondbrain` |
| `npm install -g` 後找不到 mcpvault | npm 全域路徑不在 PATH | 使用完整路徑，或檢查 `npm root -g` |
| Google Drive 資料沒有同步 | Google Drive 桌面版未登入或未完成同步 | 打開 Google Drive App 確認同步狀態 |

---

## 最小驗收標準

完成後，至少要通過三個檢查：

1. `mcpvault` 手動回傳工具清單
2. Codex 可以用 Obsidian MCP 列出 vault 根目錄
3. Obsidian App 開啟的是同一個 `secondbrain` vault

三項都通過，才算 ChatGPT app / Codex 的 Obsidian 第二大腦安裝完成。
