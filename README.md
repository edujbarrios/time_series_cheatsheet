# Time Series Cheatsheet

An open-source, Markdown-first reference for time series analysis, forecasting, volatility modeling, and practical Python workflows.

Built to be a powerful GitHub cheatsheet: compact enough for quick review, complete enough to guide model choice, and practical enough to move from formulas to code.

Start here:

- [Full cheatsheet](CHEATSHEET.md): notation, stationarity, ACF/PACF, ARIMA-family models, volatility, risk metrics, and neural sequence models.
- [Content chapters](content/README.md): concept-by-concept Markdown files ordered for GitHub browsing.
- [Code examples](CODE_EXAMPLES.md): copy-friendly Python snippets for `statsmodels`, `arch`, `prophet`, Keras, and PyTorch.
- [Contributing](CONTRIBUTING.md): improve formulas, examples, translations, and explanations.

Formula note: math is written with GitHub-compatible Markdown LaTeX. Inline formulas use `$...$`, display formulas use `$$...$$`, and table formulas avoid raw pipe characters by using commands such as `\lvert x\rvert`.

## Contents

- [Complete cheatsheet](CHEATSHEET.md)
- [Content chapters](content/README.md)
- [Python code examples](CODE_EXAMPLES.md)
- [Contributing guide](CONTRIBUTING.md)

## Topics Covered

- Time series notation and core concepts
- Trend, seasonality, cycles, and noise
- Stationarity and transformations
- ACF, PACF, white noise, and diagnostics
- AR, MA, ARMA, ARIMA, SARIMA, and ARIMAX
- Regression with time series errors
- Prophet-style decomposable forecasting
- ARCH, GARCH, EWMA, VaR, and Expected Shortfall
- RNN, LSTM, and GRU forecasting basics
- Forecast evaluation metrics
- Practical model selection rules
- Prediction intervals, residual checks, and leakage-safe validation
- Python examples with `statsmodels`, `arch`, `prophet`, Keras, and PyTorch

## Repository Philosophy

Everything is plain Markdown so the project stays easy to read, fork, translate, and maintain. Formulas use GitHub-compatible LaTeX blocks where possible.

## License

This project is released under the [Creative Commons Attribution-ShareAlike 4.0 International License](LICENSE).

Attribution is required to:

**Eduardo J. Barrios**  
GitHub: **edujbarrio**

## Citation

If you find this project useful, you can cite it in your work or research as:

```text
Barrios, Eduardo J. (2026). Time Series Cheatsheet.
GitHub: https://github.com/edujbarrio/time-series-cheatsheet
License: CC BY-SA 4.0
```
