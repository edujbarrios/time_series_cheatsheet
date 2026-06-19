# Time Series Cheatsheet

An open-source, Markdown-first reference for time series analysis, forecasting, volatility modeling, and practical Python workflows.

Built to be a powerful GitHub cheatsheet: compact enough for quick review, complete enough to guide model choice, and practical enough to move from formulas to code.

Start here:

- [Full cheatsheet](CHEATSHEET.md): notation, stationarity, ACF/PACF, ARIMA-family models, volatility, risk metrics, and neural sequence models.
- [Content chapters](content/README.md): concept-by-concept Markdown files ordered for GitHub browsing.
- [Code examples](CODE_EXAMPLES.md): copy-friendly Python snippets for `statsmodels`, `arch`, `prophet`, Keras, and PyTorch.
- [Contributing](CONTRIBUTING.md): improve formulas, examples, translations, and explanations.

Formula note: math is written with GitHub-compatible Markdown LaTeX. Inline formulas use `$...$`, display formulas use `$$...$$`, and table formulas avoid raw pipe characters by using commands such as `\lvert x\rvert`.

## Super Cheatsheet

| Model | Main formula | What it models | ACF | PACF | Key points |
|---|---|---|---|---|---|
| **AR(p)** | $Y_t=c+\sum_{i=1}^{p}\phi_iY_{t-i}+\varepsilon_t$ | Dependence on past values of the series. | Gradual decay. | Cuts off at $p$. | AR(1) is stationary if $\lvert\phi\rvert<1$. |
| **MA(q)** | $Y_t=\mu+\varepsilon_t+\sum_{j=1}^{q}\theta_j\varepsilon_{t-j}$ | Dependence on past errors/shocks. | Cuts off at $q$. | Gradual decay. | Always stationary. |
| **ARMA(p,q)** | $Y_t=c+\sum_{i=1}^{p}\phi_iY_{t-i}+\varepsilon_t+\sum_{j=1}^{q}\theta_j\varepsilon_{t-j}$ | Combines AR and MA dynamics. | Gradual decay. | Gradual decay. | Use for stationary series. |
| **ARIMA(p,d,q)** | $(1-L)^dY_t=\operatorname{ARMA}(p,q)$ | ARMA on a differenced series. | May decay slowly in levels. | May show unit-root behavior. | Use for non-stationary series. |
| **SARIMA** | $\operatorname{SARIMA}(p,d,q)\times(P,D,Q)_s$ | ARIMA with seasonal structure. | Spikes at multiples of $s$. | Spikes at multiples of $s$. | Uses seasonal differencing order $D$. |
| **S-AR(P)** | $\Phi_P(L^s)Y_t=\varepsilon_t$ | Seasonal AR component at lags $s,2s,\ldots$. | Seasonal spikes that decay. | Cuts off at $P$ seasonal lags. | Seasonal part of SARIMA; depends on $s$. |
| **S-MA(Q)** | $Y_t=\Theta_Q(L^s)\varepsilon_t$ | Seasonal MA component at error lags $s,2s,\ldots$. | Cuts off at $Q$ seasonal lags. | Seasonal spikes that decay. | Seasonal part of SARIMA; depends on $s$. |
| **ARIMAX** | $(1-L)^dY_t=c+\beta^\top X_t+\operatorname{ARMA}(p,q)$ | ARIMA with external regressors. | Check residual pattern. | Check residual pattern. | Requires regressors $X_t$, often future values too. |
| **Prophet** | $y(t)=g(t)+s(t)+h(t)+\varepsilon_t$ | Trend, seasonality, and holidays/events. | Not used like ARIMA. | Not used like ARIMA. | Does not require stationarity. |
| **ARCH(q)** | $\sigma_t^2=\omega+\sum_{i=1}^{q}\alpha_i\varepsilon_{t-i}^2$ | Conditional variance from past shocks. | In squared residuals. | Cuts off in squared residuals. | Models volatility, not the mean. |
| **GARCH(p,q)** | $\sigma_t^2=\omega+\sum_{i=1}^{q}\alpha_i\varepsilon_{t-i}^2+\sum_{j=1}^{p}\beta_j\sigma_{t-j}^2$ | ARCH plus memory of past volatility. | Persistent in squared residuals. | Persistent in squared residuals. | GARCH(1,1): $\alpha+\beta<1$. |
| **RNN** | $h_t=\tanh(W_hh_{t-1}+W_xx_t+b)$ | Sequences with short memory. | Not applicable. | Not applicable. | Can suffer from vanishing gradients. |
| **LSTM** | $c_t=f_t\odot c_{t-1}+i_t\odot\tilde{c}_t$ | Sequences with longer memory. | Not applicable. | Not applicable. | Uses forget, input, and output gates. |
| **GRU** | $h_t=(1-z_t)\odot h_{t-1}+z_t\odot\tilde{h}_t$ | Simplified LSTM-like sequence model. | Not applicable. | Not applicable. | Fewer parameters than LSTM. |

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
