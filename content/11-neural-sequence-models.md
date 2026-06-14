# 11. Neural Sequence Models

| Model | Core idea | Strength | Weakness |
|---|---|---|---|
| RNN | Recurrent hidden state | Simple sequence baseline | Vanishing gradients. |
| LSTM | Hidden state plus memory cell and gates | Longer dependencies | More parameters. |
| GRU | Gated recurrent unit without separate cell | Efficient memory model | Less expressive in some tasks. |

## Forecasting Setup

Typical supervised forecasting setup:

1. Choose a window length $L$.
2. Use $(y_{t-L},\ldots,y_{t-1})$ as input.
3. Predict $y_t$ or multiple future steps.
4. Split train/test by time, never by random shuffle across time.
5. Scale using training data only.

## Practical Notes

| Issue | Recommendation |
|---|---|
| Small dataset | Start with statistical baselines before deep learning. |
| Long horizon | Compare direct, recursive, and multi-output strategies. |
| Scale drift | Refit or monitor scaling assumptions. |
| Leakage risk | Fit scalers and feature engineering only on training data. |

