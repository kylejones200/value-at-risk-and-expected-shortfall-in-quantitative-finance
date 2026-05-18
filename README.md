# Value at Risk and Expected Shortfall in Quantitative Finance

This project demonstrates Value at Risk (VaR) and Expected Shortfall (ES) calculations for risk management.

## Business context

Every portfolio carries risk. You need a way to measure it, report it, and respond to it. Value at Risk (VaR) and Expected Shortfall (ES) quantify potential losses, help institutions set capital buffers, and guide decisions under uncertainty.

Return is easy to measure. Risk is harder. Risk is not volatility alone. It is the chance of loss --- and the size of that loss --- over a holding period. A good risk measure answers this: *How bad can it get?*

A bank, fund, or trader must know their downside exposure. They must assess it daily. That's where VaR and ES come in.

## Article

Medium article: [Value at Risk (VaR) and Expected Shortfall in Quantitative Finance](https://medium.com/@kylejones_47003/value-at-risk-var-and-expected-shortfall-in-quantitative-finance-76fab1b35b35)

## Project Structure

```
.
├── README.md           # This file
├── main.py            # Main entry point
├── config.yaml        # Configuration file
├── requirements.txt   # Python dependencies
├── src/               # Core functions
│   ├── core.py        # VaR and ES functions
│   └── plotting.py    # Tufte-style plotting utilities
├── tests/             # Unit tests
├── data/              # Data files
└── images/            # Generated plots and figures
```

## Configuration

Edit `config.yaml` to customize:
- Data source or synthetic generation
- VaR methods (parametric, historical, monte_carlo)
- Confidence levels
- Output settings

## Risk Metrics

### Value at Risk (VaR)
- Parametric: Assumes normal distribution
- Historical: Uses actual historical returns
- Monte Carlo: Simulates from return distribution

### Expected Shortfall (ES)
- Also known as Conditional VaR (CVaR)
- Average loss beyond VaR threshold
- More conservative than VaR

## Caveats

- By default, generates synthetic returns for demonstration.
- Parametric VaR assumes normal distribution; may underestimate tail risk.
- Historical VaR requires sufficient historical data.
- Monte Carlo VaR depends on distribution assumptions.

## Disclaimer

Educational/demo code only. Not financial, safety, or engineering advice. Use at your own risk. Verify results independently before any production or operational use.

## License

MIT — see [LICENSE](LICENSE).