# exile-price-check

**English** | [繁體中文](README.zh-TW.md)

An agent skill that looks up Path of Exile 2 item prices on the international and Taiwan servers. Paste an item and ask "how much is this worth?"

- Uses data from the official trade sites to report current listing prices, the search conditions used, and a suggested asking price
- Accepts item text in English or Traditional Chinese
- Treats each league as its own market and converts prices with that league's official exchange rates
- Needs no login, API key, or package installation, only the system's `curl` and basic text tools

## Installation

Pick one of the following.

**Plugin marketplace**: run this in Claude Code (2.1.275 or later):

```
/plugin install exile-price-check --marketplace yslinear/exile-price-check
```

If your app has an "Add marketplace" screen, enter `yslinear/exile-price-check` as the URL, sync, then install the plugin.

**Direct download**: macOS, Linux, or Windows (Git Bash):

```sh
git clone https://github.com/yslinear/exile-price-check.git ~/.claude/skills/exile-price-check
```

Windows (PowerShell):

```powershell
git clone https://github.com/yslinear/exile-price-check.git "$HOME\.claude\skills\exile-price-check"
```

## Usage

In game, hover over an item and press `Ctrl+C` (`Cmd+C` on Mac) to copy it, then paste it into the chat:

```
How much is this worth?
<paste the item>
```

You can also just ask:

- "How much is Andvarius right now?"
- "What should I list this for in the hardcore league?"
- "How many Exalted Orbs is an Orb of Annulment worth?"

**The default is the current challenge league on the international server.** The international client also supports Traditional Chinese, so the server cannot be told from the item text. To check the Taiwan server, say so. If you mostly play there, add a line such as "Use the Taiwan server for PoE2 price checks" to `~/.claude/CLAUDE.md`.

## Limitations

- Gear, uniques, and gems show listing prices, not sold prices. Currency and other stackable items show traded prices from the official currency exchange.
- The trade sites have rate limits, shared with your own browsing. Too many searches in a short time means waiting anywhere from a few minutes to half an hour.
- Result links only open when you are logged in to your game account.
- Gear in Solo Self-Found (SSF), Early Access, and private leagues cannot be priced.
- Exchange rates and stackable item prices come from the last full hour, not this exact moment.

## Resources used

### External services

**Yes, this skill has to connect to external sites to look up prices.** None of them need an account, API key, or cookie, and they are only contacted during a price check.

| Site | Type | What it provides |
|---|---|---|
| `web.poecdn.com`, `webtw.poecdn.com` | Official | Hourly currency exchange volumes, used for exchange rates and stackable item prices |
| `www.pathofexile.com` | Official trade site (international) | League list, listing prices, English modifier list |
| `pathofexile.tw` | Official trade site (Taiwan) | League list, listing prices |
| [`poe2db.tw`](https://poe2db.tw/us/) | Third-party community site | Chinese and English item names, item codes |

All prices and exchange rates come from official sources. The third-party site poe2db is only used to match names and item codes.

### Data sent and stored

- **Sent to the trade sites**: search conditions, such as item slot, modifier IDs, minimum values, and unique names. The item text you paste is never sent as is.
- **Sent to the currency exchange API**: only the hour requested. The full data for that hour is downloaded and filtered on your computer.
- **Sent to poe2db.tw**: the name list is downloaded whole and matched on your computer. Looking up the code of a rune, omen, or similar item opens that item's page.
- As with normal browsing, these sites can see your IP address.
- **Stored on your computer**: query files, responses, and downloaded lists, all in the system's temporary folder. There are no other settings or logs.
- The items you paste and the results are processed by the AI assistant you use, under that service's privacy policy.

### System tools

Only tools that come with the system are used. Nothing is installed, and no external programs are downloaded or run:

- macOS, Linux, Windows (Git Bash): `curl` and basic text tools such as `grep`, `sed`, `awk`, and `od`
- Windows (PowerShell): `curl.exe` and built-in PowerShell commands

### Project contents

| File | Purpose |
|---|---|
| `SKILL.md` | The price check workflow |
| `references/` | Leagues, search conditions, exchange rates, PowerShell commands |
| `assets/curl.conf` | Shared `curl` settings |
| `evals/` | Test cases, not used during price checks |
| `.claude-plugin/` | Plugin and marketplace settings that let Claude install from this repo |

The project contains no game files, images, or third-party code. `references/query.md` lists a few common modifier IDs taken from the official trade site, and `references/currency.md` lists the codes of 11 common currencies, compiled from official trade site and currency exchange data.

The skill's instructions are written in Traditional Chinese, but it answers in the language you use.

## License

[MIT](LICENSE). This project isn't affiliated with or endorsed by Grinding Gear Games or Garena in any way.
