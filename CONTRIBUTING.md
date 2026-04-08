# Contributing to Awesome Factor Investing

## Most Valuable Contributions

- **Updated factor performance data** — Out-of-sample performance for 2020–2026 with methodology (which factor definition, data source, universe). Academic rigor required.
- **International factor implementations** — European, Emerging Market, Japanese factor data from Ken French's international datasets.
- **Factor crowding indicators** — Research on measuring when a factor is overcrowded (and therefore potentially due for reversal).
- **New reproducible implementations** — Factor construction variations and their return impact (e.g., "value defined as P/E vs. P/B vs. EV/EBITDA").
- **Bug fixes to existing code** — Factor implementation details matter enormously; a subtle bug in the formation period calculation can completely change results.

## What We Do Not Accept

- New factors without strong multi-decade, out-of-sample evidence across multiple markets
- Factor timing recommendations ("value is cheap now, rotate into it")
- Code that uses survivorship-biased data without disclosure
- Look-ahead bias in any factor construction script — this is a critical error
- Promotional content for factor ETF providers or systematic funds
- Factors with fewer than 40 years of data or tested in fewer than 3 markets

## The "Factor Zoo" Standard

Harvey, Liu & Zhu (2016) documented 300+ spurious factors. We do NOT add every factor that has appeared in academic papers. New factor proposals must:
1. Have evidence from at least 40 years of US data AND at least 2 other major markets (Asness et al. 2013 standard)
2. Have a credible economic rationale (not pure data mining)
3. Be documented in a peer-reviewed journal (SSRN pre-prints alone are not sufficient)

## Code Quality for Factor Research

Factor implementations must explicitly handle:
- **Look-ahead bias**: Factor signals can only use data available at the signal date
- **Survivorship bias**: Document if the universe is subject to this (most free data is)
- **Formation and holding period**: These must be clearly specified and consistently implemented
- **Transaction costs**: Any performance comparison should note whether costs are included

All factor code must include a comment at the top:
```python
# ⚠️ Data: [source] | Universe: [description] | Survivorship Bias: [Yes/No/Partial]
# Formation Period: [definition] | Holding Period: [definition]
```

## Academic Citation Format

When adding research citations:
```
**Author(s) (Year)**: "Title" — *Journal, Vol(Issue)*, pp. xxx-xxx.
Key finding: One sentence. [Link to paper or SSRN]
```

## Pull Request Process

1. Fork and create a descriptive branch
2. For new factor implementations: include a backtest comparison vs. the market for the same period
3. For academic citations: verify the paper is accessible (SSRN or journal link)
4. For code: explicitly state what data source was used and what the survivorship bias situation is

## Disclosure

If you work for a quant fund, factor ETF provider, or academic institution studying factors, disclose this in your PR. Research from these sources is welcome and valuable — transparency about the relationship is required.
