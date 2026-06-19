# 05. AR, MA, ARMA, and ARIMA

## AR(p)

$$
Y_t=c+\sum_{i=1}^{p}\phi_iY_{t-i}+\varepsilon_t
$$

| Parameter | Meaning |
|---|---|
| $p$ | Number of lagged values. |
| $\phi_i$ | Weight of each past value. |
| $\varepsilon_t$ | White-noise innovation. |

For AR(1):

$$
Y_t=c+\phi Y_{t-1}+\varepsilon_t
$$

| Value of $\phi$ | Interpretation |
|---|---|
| $\lvert\phi\rvert<1$ | Stationary, mean reverting. |
| $\phi\approx0$ | Low persistence. |
| $\phi\approx1$ | High persistence. |
| $\phi=1$ | Random walk, non-stationary. |
| $\phi<0$ | Alternating autocorrelation. |

For AR(1), $\rho_k=\phi^k$ and the unconditional mean is:

$$
E(Y_t)=\frac{c}{1-\phi}, \qquad \lvert\phi\rvert<1
$$

## MA(q)

$$
Y_t=\mu+\varepsilon_t+\sum_{j=1}^{q}\theta_j\varepsilon_{t-j}
$$

| Parameter | Meaning |
|---|---|
| $q$ | Number of lagged shocks. |
| $\theta_j$ | Effect of past shocks. |
| $\varepsilon_t$ | Current innovation. |

For MA(1):

$$
\rho_1=\frac{\theta}{1+\theta^2}, \qquad \rho_k=0 \text{ for } k>1
$$

## ARIMA(p,d,q)

$$
\operatorname{ARIMA}(p,d,q)=\operatorname{ARMA}(p,q)\text{ on }(1-L)^dY_t
$$

| Parameter | Meaning |
|---|---|
| $p$ | AR order. |
| $d$ | Differencing order. |
| $q$ | MA order. |

If $d=0$, then $\operatorname{ARIMA}(p,0,q)=\operatorname{ARMA}(p,q)$.

Use the smallest differencing order that makes the series roughly stationary. Over-differencing can create unnecessary negative autocorrelation and noisier forecasts.
