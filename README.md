# dsh-abacus（算盘）

[English](README.en.md) | 中文

dsh-abacus 是 DeepSeek Harness（DSH）的用量统计插件。它记录模型调用消耗的 tokens，按本机日期、供应商和模型汇总，显示在侧边栏、输入框下方和设置页里。它还能按价目表把用量折算成金额，查询供应商的余额与套餐，并在余量偏低时提醒你。

## 界面

| 位置 | 显示内容 |
| --- | --- |
| 侧边栏左下角 | 今日用量；点开后按供应商、模型列出明细 |
| 输入框下方 | 本次对话的 token 总数；点开看这段对话的分供应商、分模型明细 |
| 设置 → 用量统计 | 用量、金额、账户、设置四个标签页 |

<p align="center">
  <a href="preview/foot.png"><img src="preview/foot.png" alt="侧边栏的今日用量卡片" height="170"></a>
  &nbsp;&nbsp;
  <a href="preview/usage.png"><img src="preview/usage.png" alt="用量页" height="170"></a>
  &nbsp;&nbsp;
  <a href="preview/cost.png"><img src="preview/cost.png" alt="金额页" height="170"></a>
  &nbsp;&nbsp;
  <a href="preview/account.png"><img src="preview/account.png" alt="账户页" height="170"></a>
</p>

<p align="center"><sub>点击图片查看原图</sub></p>

## 安装

需要 DSH 0.2.0-rc.2 或更高版本，Web 界面和桌面客户端都能用。

```bash
dsh plugin --profile desktop add git+https://github.com/SereneJi/dsh-abacus.git
```

`--profile` 填你在用的 profile：桌面客户端是 `desktop`，`dsh web` 一般是 `web`。装好后重启一次 DSH，入口在 **设置 → 用量统计**。

卸载：

```bash
dsh plugin --profile desktop remove dsh-abacus
```

## 使用

### 看用量

- 侧边栏左下角的卡片显示今日用量。点开卡片，可以按供应商、模型看今日明细；触发余量提醒的供应商旁会有红点。
- 输入框下方的胶囊显示当前对话的 token 总数，点开能看这段对话的分供应商、分模型明细。明细只对启用插件之后的对话有效，更早的对话只有总量。
- **设置 → 用量统计 → 用量**：选今天、近 7 天、近 30 天、全部或自定义日期，查看所选范围内的总 tokens、输入、输出、缓存读、缓存写（有数据时才显示）和调用次数，以及各供应商与模型的明细。
- 下方柱状图按天显示用量，选「今天」或具体某一天时改为按小时显示。纵轴是相对刻度，最高的一根是所选范围内的峰值，卡片右上角会标出峰值；鼠标停在柱子上能看到对应的用量和调用次数。图表最多回溯 366 天。

### 看金额

**金额**标签页把所选日期范围内的用量按价目表折算成人民币，可以只看某个供应商或某个模型。页面显示折算金额、计费 tokens、未定价 tokens，以及按供应商和模型的金额明细、每日金额柱状图（单日按小时）。

金额是标准价折算的参考值，不含折扣、套餐和中转加价，不是实际账单。内置了 DeepSeek 官方模型的价格，其中工作日 9:00–12:00、14:00–18:00 按两倍计费，周末和中国法定节假日全天按空闲价；高峰时段按本机时间判断。内置价目表和节假日表会自动更新。

没有定价的模型会被标为「未定价」，单独列出，不计入合计。可以在**设置**标签页编辑价目表：每行填模型名、输入价、输出价、缓存读和缓存写，单位都是元/百万 token，还可以填生效日期。修改价目表后，历史调用的金额也会按新价格重新折算；如果只是从某天起调价，给同一模型再加一行并填上新生效日期。缓存写没有单独填价时按 0 计。自己添加的价格按填写值直接计算，不分高峰和空闲时段。

### 查余额和套餐

**账户**标签页显示供应商的余额，以及套餐的 5 小时、本周、本月窗口已用百分比和重置时间，有哪个窗口就显示哪个。

这些数据直接来自供应商接口，需要先在 **设置 → 模型** 里为对应供应商填好 API Key。用账号登录的供应商、非官方地址或没有这类接口的供应商查不到，会列在「无法查询的供应商」里并写明原因。点右上角「立即查询」可以马上刷新。

内置了 DeepSeek、Moonshot、OpenRouter、SiliconFlow、ZenMux 的余额查询，以及 OpenCode Go、Kimi For Coding、Z.ai、MiniMax、OpenAI Codex 的套餐查询，具体以账户页底部的提示为准。

### 余量提醒

在**设置**标签页填阈值：余额低于多少、5 小时剩余低于多少、本周剩余低于多少、本月剩余低于多少。填 0 表示不提醒该项。

触发后，供应商旁会出现红点，侧边栏卡片和账户页都能看到。判定是严格「低于」，刚好等于阈值不算；没有拿到数字的供应商不会标红点。提醒只是界面上的标记，不弹窗也不发声。

### 补录历史用量

插件平时只记录它运行期间的调用。首次启用时，会自动把 DSH 已经保存在本机的历史会话补录进来；如果中间关过插件，可以到**设置**标签页底部点「重新补录」。补录的用量按调用实际发生的日期入账，只有 DSH 日志还在的会话才能补回。

### 设置项

设置页上的每一项都对应 `$DSH_HOME/abacus/config.json` 里的一个键（`$DSH_HOME` 默认是 `~/.dsh`）。

| 键 | 默认值 | 说明 |
| --- | --- | --- |
| `enabled` | `true` | 总开关；关闭后不记录用量，界面也不显示 |
| `pollIntervalSec` | `60` | 界面刷新用量的间隔，5–600 秒 |
| `probeEnabled` | `true` | 是否查询余额与套餐 |
| `probeIntervalSec` | `300` | 余额与套餐的查询间隔，60–3600 秒 |
| `alertEnabled` | `true` | 余量提醒总开关 |
| `alertBalanceBelow` | `0` | 余额低于该值提醒，0 表示不提醒 |
| `alertWindow5h` | `0` | 5 小时窗口剩余低于该百分比提醒，0 表示不提醒 |
| `alertWindowWeek` | `0` | 本周窗口剩余低于该百分比提醒，0 表示不提醒 |
| `alertWindowMonth` | `0` | 本月窗口剩余低于该百分比提醒，0 表示不提醒 |
| `prices` | `{}` | 自定义价目表；没有列出的模型按内置价目表计算 |

`prices` 的写法（模型名 → 每百万 token 的人民币价格）：

```json
"prices": {
  "my-model": { "input": 2, "output": 8, "cacheRead": 0.04, "cacheWrite": 2, "from": "2026-10-01" }
}
```

`from` 可选，`YYYY-MM-DD`，表示从这天起生效；不填则从最早生效。

### 数据存放位置

| 文件 | 内容 |
| --- | --- |
| `$DSH_HOME/abacus/usage.json` | 用量账本 |
| `$DSH_HOME/abacus/providers.json` | 最近查到的余额与套餐 |
| `$DSH_HOME/abacus/upstream.json` | 从网上取到的价目表与节假日表 |
| `$DSH_HOME/abacus/config.json` | 设置 |

用量账本不会按时间或大小自动清理。API Key 由 DSH 自己的凭据服务保存，插件只在宿主端读取，不会发到浏览器。

## 开发与许可

- 维护者文档：[DEVELOPMENT.md](DEVELOPMENT.md)，包括数据来源、代码结构、接口和测试。
- 许可证：MIT，见 [LICENSE](LICENSE)。
