# zhwiki-brfa-review

協助中文維基百科[機器人審核小組](https://zh.wikipedia.org/wiki/Wikipedia:機械人審核小組)（BAG）成員審核[機器人申請](https://zh.wikipedia.org/wiki/Wikipedia:机器人/申请)（BRFA）的 Claude skill。

它會引導 Claude 依序：

1. 透過內建瀏覽器呼叫 MediaWiki API，讀取申請頁、討論頁、bot 設定與貢獻紀錄的 wikitext
2. 對照《[機械人方針](https://zh.wikipedia.org/wiki/Wikipedia:機械人方針)》與《[BAG 指南](https://zh.wikipedia.org/wiki/Wikipedia:機械人審核小組/指南)》
3. Clone 原始碼，用 stub 隔離外部依賴，實測轉換邏輯的邊界案例
4. 產出審核摘要，以及可直接貼到申請頁的 wikitext 留言草稿

Claude 不會自行在維基上張貼任何內容。

## 安裝

### Claude Code

```bash
git clone https://github.com/<你的帳號>/zhwiki-brfa-review.git
mkdir -p ~/.claude/skills
cp -r zhwiki-brfa-review/skills/zhwiki-brfa-review ~/.claude/skills/
```

只想在單一專案使用，就改放到專案的 `.claude/skills/` 底下。

### Claude.ai

把 `skills/zhwiki-brfa-review` 資料夾壓縮成 zip，再到 Claude 的技能設定上傳。是否開放上傳，取決於組織設定。

## 使用

貼上申請頁網址並要求審核，例如：

> 幫我審核 https://zh.wikipedia.org/wiki/Wikipedia:机器人/申请/Example-bot/1

## 結構

```
skills/zhwiki-brfa-review/SKILL.md   # skill 本體
```

## 注意

skill 內的方針摘要只是方便對照的快照。每次審核時，Claude 會重新讀取方針原文，並以原文為準。
