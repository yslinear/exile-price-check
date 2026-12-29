# 查詢條件

目錄：[名稱](#名稱) · [篩選條件](#篩選條件) · [常用詞綴 ID](#常用詞綴-id) · [查其他詞綴](#查其他詞綴) · [中文名稱轉英文](#中文名稱轉英文)

## 名稱

`name` 和 `type` 直接放在 `query` 底下，與 `filters` 同層。必須與該伺服器的語言完全相同，否則回覆 `Unknown item name`。

```json
{"query":{"status":{"option":"securable"},"name":"Astramentis","type":"Stellar Amulet"},"sort":{"price":"asc"}}
```

- **傳奇**：`name` 是傳奇名稱，`type` 是底材。只填 `name` 也可以。
- **寶石、底材、換界石**：只填 `type`。
- **稀有物品**：不要填名稱，那是隨機產生的。通常也不必限制底材，用部位即可。
- **通貨等可堆疊物品**：不要在這裡搜，改用 [currency.md](currency.md)。

`status`：`securable` 是即刻購買，價格最可信，預設用它。結果太少時改用 `available`，會加入需要當面交易的掛單。

## 篩選條件

```json
"filters":{
  "type_filters":{"filters":{"category":{"option":"weapon.bow"},"rarity":{"option":"rare"},"ilvl":{"min":80},"quality":{"min":20}}},
  "equipment_filters":{"filters":{"pdps":{"min":300}}},
  "misc_filters":{"filters":{"corrupted":{"option":"false"}}}
}
```

| 群組 | 欄位 |
|---|---|
| `type_filters` | `category`、`rarity`（`normal` `magic` `rare` `unique` `nonunique`）、`ilvl`、`quality` |
| `equipment_filters` | `dps` `pdps` `edps` `aps` `crit` `ar`（護甲） `ev`（閃避） `es`（能量護盾） `ward`（符文保護） `block` `spirit` `rune_sockets` |
| `req_filters` | `lvl` `str` `dex` `int` |
| `misc_filters` | `gem_level` `gem_sockets` `corrupted`（已汙染） `mirrored`（已複製） `sanctified`（聖化） `identified` `fractured_item`（破裂）（後五項的值是字串 `"true"`／`"false"`） |
| `map_filters` | `map_tier` 等換界石條件 |

`ar`、`ev`、`es`、`ward`、`spirit` 的條件，以及回傳的 `ar`／`ev`／`es`，都以**最高品質（20%）**計算。先把面板數值換算成 `面板 × 1.2 ÷ (1 + 品質 ÷ 100)`，沒有品質就是 × 1.2，再抓 85～90% 當下限。直接用面板數值會搜到較差的物品，估價就偏低。

`category`：

- 武器：`weapon.bow` `weapon.crossbow` `weapon.spear` `weapon.warstaff`（細杖） `weapon.onemace` `weapon.twomace` `weapon.talisman` `weapon.wand` `weapon.sceptre` `weapon.staff` `weapon.flail` `weapon.dagger` `weapon.claw` `weapon.onesword` `weapon.twosword` `weapon.oneaxe` `weapon.twoaxe`
- 防具：`armour.helmet` `armour.chest` `armour.gloves` `armour.boots` `armour.quiver` `armour.shield` `armour.focus` `armour.buckler`
- 飾品與其他：`accessory.amulet` `accessory.belt` `accessory.ring` `jewel` `flask.life` `flask.mana` `flask.charm` `gem.activegem` `gem.supportgem` `map.waystone` `map.tablet`

## 常用詞綴 ID

兩服共用同一套 ID。`pseudo` 會把所有來源的數值加總（固定詞綴、前後綴、符文），同類物品比較時最準，有就優先使用。

| 意思 | ID |
|---|---|
| 總生命 | `pseudo.pseudo_total_life` |
| 總魔力 | `pseudo.pseudo_total_mana` |
| 總能量護盾（飾品） | `pseudo.pseudo_total_energy_shield` |
| 總元素抗性（火＋冰＋電） | `pseudo.pseudo_total_elemental_resistance` |
| 火／冰／電抗 | `pseudo.pseudo_total_fire_resistance`、`..._cold_...`、`..._lightning_...` |
| 混沌抗性 | `pseudo.pseudo_total_chaos_resistance` |
| 力量／敏捷／智慧 | `pseudo.pseudo_total_strength`、`..._dexterity`、`..._intelligence` |
| 全部能力值 | `pseudo.pseudo_total_all_attributes` |
| 移動速度 | `explicit.stat_2250533757` |
| 空前綴／空後綴的數量 | `pseudo.pseudo_number_of_empty_prefix_mods`／`pseudo.pseudo_number_of_empty_suffix_mods` |
| 物品稀有度 | `explicit.stat_3917489142` |
| 精魂 | `explicit.stat_3981240776` |
| 攻擊速度（武器／其他部位） | `explicit.stat_210067635`／`explicit.stat_681332047` |
| 命中（武器／其他部位） | `explicit.stat_691932474`／`explicit.stat_803737631` |
| 攻擊附加物理傷害（非武器） | `explicit.stat_3032590688` |

**部分（Local）詞綴**：只影響物品本身的詞綴，ID 和同名的全域詞綴不同，選錯就會搜到完全不同的物品。能用 `equipment_filters` 時就用它，例如武器的 DPS、防具的護甲值，可以避開這個問題。

- **適用部位**：武器上的攻速、命中、暴擊率、物理傷害，防具上的護甲、閃避、能量護盾，以及盾牌的格擋。手套和箭袋的攻速、非武器的命中是全域。
- **官方清單只標了一部分**：護甲、閃避、固定值能量護盾、攻速、命中、格擋標有 `(Local)`，以下沒有標：

| 部分詞綴 | ID | 容易混淆的全域詞綴 |
|---|---|---|
| 防具的能量護盾% | `explicit.stat_4015621042` | `explicit.stat_2482852589`（文字多了 `maximum`） |
| 武器的物理傷害% | `explicit.stat_1509134228` | `explicit.stat_1310194496`（文字多了 `Global`） |
| 武器的暴擊率% | `explicit.stat_2375316951` | `explicit.stat_587431675`（文字完全相同） |

抗性等 `pseudo` 條件的數值是加總：火抗 30、冰抗 25 的物品，總元素抗性是 55。

## 查其他詞綴

國際服清單是純英文，可以直接 `grep`。中文詞綴先轉成遊戲的英文用語，再用關鍵字找：

```sh
SKILL_DIR='<這個 skill 的資料夾>'
C="${TMPDIR:-/tmp}/exile-price-check"; mkdir -p "$C" && cd "$C" || exit 1   # 清單較大，共用快取
[ -s stats.json ] || { curl -f -K "$SKILL_DIR/assets/curl.conf" -o "stats.$$" https://www.pathofexile.com/api/trade2/data/stats && mv "stats.$$" stats.json; }
grep -oE '"id":"explicit[^"]*","text":"[^"]*Level of all[^"]*"' stats.json | head -20
```

下載完整才改名成快取檔，避免把錯誤訊息或下載到一半的檔案當成清單。改版後找不到新詞綴時，刪掉 `stats.json` 再下載一次。

`#` 代表數值。把 `explicit` 換成 `implicit`（固定）、`enchant`（附魔）、`rune`（符文）可以找其他來源。`explicit` 的搜尋結果已包含破裂和褻瀆詞綴，所以這兩種也用 `explicit` 的 ID 搜，樣本才夠多。

- 有多個文字相同的 ID 時，全部放進「至少符合一項」的群組：`{"type":"count","value":{"min":1},"filters":[…]}`。
- 「減少」類詞綴可能以 `reduced` 或負值的 `increased` 記錄，找不到其中一種就試另一種。
- 有約 2,400 個 ID 只在國際服存在。查台服回覆 `Unknown stat provided` 時就是這種情況，拿掉該條件並說明。
- 查完看回傳掛單的詞綴文字，確認和使用者的詞綴是同一種。

## 中文名稱轉英文

兩種情況需要：中文的傳奇或底材名稱要查國際服，或是要查可堆疊物品的內部代碼（兩服都要）。先查對照檔，不要自己翻譯，因為很多官方譯名和英文無關（「貪慾之記」是 Andvarius）：

```sh
SKILL_DIR='<這個 skill 的資料夾>'
C="${TMPDIR:-/tmp}/exile-price-check"; mkdir -p "$C" && cd "$C" || exit 1   # 清單較大，共用快取
[ -s names.json ] || { curl -f -K "$SKILL_DIR/assets/curl.conf" -o "names.$$" https://poe2db.tw/json/autocompletecb_tw.json && mv "names.$$" names.json; }
grep -oE '"label":"貪慾之記","value":"[^"]*"' names.json
```

`value` 的底線換成空格就是英文名稱。

玩家常用簡稱或記錯字（「機會預兆」的正式名稱是「機會之兆」）。完整名稱找不到時，改用關鍵字列出候選，例如 `grep -oE '"label":"[^"]*機會[^"]*","value":"[^"]*"' names.json`。挑出最符合的，並在回答寫出正式名稱；有兩個以上都說得通時，先問使用者。

反過來，英文名稱要查台服時，用 `grep` 找 `"value":"Andvarius"` 前面的 `label`。

這是社群網站 poe2db 的資料，不是官方的，少數名稱會缺漏。找不到時，用 `rarity` 設為 `unique` 加上部位和物品的詞綴搜尋，從結果取得名稱。
