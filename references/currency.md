# 匯率與可堆疊物品

目錄：[取得資料](#取得資料) · [算匯率](#算匯率) · [其他物品的價格](#其他物品的價格) · [通貨代碼](#通貨代碼)

資料來自 GGG 官方的 [Currency Exchange 公開 API](https://www.pathofexile.com/developer/docs/reference#currencyexchange)：遊戲內通貨交易所每小時的**實際成交量**，不需登入，兩服都有。它和裝備的掛單價不同，是真正成交的比例。

每個伺服器、每個聯盟的匯率差很多，同一天國際服與台服可以差兩倍以上。一定要查物品所在的那個市場，不要沿用別處或記憶中的匯率。

## 取得資料

國際服和台服的 `SITE`、`CDN` 要成對更換：台服是 `https://pathofexile.tw` 和 `https://webtw.poecdn.com`。已經知道聯盟名稱時，直接填 `NAME='…'`，不必再抓名單。

```sh
SKILL_DIR='<這個 skill 的資料夾>'   # 變數不會保留到下一次執行，要重設
W=$(mktemp -d "${TMPDIR:-/tmp}/exile-price-check.XXXXXX") && cd "$W" || exit 1
SITE=https://www.pathofexile.com; CDN=https://web.poecdn.com
NAME=$(curl -K "$SKILL_DIR/assets/curl.conf" "$SITE/api/trade2/data/leagues" | grep -oE '"id":"[^"]*"' | cut -d'"' -f4 | head -1)   # 目前的挑戰聯盟
[ -n "$NAME" ] || { echo "拿不到聯盟名單，可能正在限流"; exit 1; }
HOURS=1   # 要加總幾個小時；成交量太少時改成 6
START=1   # 從幾小時前開始往前抓；看漲跌時改成 24、72、168
NOW=$(date +%s); n=$START; got=0
while [ "$got" -lt "$HOURS" ] && [ "$n" -le $((START + HOURS + 1)) ]; do   # 從上一個完整的小時往前抓；剛過整點時可能還沒產生（404），會自動再往前
  if curl -f -K "$SKILL_DIR/assets/curl.conf" -o "ex$n.json" "$CDN/api/currency-exchange/poe2/$(( (NOW / 3600 - n) * 3600 ))"; then got=$((got + 1)); else rm -f "ex$n.json"; fi
  n=$((n + 1))
done
[ "$got" -gt 0 ] || { echo "拿不到通貨交易所資料"; exit 1; }
echo "取得 $got 小時的資料"
BASE='CurrencyModValues|CurrencyAddModToRare|CurrencyRerollRare'   # 神聖石、崇高石、混沌石
cat ex*.json | grep -oE '"league":"[^"]*","market_id":"[^"]*","market_pair":\[[^]]*\],"volume_traded":\{[^}]*\}' |
  grep -F "\"league\":\"$NAME\"," | grep -oE '"volume_traded".*' > pairs.txt
for ITEM in CurrencyModValues CurrencyRerollRare; do   # 前兩個是匯率，要查其他物品就把內部代碼加在後面
  grep -E "/$ITEM\":[0-9]+,\"[^\"]*/($BASE)\"|/($BASE)\":[0-9]+,\"[^\"]*/$ITEM\"" pairs.txt |
    awk -F'[":,{}]+' -v item="$ITEM" '
      { if ($3 ~ ("/" item "$")) { q = $4; o = $5; v = $6 } else { q = $6; o = $3; v = $4 }
        sub(/.*\//, "", o); Q[o] += q; V[o] += v }
      END { for (o in Q) if (Q[o] > 0 && V[o] > 0) printf "1 %s = %.4g %s (%d traded for %d)\n", item, V[o] / Q[o], o, Q[o], V[o] }'
done
```

檔案每小時約 1～4 MB，只看印出的結果，不要整份讀進對話。

## 算匯率

指令已經把成交總量相除，直接讀結果：

```
1 CurrencyModValues = 200 CurrencyAddModToRare (1000 traded for 200000)
→ 1 神聖石 ≈ 200 崇高石，這段時間成交 1000 顆神聖石（數字是舉例，不是行情）
```

- **同一樣東西有多個交易對**：以成交個數（括號內第一個數字）最多的為準，其他幣別再用匯率換算。直接交易和換算的結果差幾個百分點是正常的；差到一成以上時兩個都告訴使用者，因為換一種幣別付款可能比較划算。
- **沒有使用者要的幣別**：用成交最多的交易對，再透過神聖石匯率換算，並說明是換算來的。
- **成交量太少**（任一邊只有個位數）：把 `HOURS` 改成 6 重跑，讓結果比較穩定。還是很少，就說明只能參考。
- **完全沒有結果**：代表那段時間沒人交易，或代碼不對。掛單換算遇到這種情況時，保留原幣別即可。
- **使用者想囤貨或問漲跌**：另外用 `START` 抓 1、3、7 天前的資料比較，並一起看匯率的變化。只描述已經發生的漲跌，不預測之後的走勢。舊資料官方可能會移除，抓不到就略過。

回答時寫明是「官方通貨交易所，約一小時前的成交價」；加總多個小時就寫「近 N 小時平均」。

## 其他物品的價格

通貨、符文、精髓、預兆、魂核、催化劑、未切割寶石、族裔輔助寶石等可堆疊物品，都直接用上面的方法查：把物品的內部代碼加進 `for ITEM in` 那一行。不要去交易網站搜尋，那裡幾乎沒有這類掛單。

常見通貨看下表。其他物品先照 [query.md](query.md#中文名稱轉英文) 取得 `value`（兩服都需要），再從 poe2db 的物品頁查代碼：

```sh
SKILL_DIR='<這個 skill 的資料夾>'
curl -K "$SKILL_DIR/assets/curl.conf" https://poe2db.tw/us/Omen_of_Chance | grep -oE 'Metadata/Items/[A-Za-z0-9/_]+' | sort -u
```

內部代碼是最後一段（這個例子是 `OmenOnChanceNotDestroy`）。出現多個時全部加進去，有成交紀錄的才會印出結果。使用者只說類別（例如「催化劑」）而沒有指定哪一種時，先問要查哪幾種，因為每種都要各查一次代碼。

## 通貨代碼

「掛單代碼」是交易網站價格上的 `currency`，「內部代碼」用在上面的指令。

| 通貨 | 掛單代碼 | 內部代碼 |
|---|---|---|
| 神聖石 | `divine` | `CurrencyModValues` |
| 崇高石 | `exalted` | `CurrencyAddModToRare` |
| 混沌石 | `chaos` | `CurrencyRerollRare` |
| 無效石 | `annul` | `CurrencyRemoveMod` |
| 富豪石 | `regal` | `CurrencyUpgradeMagicToRare` |
| 點金石 | `alch` | `CurrencyUpgradeToRare` |
| 瓦爾寶珠 | `vaal` | `CurrencyCorrupt` |
| 機會石 | `chance` | `CurrencyUpgradeRandomly` |
| 增幅石 | `aug` | `CurrencyAddModToMagic` |
| 蛻變石 | `transmute` | `CurrencyUpgradeToMagic` |
| 卡蘭德的魔鏡 | `mirror` | `CurrencyDuplicate` |
