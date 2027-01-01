# Polymarket BTC Quant Research Terminal

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/polymarket-quant-terminal-astra

A research terminal walks through ten formulas for a 20-second Polymarket BTC share strategy, including order-book imbalance, regression, and risk panels.

| | |
|---|---|
| Model | [GPT-6.3 Astra](../README.md) |
| Category | [Interfaces & web](https://www.evalcases.com/categories/interface) |
| Tags | Python |
| Author | [@ZJPG123](https://x.com/ZJPG123) |
| Original post | 13k views · 100 likes · 23 reposts · 128 bookmarks · 4 replies (as of 2027-01-01) |

## Prompt

```text
用 Python 实现这 10 个公式。按时间顺序重放 Polymarket BTC 短周期市场的份额成交和订单簿更新，不使用未来数据。

估计 BTC 短周期份额中间价在 20 秒内上涨的概率。只有在扣除成本后的期望值超过自适应阈值时，才入场。

对符合条件的交易使用半 Kelly 公式确定仓位，并用预期尾部损失限制敞口。

用前 3 个月的数据训练。冻结参数，用第 4 个月的数据测试。

每次将窗口向前滑动一个月，直到得到 9 组样本外结果。

计入手续费、执行延迟，以及订单簿各价位上的可成交量。

报告月度收益、交易次数和最大回撤。

然后从每个测试月中剔除表现最好的那一天，重新计算全部 9 个月的收益。

到早上，你就能看到 9 个月的收益中，有多少来自区区 9 天。
```

## Output

[![Polymarket BTC Quant Research Terminal — watch on EvalCases](https://files.evalcases.com/cases/polymarket-quant-terminal-astra/x-poster-491839038b1b.jpg)](https://www.evalcases.com/cases/polymarket-quant-terminal-astra)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/polymarket-quant-terminal-astra)

**Note:** Via @ZJPG123 on X. The post says the ten formulas were given to GPT-6.3 Astra to build a quantitative system in Python.

---
[Original post](https://x.com/ZJPG123/status/2136197724185714848) by @ZJPG123 · added to EvalCases on 2026-12-26 · [View on evalcases.com](https://www.evalcases.com/cases/polymarket-quant-terminal-astra)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-gpt-6-3-astra-cases/issues/new)._
