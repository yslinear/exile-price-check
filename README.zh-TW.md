# exile-price-check

[English](README.md) | **繁體中文**

查詢《流亡黯道 2》（Path of Exile 2）物品價格的 agent skill，支援國際服與台服。貼上物品、問「這個值多少」就能用。

- 用官方交易網站的資料，回報目前掛單價、搜尋條件和建議掛價
- 可貼中文或英文物品文字
- 區分各聯盟的市場，並用該聯盟的官方匯率換算
- 不需登入、API key，也不用安裝套件，只用系統內建的 `curl` 和基本文字工具

## 安裝

以下方法選一種就好。

**外掛市集**：在 Claude Code 輸入（需 2.1.275 以上）：

```
/plugin install exile-price-check --marketplace yslinear/exile-price-check
```

在有「新增市集」的介面，網址填 `yslinear/exile-price-check`，同步後再安裝外掛。

**直接下載**：macOS、Linux、Windows（Git Bash）：

```sh
git clone https://github.com/yslinear/exile-price-check.git ~/.claude/skills/exile-price-check
```

Windows（PowerShell）：

```powershell
git clone https://github.com/yslinear/exile-price-check.git "$HOME\.claude\skills\exile-price-check"
```

## 使用

在遊戲中對物品按 `Ctrl+C`（Mac 為 `Cmd+C`）複製，然後貼到對話：

```
這個值多少？
<貼上物品>
```

也可以直接問：

- 「台服 貪慾之記 多少錢？」
- 「這件在專家聯盟要掛多少？」
- 「無效石現在換多少崇高石？」

**預設查國際服目前的挑戰聯盟**，因為國際服也有繁體中文，無法從物品文字判斷伺服器。查台服請說「台服」。常玩台服的話，在 `~/.claude/CLAUDE.md` 加一行「PoE2 查價預設查台服」。

## 限制

- 裝備、傳奇、寶石查到的是掛單價，不是成交價；通貨等可堆疊物品則是官方通貨交易所的成交價。
- 交易網站有流量限制，和你自己瀏覽網站共用。短時間查太多次，需要等待幾分鐘到半小時。
- 結果連結要登入遊戲帳號才能開啟。
- 自力（SSF）、搶先體驗和私人聯盟的裝備查不到價格。
- 匯率和可堆疊物品的價格來自上一個完整的小時，不是當下這一刻的報價。

## 使用的資源

### 外部服務

**有，這個 skill 需要連線到外部網站才能查價。** 全部不需帳號、API key 或 cookie，只在查價時連線。

| 網站 | 性質 | 取得什麼 |
|---|---|---|
| `web.poecdn.com`、`webtw.poecdn.com` | 官方 | 通貨交易所每小時成交量，用來算匯率和可堆疊物品價格 |
| `www.pathofexile.com` | 官方交易網站（國際服） | 聯盟名單、掛單價、英文詞綴清單 |
| `pathofexile.tw` | 官方交易網站（台服） | 聯盟名單、掛單價 |
| [`poe2db.tw`](https://poe2db.tw/tw/) | 第三方社群網站 | 中英文物品名稱、物品代碼 |

價格和匯率全部來自官方；第三方的 poe2db 只用來對照名稱。

### 送出與儲存的資料

- **送給交易網站**：搜尋條件，例如部位、詞綴 ID、數值下限、傳奇名稱。不會送出你貼上的物品原文。
- **送給通貨交易所 API**：只有時間。下載該小時的全部資料後，在你的電腦上篩選。
- **送給 poe2db.tw**：名稱對照表是整份下載後在你的電腦上比對；查符文、預兆等物品的代碼時，會開啟該物品的頁面。
- 和一般瀏覽網站一樣，這些網站會看到你的 IP 位址。
- **存在你的電腦**：查詢檔、回應和下載的清單，都放在系統暫存資料夾。沒有其他設定檔或紀錄。
- 你貼上的物品和查詢結果會由你使用的 AI 助理處理，適用該服務的隱私政策。

### 系統工具

只使用系統內建的工具，不會安裝套件，也不會下載或執行外部程式：

- macOS、Linux、Windows（Git Bash）：`curl` 和 `grep`、`sed`、`awk`、`od` 等基本文字工具
- Windows（PowerShell）：`curl.exe` 和 PowerShell 內建指令

### 專案內容

| 檔案 | 用途 |
|---|---|
| `SKILL.md` | 查價流程 |
| `references/` | 聯盟、查詢條件、匯率、PowerShell 寫法 |
| `assets/curl.conf` | `curl` 共用設定 |
| `evals/` | 測試案例，查價時不會用到 |
| `.claude-plugin/` | 外掛與市集的設定，讓 Claude 能從這個 repo 安裝 |

專案沒有內附遊戲檔案、圖片或第三方程式碼。`references/query.md` 列出少量常用詞綴 ID，取自官方交易網站；`references/currency.md` 列出 11 種常用通貨的代碼，整理自官方交易網站和通貨交易所的資料。

## 授權

[MIT](LICENSE)。本專案與 Grinding Gear Games、Garena 無關，也未獲其認可。

This product isn't affiliated with or endorsed by Grinding Gear Games in any way.
