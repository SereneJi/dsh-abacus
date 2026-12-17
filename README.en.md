# dsh-abacus (算盘)

English | [中文](README.md)

dsh-abacus is a token usage plugin for DeepSeek Harness (DSH). It records the tokens consumed by model calls, groups them by local date, provider and model, and shows the totals in the sidebar, below the input box and on a settings page. It can also convert usage into money using a price list, query provider balances and subscription quotas, and remind you when your balance or quota is running low.

## What you see

| Where | What it shows |
| --- | --- |
| Bottom of the sidebar | Today's usage; click to see the breakdown by provider and model |
| Below the input box | Total tokens for the current chat; click to see that chat's breakdown by provider and model |
| Settings → Usage stats | Four tabs: Usage, Cost, Account, Settings |

<p align="center">
  <a href="preview/foot.png"><img src="preview/foot.png" alt="Today's usage card in the sidebar" height="170"></a>
  &nbsp;&nbsp;
  <a href="preview/usage.png"><img src="preview/usage.png" alt="Usage tab" height="170"></a>
  &nbsp;&nbsp;
  <a href="preview/cost.png"><img src="preview/cost.png" alt="Cost tab" height="170"></a>
  &nbsp;&nbsp;
  <a href="preview/account.png"><img src="preview/account.png" alt="Account tab" height="170"></a>
</p>

<p align="center"><sub>Click an image to open the full-size screenshot</sub></p>

## Installation

Requires DSH 0.2.0-rc.2 or later. Works in the web GUI and the desktop client.

```bash
dsh plugin --profile desktop add git+https://github.com/SereneJi/dsh-abacus.git
```

Set `--profile` to the profile you use: `desktop` for the desktop client, usually `web` for `dsh web`. Restart DSH once after installing. The plugin is under **Settings → Usage stats**.

To uninstall it:

```bash
dsh plugin --profile desktop remove dsh-abacus
```

## Usage

### Viewing usage

- The card at the bottom of the sidebar shows today's usage. Click it to see today's breakdown by provider and model. A red dot appears next to a provider that has triggered a low-quota reminder.
- The pill below the input box shows the current chat's total tokens. Click it to see that chat's breakdown by provider and model. The breakdown only covers chats that ran after the plugin was enabled; earlier chats have a total only.
- **Settings → Usage stats → Usage**: select Today, Last 7 days, Last 30 days, All or a custom date range to see total tokens, input, output, cache read, cache write (shown when there is any) and calls, along with the breakdown by provider and model.
- The chart below shows usage by day; select Today or a single day and it switches to by hour. The vertical axis is relative: the tallest bar is the peak in the selected range, and the chart labels that peak at its top right. Hover over a bar to see the usage and call count for that day or hour. The chart goes back at most 366 days.

### Cost

The **Cost** tab converts usage in the selected date range into CNY using the price list. You can narrow it to a single provider or model. It shows the converted amount, billed tokens, unpriced tokens, a cost breakdown by provider and model, and a daily cost chart (by hour for a single day).

The amount is an estimate at list prices, not an actual bill: discounts, subscription plans and reseller markups are not included. Prices for DeepSeek's official models are built in. For those models, weekday hours 09:00–12:00 and 14:00–18:00 are billed at twice the normal rate, while weekends and Chinese public holidays use the off-peak rate all day. Peak hours follow the local time of your machine. The built-in price list and holiday calendar update automatically.

Models with no price are marked "Unpriced", listed separately and left out of the total. You can edit the price list on the **Settings** tab: each row has a model name, input price, output price, cache-read price and cache-write price, all in CNY per million tokens, plus an optional effective date. After you edit the price list, past calls are recalculated at the new prices too. To change a price only from a certain day onward, add another row for the same model and enter that effective date. A cache-write price left blank counts as 0. Prices you add yourself are used exactly as entered, with no peak or off-peak distinction.

### Checking balances and plans

The **Account** tab shows each provider's balance and, for its plan, the used percentage and reset time of the 5-hour, weekly and monthly windows. Only the windows the provider reports are shown.

These figures come directly from the provider's API, so add an API key for the provider under **Settings → Models** first. Providers you sign into with an account, non-official addresses and providers without such an endpoint cannot be queried; they are listed under "Providers that cannot be queried", with the reason. Click "Fetch now" at the top right to refresh immediately.

Built-in balance queries cover DeepSeek, Moonshot, OpenRouter, SiliconFlow and ZenMux; plan queries cover OpenCode Go, Kimi For Coding, Z.ai, MiniMax and OpenAI Codex. The hint at the bottom of the Account tab has the current list.

### Low-quota reminders

On the **Settings** tab, set a threshold for the balance and for what is left in the 5-hour, weekly and monthly windows. Enter 0 to turn that reminder off.

When a value falls below its threshold, a red dot appears next to the provider on the sidebar card and on the Account tab. The comparison is strictly "below": a value equal to the threshold does not trigger, and providers with no figure available are never marked. Reminders are only marks in the interface; nothing pops up or makes a sound.

### Backfilling past usage

The plugin itself only records calls made while it is running. On first start, it automatically backfills usage from the DSH sessions already saved on this machine. If you turned the plugin off for a while, click "Scan again" at the bottom of the **Settings** tab. Backfilled usage is recorded on the date the call actually happened. Only sessions whose DSH logs are still there can be recovered.

### Settings

Every setting on the **Settings** tab maps to a key in `$DSH_HOME/abacus/config.json` (`$DSH_HOME` defaults to `~/.dsh`).

| Key | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Master switch; when off, no usage is recorded and the interface is hidden |
| `pollIntervalSec` | `60` | How often the interface refreshes usage, 5–600 seconds |
| `probeEnabled` | `true` | Whether to query balances and plans |
| `probeIntervalSec` | `300` | How often balances and plans are queried, 60–3600 seconds |
| `alertEnabled` | `true` | Master switch for low-quota reminders |
| `alertBalanceBelow` | `0` | Remind when the balance is below this amount; 0 turns it off |
| `alertWindow5h` | `0` | Remind when the 5-hour window has less than this percentage left; 0 turns it off |
| `alertWindowWeek` | `0` | Remind when the weekly window has less than this percentage left; 0 turns it off |
| `alertWindowMonth` | `0` | Remind when the monthly window has less than this percentage left; 0 turns it off |
| `prices` | `{}` | Custom price list; models not listed use the built-in price list |

The `prices` format (model name → price per million tokens in CNY):

```json
"prices": {
  "my-model": { "input": 2, "output": 8, "cacheRead": 0.04, "cacheWrite": 2, "from": "2026-10-01" }
}
```

`from` is optional and takes the form `YYYY-MM-DD`; the price applies from that day onward, or from the earliest date when omitted.

### Where data is stored

| File | Contents |
| --- | --- |
| `$DSH_HOME/abacus/usage.json` | Usage ledger |
| `$DSH_HOME/abacus/providers.json` | Latest balances and plans fetched |
| `$DSH_HOME/abacus/upstream.json` | Price list and holiday calendar fetched from the web |
| `$DSH_HOME/abacus/config.json` | Settings |

The usage ledger is never trimmed by age or size. API keys are kept by DSH's own credential service; the plugin only reads them on the host and never sends them to the browser.

## Development and license

- Maintainer notes: [DEVELOPMENT.md](DEVELOPMENT.md) covers data sources, code layout, the HTTP API and tests.
- License: MIT, see [LICENSE](LICENSE).
