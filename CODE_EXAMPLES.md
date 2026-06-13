# Code Examples

These examples are intentionally compact. They are templates, not complete production pipelines.

## Statsmodels: AR, MA, ARMA, ARIMA, SARIMA, and ARIMAX

Install:

```python
!pip install pandas numpy statsmodels matplotlib
```

Prepare a series:

```python
import pandas as pd

# y should be a pandas Series with a DatetimeIndex.
y = y.asfreq("D")
y = y.dropna()

train = y.iloc[:-30]
test = y.iloc[-30:]
```

Plot ACF and PACF:

```python
import matplotlib.pyplot as plt
from statsmodels.graphics.tsaplots import plot_acf, plot_pacf

fig, ax = plt.subplots(2, 1, figsize=(10, 6))
plot_acf(train, lags=40, ax=ax[0])
plot_pacf(train, lags=40, ax=ax[1], method="ywm")
plt.tight_layout()
```

Fit ARIMA:

```python
from statsmodels.tsa.arima.model import ARIMA

# AR(p): order=(p, 0, 0)
# MA(q): order=(0, 0, q)
# ARMA(p,q): order=(p, 0, q)
# ARIMA(p,d,q): order=(p, d, q)
model = ARIMA(train, order=(1, 1, 1))
res = model.fit()

print(res.summary())
```

Forecast:

```python
pred = res.get_forecast(steps=len(test))
mean = pred.predicted_mean
ci = pred.conf_int()

out = mean.to_frame("yhat").join(ci)
out.head()
```

Fit SARIMA:

```python
from statsmodels.tsa.statespace.sarimax import SARIMAX

model = SARIMAX(
    train,
    order=(1, 1, 1),
    seasonal_order=(1, 1, 1, 12),
    enforce_stationarity=False,
    enforce_invertibility=False,
)
res = model.fit(disp=False)
print(res.summary())
```

Fit ARIMAX:

```python
# X_train and X_test must align with train and test.
model = SARIMAX(
    train,
    exog=X_train,
    order=(1, 1, 1),
    enforce_stationarity=False,
    enforce_invertibility=False,
)
res = model.fit(disp=False)

pred = res.get_forecast(steps=len(test), exog=X_test)
mean = pred.predicted_mean
ci = pred.conf_int()
```

Residual diagnostics:

```python
from statsmodels.stats.diagnostic import acorr_ljungbox

resid = res.resid.dropna()
lb = acorr_ljungbox(resid, lags=[10, 20], return_df=True)
print(lb)

_ = res.plot_diagnostics(figsize=(10, 8))
```

## ARCH and GARCH

Install:

```python
!pip install pandas numpy arch matplotlib statsmodels
```

Prepare log returns:

```python
import numpy as np

returns = np.log(prices).diff().dropna()
r = 100 * returns
```

Fit ARCH(q):

```python
from arch import arch_model

model = arch_model(r, mean="Constant", vol="ARCH", p=5, dist="normal")
res = model.fit(disp="off")
print(res.summary())
```

Fit GARCH(1,1):

```python
from arch import arch_model

model = arch_model(r, mean="Constant", vol="GARCH", p=1, q=1, dist="t")
res = model.fit(disp="off")
print(res.summary())
```

Check squared standardized residual autocorrelation:

```python
import matplotlib.pyplot as plt
from statsmodels.graphics.tsaplots import plot_acf

std_resid = res.std_resid.dropna()
plot_acf(std_resid**2, lags=40)
plt.show()
```

Forecast variance:

```python
forecast = res.forecast(horizon=10, reindex=False)
var_h = forecast.variance.iloc[-1]
vol_h = np.sqrt(var_h)

print(var_h)
print(vol_h)
```

## Prophet

Install:

```python
!pip install prophet pandas
```

Basic forecast:

```python
from prophet import Prophet

m = Prophet(
    changepoint_prior_scale=0.05,
    seasonality_prior_scale=10.0,
    holidays_prior_scale=10.0,
    seasonality_mode="additive",
    changepoint_range=0.8,
    n_changepoints=25,
    interval_width=0.8,
)

# dataset must contain ds and y columns.
m.fit(dataset)

future = m.make_future_dataframe(periods=180, freq="D")
forecast = m.predict(future)

forecast[["ds", "yhat", "yhat_lower", "yhat_upper"]].head()
```

Logistic growth:

```python
from prophet import Prophet

dataset = dataset.copy()
dataset["cap"] = 1000
dataset["floor"] = 0

m = Prophet(growth="logistic", changepoint_prior_scale=0.05)
m.fit(dataset)
```

Custom monthly seasonality:

```python
m = Prophet()
m.add_seasonality(
    name="monthly",
    period=30.5,
    fourier_order=5,
    prior_scale=10,
    mode="additive",
)
```

Cross-validation:

```python
from prophet.diagnostics import cross_validation

df_cv = cross_validation(
    m,
    initial="730 days",
    period="31 days",
    horizon="365 days",
)
```

Regressors:

```python
m = Prophet(holidays=holidays)
m.add_country_holidays(country_name="US")
m.add_regressor("rain")
m.add_regressor("temp")

m.fit(bikerides)

future = m.make_future_dataframe(periods=0, freq="D")
future = future.merge(bikerides[["ds", "rain", "temp"]], on="ds")

forecast = m.predict(future)
```

## Keras LSTM

```python
from keras.layers import Dense, Dropout, Embedding, LSTM
from keras.models import Sequential

max_features = 1024

model = Sequential()
model.add(Embedding(max_features, output_dim=256))
model.add(LSTM(128))
model.add(Dropout(0.5))
model.add(Dense(1, activation="sigmoid"))

model.compile(loss="binary_crossentropy", optimizer="rmsprop", metrics=["accuracy"])

model.fit(x_train, y_train, batch_size=16, epochs=10)
score = model.evaluate(x_test, y_test, batch_size=16)
```

## PyTorch RNN/LSTM Forecasting

Install:

```python
!pip install numpy torch
```

Window dataset:

```python
import numpy as np
import torch
from torch.utils.data import Dataset


class WindowDataset(Dataset):
    def __init__(self, y: np.ndarray, window: int):
        y = np.asarray(y, dtype=np.float32)
        self.y = y
        self.window = window

    def __len__(self) -> int:
        return max(0, len(self.y) - self.window)

    def __getitem__(self, idx: int):
        x = self.y[idx : idx + self.window]
        target = self.y[idx + self.window]
        x = torch.from_numpy(x).unsqueeze(-1)
        target = torch.tensor(target).unsqueeze(-1)
        return x, target
```

LSTM regressor:

```python
import torch.nn as nn


class LSTMRegressor(nn.Module):
    def __init__(self, input_size=1, hidden_size=64, num_layers=1, dropout=0.0):
        super().__init__()
        self.lstm = nn.LSTM(
            input_size=input_size,
            hidden_size=hidden_size,
            num_layers=num_layers,
            batch_first=True,
            dropout=dropout if num_layers > 1 else 0.0,
        )
        self.head = nn.Linear(hidden_size, 1)

    def forward(self, x):
        out, _ = self.lstm(x)
        last = out[:, -1, :]
        return self.head(last)
```

Training loop:

```python
import torch
import torch.nn as nn
from torch.utils.data import DataLoader

window = 30
ds = WindowDataset(y_train, window=window)
dl = DataLoader(ds, batch_size=64, shuffle=True, drop_last=True)

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model = LSTMRegressor(hidden_size=128, num_layers=2, dropout=0.1).to(device)

loss_fn = nn.MSELoss()
opt = torch.optim.Adam(model.parameters(), lr=1e-3)

model.train()
for epoch in range(10):
    total = 0.0
    for x, target in dl:
        x = x.to(device)
        target = target.to(device)

        pred = model(x)
        loss = loss_fn(pred, target)

        opt.zero_grad()
        loss.backward()
        nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        opt.step()

        total += loss.item() * x.size(0)

    print(f"epoch={epoch} mse={total / len(ds):.6f}")
```

One-step prediction:

```python
model.eval()
with torch.no_grad():
    x = torch.from_numpy(y_last_window.astype(np.float32)).unsqueeze(0).unsqueeze(-1)
    x = x.to(device)
    y_next = model(x).cpu().numpy().ravel()[0]
```

## Decision Guide

```text
Is the series stationary?
|
+-- Yes
|   +-- ACF cuts off and PACF decays: MA(q)
|   +-- PACF cuts off and ACF decays: AR(p)
|   +-- ACF and PACF both decay: ARMA(p,q)
|   +-- Squared residuals are autocorrelated: ARCH/GARCH
|
+-- No
    +-- Trend / unit root: ARIMA(p,d,q)
    +-- Seasonality: SARIMA(p,d,q)(P,D,Q)s
    +-- Holidays or events: Prophet-style model or regressors
    +-- External variables: ARIMAX / SARIMAX with exog
```

