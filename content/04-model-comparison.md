# 04. Model Comparison

| Model | Main formula | Models | ACF | PACF | Notes |
|---|---|---|---|---|---|
| AR(p) | $Y_t=c+\sum_{i=1}^{p}\phi_iY_{t-i}+\varepsilon_t$ | Past values | Decays | Cuts at $p$ | AR(1) stationary if $\lvert\phi\rvert < 1$. |
| MA(q) | $Y_t=\mu+\varepsilon_t+\sum_{j=1}^{q}\theta_j\varepsilon_{t-j}$ | Past shocks | Cuts at $q$ | Decays | Always stationary. |
| ARMA(p,q) | $Y_t=c+\sum_{i=1}^{p}\phi_iY_{t-i}+\varepsilon_t+\sum_{j=1}^{q}\theta_j\varepsilon_{t-j}$ | AR plus MA dynamics | Decays | Decays | Use for stationary series. |
| ARIMA(p,d,q) | $(1-L)^dY_t=\mathrm{ARMA}(p,q)$ | Differenced series | Often slow in levels | May show unit root | Use for non-stationary series. |
| SARIMA | $\mathrm{SARIMA}(p,d,q)\times(P,D,Q)_s$ | Seasonal ARIMA | Seasonal spikes | Seasonal spikes | Includes seasonal differencing. |
| Seasonal AR(P) | $\Phi_P(L^s)Y_t=\varepsilon_t$ | Seasonal AR lags | Seasonal spikes decay | Cuts at $P$ seasonal lags | Part of SARIMA; depends on $s$. |
| Seasonal MA(Q) | $Y_t=\Theta_Q(L^s)\varepsilon_t$ | Seasonal shock lags | Cuts at $Q$ seasonal lags | Seasonal spikes decay | Part of SARIMA; depends on $s$. |
| ARIMAX | $(1-L)^dY_t=c+\beta^\top X_t+\mathrm{ARMA}(p,q)$ | Dynamics plus regressors | Check residuals | Check residuals | Requires future exogenous values. |
| Prophet-style | $y(t)=g(t)+s(t)+h(t)+\varepsilon_t$ | Trend, seasonality, holidays | Not ACF-based | Not PACF-based | Useful for business series. |
| ARCH(q) | $\sigma_t^2=\omega+\sum_{i=1}^{q}\alpha_i\varepsilon_{t-i}^2$ | Conditional variance | Residual squares | Residual squares | Volatility model. |
| GARCH(p,q) | $\sigma_t^2=\omega+\sum_{i=1}^{q}\alpha_i\varepsilon_{t-i}^2+\sum_{j=1}^{p}\beta_j\sigma_{t-j}^2$ | Persistent volatility | Residual squares | Residual squares | GARCH(1,1): $\alpha+\beta < 1$. |
| RNN | $h_t=\tanh(W_hh_{t-1}+W_xx_t+b)$ | Sequential nonlinear patterns | N/A | N/A | Can suffer vanishing gradients. |
| LSTM | $c_t=f_t\odot c_{t-1}+i_t\odot\tilde{c}_t$ | Longer memory | N/A | N/A | Uses gates and cell state. |
| GRU | $h_t=(1-z_t)\odot h_{t-1}+z_t\odot\tilde{h}_t$ | LSTM-like with fewer parameters | N/A | N/A | No separate cell state. |
