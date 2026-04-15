# Awesome Factor Investing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A practical guide to quantitative factor investing — reproducible implementations of the Fama-French models, momentum, quality, and low-volatility factors using Python and free data.

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
![Last Updated](https://img.shields.io/badge/Updated-2026--04-green)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

**Why this list exists**: The academic evidence for factor investing is extensive and publicly accessible, but implementation in Python is scattered across academic notebooks and quant blogs. This list consolidates reproducible factor definitions, free data sources, and working Python code — bridging the gap between academic research and practical application for individual investors.

> **Critical context**: Factors earn a premium over the long run, but with significant drawdown risk and extended periods of underperformance (the "factor zoo" debate is real). Factor investing requires conviction and patience measured in decades, not quarters.

---

## Table of Contents

- [What Is Factor Investing?](#what-is-factor-investing)
- [The Evidence Base: What Actually Works](#the-evidence-base-what-actually-works)
- [Factor Definitions & Data Sources](#factor-definitions--data-sources)
- [Fama-French 3-Factor Model](#fama-french-3-factor-model)
- [Fama-French 5-Factor Model](#fama-french-5-factor-model)
- [Momentum Factor (UMD)](#momentum-factor-umd)
- [Quality Factor](#quality-factor)
- [Low-Volatility Factor](#low-volatility-factor)
- [Building a Multi-Factor Portfolio in Python](#building-a-multi-factor-portfolio-in-python)
- [Factor ETFs: Practical Implementation](#factor-etfs-practical-implementation)
- [Factor Timing: What Not to Do](#factor-timing-what-not-to-do)
- [Academic Resources](#academic-resources)

---

## What Is Factor Investing?

Factor investing is the systematic selection of securities based on specific, academically-documented characteristics ("factors") that have been shown to earn excess returns over the market over long time horizons.

**The Core Claim**: Certain stock characteristics — being cheap (value), small (size), trending up (momentum), high quality (profitability), or low volatility — have historically generated returns above what their market risk alone would predict.

**The Debate**: The existence of factor premiums is well-documented historically. Whether they persist going forward is actively debated:
- Some argue premiums are genuine risk compensation (higher drawdown risk)
- Some argue they are behavioral/structural and will persist
- Some argue they are largely arbitraged away after publication ("factor zoo" critique)

**Practical implication**: Use factors to tilt your portfolio, not to replace a diversified core. Most practitioners allocate 20–40% of equity exposure to factor tilts.

---

## The Evidence Base: What Actually Works

Based on academic research quality (sample size, out-of-sample confirmation, economic rationale):

| Factor | Academic Strength | Live Track Record | Implementation Cost | Our Assessment |
|--------|-----------------|------------------|--------------------|-|
| **Market (Beta)** | Very Strong | ✅ Confirmed | Very Low | Foundation of all investing |
| **Size (Small-Cap)** | Moderate | ⚠️ Mixed post-1981 | Low | Weakened after publication |
| **Value (Cheap)** | Strong | ✅ Confirmed (with caveats) | Low | Underperformed 2007–2021; recovered |
| **Momentum** | Very Strong | ✅ Confirmed globally | Moderate (turnover) | Strongest risk-adjusted factor |
| **Profitability/Quality** | Strong | ✅ Confirmed | Low | Added to FF5; robust |
| **Low Volatility** | Strong | ✅ Confirmed | Low | Anomaly vs. CAPM; persists |
| **Investment (Conservative)** | Moderate | ✅ Confirmed | Low | Part of FF5; less studied |
| **Carry** | Strong (FX/rates) | ✅ Confirmed | Moderate | Mainly for currencies/bonds |

**"Factor Zoo" Warning**: Harvey, Liu & Zhu (2016) documented 300+ factors claimed in academic literature. Most are data mining and don't replicate. Stick with the 5–6 factors with decades of evidence across multiple markets.

---

## Factor Definitions & Data Sources

### Ken French Data Library (Free, Authoritative)

Professor Kenneth French (Dartmouth) maintains the authoritative factor data going back to 1926:
**[mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)**

```python
import pandas as pd
import io
import requests
import zipfile

def load_french_factor_data(factor_set: str = 'F-F_Research_Data_Factors') -> pd.DataFrame:
    """
    Download Fama-French factor data directly from Ken French's library.

    factor_set options:
      'F-F_Research_Data_Factors'         → 3-factor (Mkt, SMB, HML)
      'F-F_Research_Data_5_Factors_2x3'   → 5-factor (adds RMW, CMA)
      'F-F_Momentum_Factor'               → Momentum (UMD)
    """
    base_url = "https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/ftp"
    url = f"{base_url}/{factor_set}_daily_CSV.zip"

    resp = requests.get(url, timeout=30)
    resp.raise_for_status()

    with zipfile.ZipFile(io.BytesIO(resp.content)) as z:
        fname = [n for n in z.namelist() if n.endswith('.CSV')][0]
        with z.open(fname) as f:
            raw = f.read().decode('utf-8', errors='replace')

    # French CSV format has header rows to skip
    lines = raw.split('\n')
    data_start = next(i for i, l in enumerate(lines) if l.strip() and l.strip()[0].isdigit())
    data_end = next((i for i, l in enumerate(lines[data_start:], data_start)
                     if l.strip() and not l.strip()[0].isdigit() and i > data_start), len(lines))

    df = pd.read_csv(io.StringIO('\n'.join(lines[data_start:data_end])),
                     header=None, skipinitialspace=True)

    # Set column names based on factor set
    if '5_Factors' in factor_set:
        df.columns = ['Date', 'Mkt-RF', 'SMB', 'HML', 'RMW', 'CMA', 'RF']
    elif 'Momentum' in factor_set:
        df.columns = ['Date', 'Mom']
    else:
        df.columns = ['Date', 'Mkt-RF', 'SMB', 'HML', 'RF']

    df['Date'] = pd.to_datetime(df['Date'].astype(str), format='%Y%m%d', errors='coerce')
    df = df.dropna(subset=['Date']).set_index('Date')
    df = df.apply(pd.to_numeric, errors='coerce') / 100  # Convert from % to decimal

    return df

# Load all factor data
ff3 = load_french_factor_data('F-F_Research_Data_Factors')
ff5 = load_french_factor_data('F-F_Research_Data_5_Factors_2x3')
mom = load_french_factor_data('F-F_Momentum_Factor')

print("Fama-French 3-Factor (recent):")
print(ff3.tail())
```

---

## Fama-French 3-Factor Model

Published by Fama & French (1993), this model extended CAPM with two additional factors:

```
Expected Return = Rf + β₁(Mkt-Rf) + β₂(SMB) + β₃(HML)

Mkt-Rf: Market excess return (same as CAPM beta)
SMB:    "Small Minus Big" — small-cap minus large-cap return
HML:    "High Minus Low" — high book-to-market (value) minus low (growth)
```

### Running a Fama-French Regression

```python
import pandas as pd
import numpy as np
import statsmodels.api as sm
import yfinance as yf

def fama_french_3_regression(
    ticker: str,
    start: str = '2010-01-01',
    end: str = None
) -> dict:
    """
    Run Fama-French 3-factor regression for a given stock or ETF.
    Returns factor loadings (betas) and alpha.
    """
    ff3 = load_french_factor_data('F-F_Research_Data_Factors')

    # Get stock returns
    prices = yf.download(ticker, start=start, end=end, auto_adjust=True)['Close']
    returns = prices.pct_change().dropna()
    returns.index = returns.index.tz_localize(None)

    # Align data
    combined = pd.DataFrame({'Stock': returns}).join(ff3[['Mkt-RF', 'SMB', 'HML', 'RF']], how='inner')
    combined['Excess_Return'] = combined['Stock'] - combined['RF']

    # OLS regression
    X = sm.add_constant(combined[['Mkt-RF', 'SMB', 'HML']])
    y = combined['Excess_Return']
    model = sm.OLS(y, X).fit()

    return {
        'Ticker': ticker,
        'Alpha (daily)': f"{model.params['const']:.4%}",
        'Alpha (ann.)': f"{(1 + model.params['const'])**252 - 1:.2%}",
        'Market Beta': f"{model.params['Mkt-RF']:.3f}",
        'SMB Beta (size)': f"{model.params['SMB']:.3f}",
        'HML Beta (value)': f"{model.params['HML']:.3f}",
        'R-squared': f"{model.rsquared:.3f}",
        't-stat (alpha)': f"{model.tvalues['const']:.2f}",
        'Period': f"{combined.index[0].date()} – {combined.index[-1].date()}",
        'Obs.': len(combined),
        'Interpretation': _interpret_ff3(model.params),
    }

def _interpret_ff3(params) -> str:
    size_bias = "small-cap tilt" if params['SMB'] > 0.2 else ("large-cap tilt" if params['SMB'] < -0.2 else "market-cap neutral")
    val_bias = "value tilt" if params['HML'] > 0.2 else ("growth tilt" if params['HML'] < -0.2 else "blend")
    return f"{size_bias}, {val_bias}"

# Compare factor exposures of different ETFs
for etf in ['VTV', 'VUG', 'VBR', 'VBK', 'IWD', 'QQQ']:
    result = fama_french_3_regression(etf, start='2010-01-01')
    print(f"{etf}: Market β={result['Market Beta']}, SMB β={result['SMB Beta (size)']}, HML β={result['HML Beta (value)']}, α(ann)={result['Alpha (ann.)']}")
```

---

## Fama-French 5-Factor Model

Fama & French (2015) added two profitability factors:

```
Expected Return = Rf + β₁(Mkt-Rf) + β₂(SMB) + β₃(HML) + β₄(RMW) + β₅(CMA)

RMW: "Robust Minus Weak" — high profitability minus low profitability
CMA: "Conservative Minus Aggressive" — low investment minus high investment
```

```python
def fama_french_5_regression(ticker: str, start: str = '2010-01-01') -> pd.Series:
    """Run Fama-French 5-factor regression."""
    ff5 = load_french_factor_data('F-F_Research_Data_5_Factors_2x3')
    prices = yf.download(ticker, start=start, auto_adjust=True)['Close']
    returns = prices.pct_change().dropna()
    returns.index = returns.index.tz_localize(None)

    combined = pd.DataFrame({'Stock': returns}).join(
        ff5[['Mkt-RF', 'SMB', 'HML', 'RMW', 'CMA', 'RF']], how='inner')
    combined['Excess'] = combined['Stock'] - combined['RF']

    X = sm.add_constant(combined[['Mkt-RF', 'SMB', 'HML', 'RMW', 'CMA']])
    y = combined['Excess']
    model = sm.OLS(y, X).fit()

    return pd.Series({
        'Alpha (ann.)': f"{(1+model.params['const'])**252-1:.2%}",
        'Market β': f"{model.params['Mkt-RF']:.3f}",
        'Size β (SMB)': f"{model.params['SMB']:.3f}",
        'Value β (HML)': f"{model.params['HML']:.3f}",
        'Quality β (RMW)': f"{model.params['RMW']:.3f}",
        'Invest. β (CMA)': f"{model.params['CMA']:.3f}",
        'R²': f"{model.rsquared:.3f}",
    }, name=ticker)

# Compare factor exposures: Growth vs Value vs Quality ETF
for etf in ['VUG', 'VTV', 'QUAL', 'DGRO', 'MTUM']:
    print(fama_french_5_regression(etf, start='2015-01-01'))
    print()
```

---

## Momentum Factor (UMD)

Momentum (Up Minus Down / Winners Minus Losers) is empirically the strongest single factor after market beta, documented in over 40 countries.

**Definition**: Buy stocks with strong 12-month return (excluding most recent month); sell stocks with weak 12-month return.

```
Momentum Signal = 12-month return, excluding most recent 1 month
                = Return(t-12 to t-1)
```

**Why the 1-month exclusion?** Short-term reversal (mean reversion over 1 month) cancels part of the momentum signal. Excluding it strengthens the factor.

```python
def compute_momentum_scores(
    tickers: list,
    lookback_months: int = 12,
    skip_months: int = 1,
) -> pd.DataFrame:
    """
    Compute cross-sectional momentum scores for a universe of stocks.
    Rank stocks by their formation-period return.
    """
    end = pd.Timestamp.now()
    start = end - pd.DateOffset(months=lookback_months + skip_months + 2)

    prices = yf.download(tickers, start=start, end=end, auto_adjust=True)['Close']
    prices = prices.dropna(axis=1, how='all')

    # Formation period: t-12 to t-1 months
    formation_end = prices.index[-1] - pd.DateOffset(months=skip_months)
    formation_start = formation_end - pd.DateOffset(months=lookback_months)

    # Get closest available dates
    fe_idx = prices.index.searchsorted(formation_end)
    fs_idx = prices.index.searchsorted(formation_start)

    if fe_idx >= len(prices.index): fe_idx = len(prices.index) - 1
    if fs_idx >= fe_idx: return pd.DataFrame()

    formation_return = (prices.iloc[fe_idx] / prices.iloc[fs_idx]) - 1
    formation_return = formation_return.dropna().sort_values(ascending=False)

    df = formation_return.reset_index()
    df.columns = ['Ticker', f'{lookback_months}M Momentum']
    df['Rank'] = range(1, len(df) + 1)
    df['Quintile'] = pd.qcut(df['Rank'], 5, labels=['Q1 (Top)', 'Q2', 'Q3', 'Q4', 'Q5 (Bottom)'])
    df[f'{lookback_months}M Momentum'] = df[f'{lookback_months}M Momentum'].map('{:.1%}'.format)
    return df


# Screen momentum across a large universe
sp500_sample = ['NVDA', 'META', 'MSFT', 'AAPL', 'GOOGL', 'AMZN',
                 'JNJ', 'XOM', 'CVX', 'KO', 'PG', 'MRK', 'WMT',
                 'BA', 'GE', 'MMM', 'INTC', 'IBM', 'T', 'VZ']

scores = compute_momentum_scores(sp500_sample)
print(scores.head(20).to_string(index=False))
```

---

## Quality Factor

The quality factor selects stocks with high profitability, low leverage, and stable earnings. Novy-Marx (2013) showed that gross profitability is among the strongest return predictors.

**Common quality metrics**:
```
Gross Profitability = (Revenue − COGS) / Total Assets  [Novy-Marx 2013]
Return on Equity = Net Income / Shareholders' Equity
Return on Assets = Net Income / Total Assets
Debt/Equity Ratio (lower = higher quality)
Earnings Variability (lower = higher quality)
Accruals Ratio (lower = higher quality — cash earnings are more reliable)
```

```python
import requests

def compute_quality_score(cik: str, ticker: str) -> dict:
    """
    Compute a simple quality score from SEC EDGAR XBRL data.
    """
    cik_padded = str(cik).zfill(10)
    url = f"https://data.sec.gov/api/xbrl/companyfacts/CIK{cik_padded}.json"
    facts = requests.get(url, headers={"User-Agent": "research@example.com"}).json()

    def get_latest(metric_path: list, unit: str = 'USD'):
        try:
            node = facts['facts']
            for key in metric_path:
                node = node[key]
            data = node['units'][unit]
            df = pd.DataFrame(data)
            df = df[df['form'].isin(['10-K', '10-Q'])].sort_values('end')
            return df.iloc[-1]['val'] if not df.empty else None
        except (KeyError, IndexError):
            return None

    revenue = get_latest(['us-gaap', 'Revenues'])
    cogs = get_latest(['us-gaap', 'CostOfGoodsAndServicesSold'])
    total_assets = get_latest(['us-gaap', 'Assets'])
    net_income = get_latest(['us-gaap', 'NetIncomeLoss'])
    equity = get_latest(['us-gaap', 'StockholdersEquity'])
    total_debt = get_latest(['us-gaap', 'LongTermDebt'])

    gross_profit = (revenue - cogs) if revenue and cogs else None
    gross_profitability = gross_profit / total_assets if gross_profit and total_assets else None
    roa = net_income / total_assets if net_income and total_assets else None
    roe = net_income / equity if net_income and equity else None
    leverage = total_debt / equity if total_debt and equity else None

    return {
        'Ticker': ticker,
        'Gross Profitability': f"{gross_profitability:.3f}" if gross_profitability else 'N/A',
        'ROA': f"{roa:.3f}" if roa else 'N/A',
        'ROE': f"{roe:.3f}" if roe else 'N/A',
        'Debt/Equity': f"{leverage:.2f}" if leverage else 'N/A',
    }

# Example: Apple (CIK: 0000320193)
print(compute_quality_score('320193', 'AAPL'))
```

---

## Low-Volatility Factor

Low-volatility stocks (stocks with below-average historical volatility) have historically earned higher risk-adjusted returns than high-volatility stocks — the opposite of what CAPM predicts. This "low-volatility anomaly" is one of the most studied and persistent anomalies.

**Explanation candidates**:
1. Behavioral: Investors overweight lottery-like high-volatility stocks (Black, 1972)
2. Institutional: Managers benchmarked to indices have incentive to hold high-beta stocks
3. Leverage constraints: Low-vol stocks can't be leveraged by many investors, so they're underpriced

```python
def compute_low_vol_scores(
    tickers: list,
    lookback_days: int = 252  # 1 year
) -> pd.DataFrame:
    """
    Rank stocks by realized volatility (low volatility factor).
    Lower volatility = higher factor score.
    """
    end = pd.Timestamp.now()
    start = end - pd.DateOffset(days=lookback_days + 30)

    prices = yf.download(tickers, start=start, end=end, auto_adjust=True)['Close']
    returns = prices.pct_change().dropna()

    # Annualized volatility
    ann_vol = returns.std() * np.sqrt(252)

    df = ann_vol.reset_index()
    df.columns = ['Ticker', 'Ann. Volatility']
    df = df.sort_values('Ann. Volatility')
    df['Low-Vol Rank'] = range(1, len(df) + 1)
    df['Quintile'] = pd.qcut(df['Low-Vol Rank'], 5,
                              labels=['Q1 (Lowest Vol)', 'Q2', 'Q3', 'Q4', 'Q5 (Highest Vol)'])
    df['Ann. Volatility'] = df['Ann. Volatility'].map('{:.1%}'.format)
    return df

# Screen the same universe for low volatility
low_vol = compute_low_vol_scores(sp500_sample)
print(low_vol.to_string(index=False))
```

---

## Building a Multi-Factor Portfolio in Python

A practical implementation using free data:

```python
def build_multifactor_screen(
    tickers: list,
    start: str = '2015-01-01',
) -> pd.DataFrame:
    """
    Build a simple multi-factor score combining momentum and low-volatility.
    Value and quality factors require fundamental data (use simfin or SEC EDGAR).
    """
    end = pd.Timestamp.now()
    prices = yf.download(tickers, start=start, end=end.strftime('%Y-%m-%d'),
                          auto_adjust=True)['Close']
    prices = prices.dropna(axis=1, thresh=len(prices) * 0.8)
    tickers = prices.columns.tolist()
    returns = prices.pct_change().dropna()

    # Factor 1: 12-1 Month Momentum
    mom_end = prices.index[-22]  # ~1 month ago
    mom_start_idx = max(0, len(prices) - 252 - 22)
    mom_return = (prices.loc[mom_end] / prices.iloc[mom_start_idx]) - 1

    # Factor 2: Low Volatility (12-month)
    vol_12m = returns.tail(252).std() * np.sqrt(252)

    # Factor 3: Value (P/E proxy — lower is better; requires fundamental data)
    # Simplified: use price relative to 52-week high as a rough value proxy
    high_52w = prices.tail(252).max()
    price_to_high = prices.iloc[-1] / high_52w  # Lower = more "value-like"

    # Normalize each factor to z-scores
    def zscore(s):
        return (s - s.mean()) / s.std()

    mom_z = zscore(mom_return)           # Higher is better
    vol_z = zscore(vol_12m) * -1        # Lower vol = higher score (inverted)
    val_z = zscore(price_to_high) * -1  # Lower price/high = higher score (inverted)

    # Equal-weight multi-factor composite
    composite = (mom_z + vol_z + val_z) / 3

    df = pd.DataFrame({
        'Ticker': composite.index,
        'Composite Score': composite.values,
        'Mom Z-Score': mom_z.values,
        'LowVol Z-Score': vol_z.values,
        'Val Z-Score': val_z.values,
        '12-1M Return': mom_return.values,
        '12M Volatility': vol_12m.values,
    }).sort_values('Composite Score', ascending=False)

    df['Composite Score'] = df['Composite Score'].map('{:.2f}'.format)
    df['12-1M Return'] = df['12-1M Return'].map('{:.1%}'.format)
    df['12M Volatility'] = df['12M Volatility'].map('{:.1%}'.format)

    return df.reset_index(drop=True)


screen = build_multifactor_screen(sp500_sample)
print(screen.to_string(index=False))
```

---

## Factor ETFs: Practical Implementation

For most investors, factor ETF tilts are more practical than building factor portfolios from scratch:

| Factor | ETF Options | Index Methodology | ER |
|--------|------------|------------------|-----|
| **Value** | VTV (0.04%), IVE (0.18%), VLUE (0.15%) | B/M ratio, P/E, P/FCF | Low |
| **Small-Cap Value** | VBR (0.07%), IJS (0.18%), SLYV (0.15%) | Small + value composite | Low |
| **Momentum** | MTUM (0.15%), QMOM (0.35%) | 12-1M return, risk-adjusted | Moderate |
| **Quality** | QUAL (0.15%), JQUA (0.12%) | ROE, earnings stability, leverage | Low |
| **Low Volatility** | USMV (0.15%), SPLV (0.20%) | Minimum variance optimization | Low |
| **Multi-Factor** | LRGF (0.08%), VFMF (0.18%), QVAL (0.49%) | Combined score | Low-Moderate |
| **Small-Cap Quality** | XSVM (0.35%) | Small + value + momentum | Moderate |

**The practical factor portfolio approach**:
```
Core (60–70%): VTI or VT — market exposure
Value tilt (10–15%): VTV or IJS (small-cap value)
Momentum tilt (10%): MTUM
Quality tilt (10%): QUAL
```

---

## Factor Timing: What Not to Do

The research on factor timing (trying to invest in the factor that will outperform next) is overwhelmingly negative:

- Asness et al. (2017): Factor timing does not add value on average and increases implementation costs
- The factors that have underperformed most recently often outperform going forward (value premium 2000–2006, momentum premium 2002–2007)
- Transaction costs and taxes from factor rotation consume most of the theoretical benefit

**The right approach**: Set factor tilts strategically, fund them gradually over 6–12 months (to average entry points), and hold for 10+ years without tactical changes.

---

## Academic Resources

### Free Primary Sources

**Ken French Data Library** — The authoritative factor data source:
[mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)

**AQR Capital Insights** — Free research papers from the world's largest quant firm:
[aqr.com/Insights](https://www.aqr.com/Insights)

**13F Insight** — Track institutional ownership changes from SEC 13F filings. Useful for observing how quant funds (AQR, Renaissance, D.E. Shaw) adjust factor exposures each quarter — a real-world validation layer for theoretical factor models:
[13finsight.com](https://13finsight.com)

**SSRN Financial Economics** — Pre-publication academic papers:
[ssrn.com/en/index.cfm/finance/](https://ssrn.com/en/index.cfm/finance/)

### Foundational Papers

| Paper | Finding |
|-------|---------|
| Fama & French (1993) | 3-factor model: market, size, value |
| Carhart (1997) | Added momentum to FF3 |
| Fama & French (2015) | 5-factor model: adds profitability (RMW), investment (CMA) |
| Novy-Marx (2013) | Gross profitability predicts returns |
| Asness et al. (2013) | Value and momentum everywhere (global, multi-asset) |
| Frazzini & Pedersen (2014) | Betting Against Beta (low-beta anomaly) |
| Harvey, Liu & Zhu (2016) | Factor zoo critique — most claimed factors are spurious |

### Books

- **Berkin & Swedroe, *Your Complete Guide to Factor-Based Investing*** (2016) — Best practical guide; covers evidence for each factor
- **Ilmanen, *Expected Returns*** (2011) — Comprehensive academic survey across asset classes
- **Asness, *Efficiently Inefficient*** (2015) — AQR's approach to systematic investing

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Most welcome:
- Updated out-of-sample factor performance data (2020–2026)
- Factor construction variations and their effect on returns
- International factor implementations (European, EM markets)
- Factor crowding indicators and measurement

---

## License

[CC0 1.0 Universal](LICENSE) — Public domain.
