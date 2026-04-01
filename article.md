# Value at Risk and Expected Shortfall in Quantitative Finance Quantifying potential losses with VaR and ES under real-world market
conditions

::::### Value at Risk and Expected Shortfall in Quantitative Finance 

#### Quantifying potential losses with VaR and ES under real-world market conditions
Every portfolio carries risk. You need a way to measure it, report it,
and respond to it. Value at Risk (VaR) and Expected Shortfall (ES)
quantify potential losses, help institutions set capital buffers, and
guide decisions under uncertainty.

Return is easy to measure. Risk is harder. Risk is not volatility alone.
It is the chance of loss --- and the size of that loss --- over a
holding period. A good risk measure answers this: *How bad can it get?*

A bank, fund, or trader must know their downside exposure. They must
assess it daily. That's where VaR and ES come in.

### Value at Risk (VaR)
VaR measures the worst expected loss at a given confidence level over a
fixed time. It answers this: *What loss will not be exceeded 99% of the
time?*

Mathematically, for a loss distribution L:


If daily VaR at 99% is \$2 million, that means on 99 out of 100 days,
losses will be under \$2 million. It does *not* say what happens on the
100th.

There are three ways to compute VaR:

- **Parametric**: assume returns are normal.
- **Historical**: use empirical distribution of past returns.
- **Monte Carlo**: simulate future returns under a model.

Each method trades off realism and simplicity.

### Stressed VaR
VaR works well in calm periods but underestimates risk during crises.
Stressed VaR solves this. It uses the same technique but applied to
periods of extreme volatility --- such as 2008 or 2020.

Regulators require banks to report both standard and stressed VaR. The
difference shows how risk explodes under pressure.

### Expected Shortfall and Liquidity Horizons
VaR has a blind spot. It tells you the loss threshold, not how bad
things can get beyond it. Expected Shortfall (ES), also called
Conditional VaR, fills the gap. It measures the *average* loss in the
worst 1−α fraction of cases:


Expected Shortfall is coherent. It respects subadditivity and
diversification. It also punishes fat tails, where rare losses are
catastrophic.

Liquidity horizon matters. Some assets cannot be sold quickly. The
longer you must hold them, the greater the risk. A 10-day ES is usually
larger than 1-day ES, not just scaled by square root of time.

### Correlation Everywhere
Assets rarely move in isolation. Correlation spreads risk across
portfolios. During normal times, correlations are moderate. During
crises, correlations jump toward one. That means diversification weakens
when it matters most.

VaR and ES must account for this. Historical methods use rolling
windows. Monte Carlo methods use time-varying covariances. Stress tests
build in tail correlation manually.

Correlation is not constant. Correlation is a risk factor.

### Frontiers: Extreme Value Theory
VaR and ES rely on the shape of the loss distribution. But standard
distributions often underestimate tail risk. Extreme Value Theory (EVT)
studies the tails directly. It fits a Generalized Pareto Distribution to
the extreme losses:


Where uu is a high threshold, and ξ\\xi controls tail heaviness. EVT can
estimate tail quantiles with better accuracy, especially when data is
sparse or skewed.

This method is common in risk management for commodities, credit, and
catastrophe bonds --- places where losses spike, not drift.
::::Risk is potential loss. VaR provides the cutoff. ES tells you the damage
beyond that cutoff. Both rely on assumptions --- distributional,
structural, and statistical. Stress periods, correlations, and fat tails
complicate the picture.

Good risk management sees beyond averages. It sees the edge cases. It
prepares not for what usually happens --- but for what might.
::::::::::::By [Kyle Jones](https://medium.com/@kyle-t-jones) on
[June 18, 2025](https://medium.com/p/76fab1b35b35).

[Canonical
link](https://medium.com/@kyle-t-jones/value-at-risk-var-and-expected-shortfall-in-quantitative-finance-76fab1b35b35)

Exported from [Medium](https://medium.com) on November 10, 2025.
