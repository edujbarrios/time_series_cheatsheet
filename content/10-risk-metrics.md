# 10. EWMA, VaR, and Expected Shortfall

## EWMA

Exponentially Weighted Moving Average variance:

$$
\sigma_t^2=\lambda\sigma_{t-1}^2+(1-\lambda)R_{t-1}^2
$$

RiskMetrics commonly uses $\lambda=0.94$ for daily returns.

EWMA is a restricted GARCH(1,1):

$$
\omega=0,\qquad \alpha=1-\lambda,\qquad \beta=\lambda,\qquad \alpha+\beta=1
$$

## Value at Risk

For a loss variable $L$, VaR is the loss threshold exceeded with tail probability $\alpha$:

$$
P(L>VaR_\alpha)=\alpha
$$

Equivalently:

$$
P(L\leq VaR_\alpha)=1-\alpha
$$

For a 95 percent VaR, $\alpha=0.05$.

If $L$ is modeled as a normally distributed loss:

$$
VaR_\alpha=\mu_L+\sigma_L z_{1-\alpha}
$$

where $z_{1-\alpha}=\Phi^{-1}(1-\alpha)$.

For return or P&L conventions, signs may flip. State whether the variable is a loss, return, or portfolio value before applying VaR.

Delta-normal loss approximation:

$$
VaR_t^\alpha=\mu_{L,t}+z_{1-\alpha}\sigma_{L,t}
$$

## Backtesting VaR

Define an exception indicator:

$$
I_t=
\begin{cases}
1, & \text{if actual loss exceeds VaR} \\
0, & \text{otherwise}
\end{cases}
$$

Total exceptions:

$$
N=\sum_{t=1}^{T}I_t
$$

Expected exceptions:

$$
E(N)=T\alpha
$$

Under correct calibration:

$$
N\sim \operatorname{Binomial}(T,\alpha)
$$

## Expected Shortfall

Expected Shortfall, also called Conditional VaR or CVaR, measures the average loss beyond VaR:

$$
ES_\alpha=E[L\mid L>VaR_\alpha]
$$

VaR gives a threshold. Expected Shortfall gives the average severity past that threshold.

For normally distributed losses:

$$
ES_\alpha=\mu_L+\sigma_L\frac{\varphi(z_{1-\alpha})}{\alpha}
$$

Here $\varphi(\cdot)$ is the standard normal density.
