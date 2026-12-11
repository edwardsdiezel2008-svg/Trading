# MES Paper Trading (5min) — updated 2026-12-11T15:18:28.770760+00:00

Latest bar: 2026-12-11 15:05:00 · 37,214 bars of history · $100,000 starting capital per strategy

| Strategy | Position | Equity | Total Return | Sharpe | Trades |
|---|---|---|---|---|---|
| *Buy & Hold (benchmark)* | — | $92,798 | -7.2% | — | 1 |
| Keltner_Breakout(20,m=2.0) | LONG | $103,892 | +3.9% | 0.70 | 565 |
| Donchian_Breakout(20) | LONG | $103,192 | +3.2% | 0.58 | 879 |
| Opening_Range_Breakout(6) | FLAT | $103,150 | +3.2% | 0.63 | 276 |
| ORB_ATR_Target(6,1.5xATR) | FLAT | $101,964 | +2.0% | 0.66 | 636 |
| Inside_Bar_Breakout(0.6) | SHORT | $101,424 | +1.4% | 0.27 | 272 |
| Bollinger_Reversion(20,2sd) | FLAT | $100,600 | +0.6% | 0.16 | 1296 |
| ZScore_Reversion(20,z=2.0) | FLAT | $100,564 | +0.6% | 0.16 | 1458 |
| VWAP_Reversion(20,2%) | FLAT | $100,000 | +0.0% | — | 0 |
| Stochastic_Reversion(14,20/80) | FLAT | $99,153 | -0.8% | -0.22 | 1389 |
| RSI_Reversion(14,30/70) | FLAT | $99,074 | -0.9% | -0.42 | 1002 |
| TPO_Reversion(60,p=5) | FLAT | $98,503 | -1.5% | -0.38 | 2836 |
| Supertrend(10,m=3.0) | FLAT | $97,157 | -2.8% | -1.03 | 207 |
| MA_Crossover(10/50) | FLAT | $97,141 | -2.9% | -0.95 | 312 |
| MACD_Momentum(12/26/9) | FLAT | $96,811 | -3.2% | -1.11 | 739 |
| Parabolic_SAR(af=0.02,max=0.2) | FLAT | $96,662 | -3.3% | -1.19 | 763 |
| ATR_Vol_Breakout(14,k=1.5) | FLAT | $96,492 | -3.5% | -1.27 | 151 |
| VolProfile_Reversion(30) | FLAT | $95,980 | -4.0% | -1.09 | 4034 |
| CCI_Reversion(20,100) | FLAT | $95,396 | -4.6% | -1.56 | 3009 |
| Engulfing_Reversal(0.3) | FLAT | $95,033 | -5.0% | -1.80 | 781 |
