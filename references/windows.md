# 只有 PowerShell 時

先確認是否真的需要：Windows 上的 Claude Code 若使用 Git Bash，SKILL.md 的指令可以直接用。

和 Bash 版的差別：

- 要寫 `curl.exe`。Windows PowerShell 5.1 的 `curl` 是另一個指令的別名，參數不相容。
- 查詢 JSON 要存成不含 BOM 的 UTF-8。不要用 `Out-File` 或 `>`，5.1 版會存成 UTF-16，伺服器讀不懂；下面用的 `WriteAllText` 沒有這個問題。
- 讀檔要加 `-Encoding UTF8`，否則中文會變亂碼。

變數不會保留到下一次執行，所以每段都要重設 `$SkillDir`。

## 搜尋

```powershell
[Console]::OutputEncoding = [Text.Encoding]::UTF8
$SkillDir = '<這個 skill 的資料夾>'
$W = Join-Path $env:TEMP "exile-price-check-$([guid]::NewGuid())"; New-Item -ItemType Directory -Force $W | Out-Null; Set-Location $W
$Site = 'https://www.pathofexile.com'
$Leagues = @((curl.exe -K "$SkillDir\assets\curl.conf" "$Site/api/trade2/data/leagues" | Out-String | ConvertFrom-Json).result.id)
if (!$Leagues) { '拿不到聯盟名單，可能正在限流'; return }
$Leagues
$League = [uri]::EscapeDataString($Leagues[0])   # 目前的挑戰聯盟；其他聯盟的選法見 leagues.md

[IO.File]::WriteAllText("$W\q.json", @'
<查詢 JSON，寫法同 SKILL.md>
'@)

curl.exe -K "$SkillDir\assets\curl.conf" -D head.txt -d '@q.json' -o found.json "$Site/api/trade2/search/poe2/$League"
if ($LASTEXITCODE -ne 0) { "搜尋失敗：curl $LASTEXITCODE"; return }
$r = Get-Content found.json -Raw -Encoding UTF8 | ConvertFrom-Json
"total: $($r.total)  error: $($r.error.message)"; Select-String '^retry-after' head.txt | ForEach-Object Line
if ($r.result) {
  $h = ($r.result | Select-Object -First 10) -join ','
  curl.exe -K "$SkillDir\assets\curl.conf" -o items.json "$Site/api/trade2/fetch/${h}?query=$($r.id)&realm=poe2"
  $f = if ($LASTEXITCODE -eq 0) { Get-Content items.json -Raw -Encoding UTF8 | ConvertFrom-Json }
  if (!$f.result) { "取得明細失敗：curl $LASTEXITCODE $($f.error.message)" }
  $f.result | Where-Object { $_ } | ForEach-Object {
    $i = $_.item; $x = $i.extended
    "== $($_.listing.price.amount) $($_.listing.price.currency) | $($i.name) $($i.typeLine) | ilvl $($i.ilvl) | corrupted $($i.corrupted) mirrored $($i.mirrored) | pdps $($x.pdps) edps $($x.edps) dps $($x.dps) | ar $($x.ar) ev $($x.ev) es $($x.es) | $($_.listing.indexed)"
    $i.PSObject.Properties | Where-Object { $_.Name -like '*Mods' } | ForEach-Object { $n = $_.Name; $_.Value | ForEach-Object { "$n $(if ($_ -is [string]) { $_ } else { "$($_.description) [$($_.hash -replace '^stat\.')] $(($_.mods.magnitudes | Where-Object { $_ } | ForEach-Object { "$($_.min)~$($_.max)" }) -join ' ')" })" } }
  }
}
if ($r.id) { "$Site/trade2/search/poe2/$League/$($r.id)" }
```

## 查詞綴 ID 與中文名稱

```powershell
[Console]::OutputEncoding = [Text.Encoding]::UTF8
$SkillDir = '<這個 skill 的資料夾>'
$C = Join-Path $env:TEMP 'exile-price-check'; New-Item -ItemType Directory -Force $C | Out-Null; Set-Location $C
function Get-List($File, $Url) {   # 下載完整才改名，避免留下壞掉的快取
  if (!(Test-Path $File)) { curl.exe -f -K "$SkillDir\assets\curl.conf" -o "$File.$PID" $Url; if ($LASTEXITCODE -eq 0) { Move-Item -Force "$File.$PID" $File } }
  Get-Content $File -Raw -Encoding UTF8 | ConvertFrom-Json
}
# 詞綴 ID
(Get-List stats.json 'https://www.pathofexile.com/api/trade2/data/stats').result.entries | Where-Object { $_.id -like 'explicit*' -and $_.text -like '*Level of all*' } | Select-Object -First 20 | ForEach-Object { "$($_.id)  $($_.text)" }
# 中文名稱轉英文（括號不能省，5.1 版才會逐筆篩選）
(Get-List names.json 'https://poe2db.tw/json/autocompletecb_tw.json') | Where-Object { $_.label -eq '貪慾之記' } | ForEach-Object { $_.value }
# 物品內部代碼，取最後一段
curl.exe -K "$SkillDir\assets\curl.conf" 'https://poe2db.tw/us/Omen_of_Chance' | Select-String -AllMatches 'Metadata/Items/[A-Za-z0-9/_]+' | ForEach-Object { $_.Matches | ForEach-Object { $_.Value } } | Sort-Object -Unique
```

## 匯率與可堆疊物品

說明見 [currency.md](currency.md)。台服的 `$Site`、`$Cdn` 要成對換成 `https://pathofexile.tw` 和 `https://webtw.poecdn.com`。已經知道聯盟名稱時，直接填 `$Name = '…'`，不必再抓名單。

```powershell
[Console]::OutputEncoding = [Text.Encoding]::UTF8
$SkillDir = '<這個 skill 的資料夾>'
$Site = 'https://www.pathofexile.com'; $Cdn = 'https://web.poecdn.com'
$Name = @((curl.exe -K "$SkillDir\assets\curl.conf" "$Site/api/trade2/data/leagues" | Out-String | ConvertFrom-Json).result.id | Where-Object { $_ })[0]   # 目前的挑戰聯盟
if (!$Name) { '拿不到聯盟名單，可能正在限流'; return }
$Hours = 1   # 要加總幾個小時；成交量太少時改成 6
$Start = 1   # 從幾小時前開始往前抓；看漲跌時改成 24、72、168
$Items = 'CurrencyModValues', 'CurrencyRerollRare'   # 前兩個是匯率，其他物品的內部代碼加在後面
$Base = 'CurrencyModValues', 'CurrencyAddModToRare', 'CurrencyRerollRare'
$W = Join-Path $env:TEMP "exile-price-check-$([guid]::NewGuid())"; New-Item -ItemType Directory -Force $W | Out-Null; Set-Location $W
$Now = [math]::Floor([DateTimeOffset]::UtcNow.ToUnixTimeSeconds() / 3600); $got = 0; $sum = @{}
for ($n = $Start; $got -lt $Hours -and $n -le $Start + $Hours + 1; $n++) {
  curl.exe -f -K "$SkillDir\assets\curl.conf" -o "ex$n.json" "$Cdn/api/currency-exchange/poe2/$(($Now - $n) * 3600)"
  if ($LASTEXITCODE -ne 0) { continue }
  $got++
  foreach ($m in (Get-Content "ex$n.json" -Raw -Encoding UTF8 | ConvertFrom-Json).markets) {
    if ($m.league -ne $Name) { continue }
    $p = @($m.volume_traded.PSObject.Properties | ForEach-Object { [pscustomobject]@{ Id = ($_.Name -split '/')[-1]; Vol = [double]$_.Value } })
    if ($p.Count -ne 2) { continue }
    foreach ($x in @(@($p[0], $p[1]), @($p[1], $p[0]))) {
      if ($Items -contains $x[0].Id -and $Base -contains $x[1].Id) {
        $k = "$($x[0].Id) $($x[1].Id)"
        if (!$sum[$k]) { $sum[$k] = @(0.0, 0.0) }
        $sum[$k][0] += $x[0].Vol; $sum[$k][1] += $x[1].Vol
      }
    }
  }
}
if (!$got) { '拿不到通貨交易所資料'; return }
"取得 $got 小時的資料"
$sum.GetEnumerator() | Where-Object { $_.Value[0] -gt 0 -and $_.Value[1] -gt 0 } | ForEach-Object {
  $a, $b = $_.Key -split ' '; "1 $a = $(($_.Value[1] / $_.Value[0]).ToString('G4', [cultureinfo]::InvariantCulture)) $b ($($_.Value[0]) traded for $($_.Value[1]))"
}
```
