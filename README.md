# zhwiki-brfa-review

協助中文維基百科[機器人審核小組](https://zh.wikipedia.org/wiki/Wikipedia:機械人審核小組)（BAG）成員審核[機器人申請](https://zh.wikipedia.org/wiki/Wikipedia:机器人/申请)（BRFA）的 Claude skill。

它會引導 Claude 依序：

1. 透過使用者的瀏覽器（Claude in Chrome）呼叫 MediaWiki API，讀取申請頁、共識討論、bot 設定與貢獻紀錄的 wikitext 原文，並把用到的頁面連同 revid 存成快照，方便查證
2. 對照《[機械人方針](https://zh.wikipedia.org/wiki/Wikipedia:機械人方針)》與《[BAG 指南](https://zh.wikipedia.org/wiki/Wikipedia:機械人審核小組/指南)》
3. 先做安全檢查再 clone 原始碼，用 stub 隔離外部依賴，實測轉換邏輯的邊界案例，並準備轉換前後的範例頁給使用者存到沙盒
4. 產出審核摘要，以及可直接貼到申請頁的 wikitext 留言草稿（分成「AI 協助測試的問題」和「使用者自己的意見」兩部分）

除非使用者明確要求，Claude 不會在維基上編輯或留言；沙盒也由使用者自己儲存。

## 需求

- [Claude in Chrome](https://claude.com/chrome)（建議）：在已登入維基百科的瀏覽器裡讀取 API。沒有的話，會改用工作區 shell 或 Claude 桌面 app 的內建瀏覽器。
- `git` 與 Python：clone 原始碼、執行測試、抓取頁面快照。`git` 請保持在新版，舊版有 clone 時可被惡意 repo 執行程式的漏洞。

## 安裝

### Claude Code

```bash
git clone https://github.com/xiplus-mediawiki-programs/zhwiki-brfa-review-skill.git
mkdir -p ~/.claude/skills
cp -r zhwiki-brfa-review-skill/skills/zhwiki-brfa-review ~/.claude/skills/
```

Windows 用 Git Bash 時，可以直接用上面的指令；用 PowerShell 時：

```powershell
git clone https://github.com/xiplus-mediawiki-programs/zhwiki-brfa-review-skill.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse zhwiki-brfa-review-skill\skills\zhwiki-brfa-review "$HOME\.claude\skills\"
```

只想在單一專案使用，就改放到專案的 `.claude/skills/` 底下。

### Claude.ai

把 `skills/zhwiki-brfa-review` 資料夾壓縮成 zip，再到 Claude 的技能設定上傳。是否開放上傳，取決於組織設定。

## 使用

貼上申請頁網址並要求審核，例如：

> 幫我審核 https://zh.wikipedia.org/wiki/Wikipedia:机器人/申请/Example-bot/1

每個申請建議開一個資料夾，Claude 會照以下方式整理：

```
<申請資料夾>/
  README.md        # 審核紀錄
  wikipage/        # 維基頁面快照，檔名附 revid
  repo/            # clone 的原始碼；修正 patch 放在 repo/修正/
  測試腳本/
  scan-<日期>/     # 全量掃描資料（有需要時）
  第N輪/           # review.wikitext、before.wikitext、after.wikitext
```

方針原文會存在工作區的共用位置（例如頂層的 `policy/`），所有申請共用。

## 結構

```
skills/zhwiki-brfa-review/SKILL.md   # skill 本體
```

## 注意

- skill 內的方針摘要只是方便對照的快照。每次審核時，Claude 會用 revid 比對本地副本與線上版本，有更新就重新下載，並以原文為準。
- 操作者的程式碼一律視為不可信：不直接安裝相依套件、不提供帳號密碼或 token。在編輯器開啟 clone 的資料夾時，請使用受限模式（Restricted Mode）。
