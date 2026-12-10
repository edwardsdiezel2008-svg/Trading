# MES Paper Trading (5min) — updated 2026-12-10T19:18:41.307328+00:00

Latest bar: 2026-12-10 19:05:00 · 36,987 bars of history · $100,000 starting capital per strategy

| Strategy | Position | Equity | Total Return | Sharpe | Trades |
|---|---|---|---|---|---|
| *Buy & Hold (benchmark)* | — | $93,196 | -6.8% | — | 1 |
| Keltner_Breakout(20,m=2.0) | SHORT | $103,222 | +3.2% | 0.59 | 562 |
| Donchian_Breakout(20) | SHORT | $102,927 | +2.9% | 0.54 | 876 |
| Opening_Range_Breakout(6) | SHORT | $102,905 | +2.9% | 0.59 | 275 |
| ORB_ATR_Target(6,1.5xATR) | FLAT | $101,826 | +1.8% | 0.62 | 631 |
| Bollinger_Reversion(20,2sd) | LONG | $101,279 | +1.3% | 0.32 | 1296 |
| ZScore_Reversion(20,z=2.0) | LONG | $100,804 | +0.8% | 0.22 | 1453 |
| Inside_Bar_Breakout(0.6) | SHORT | $100,477 | +0.5% | 0.10 | 262 |
| VWAP_Reversion(20,2%) | FLAT | $100,000 | +0.0% | — | 0 |
| RSI_Reversion(14,30/70) | FLAT | $99,208 | -0.8% | -0.36 | 996 |
| Stochastic_Reversion(14,20/80) | LONG | $98,539 | -1.5% | -0.40 | 1380 |
| TPO_Reversion(60,p=5) | FLAT | $98,428 | -1.6% | -0.40 | 2818 |
| Supertrend(10,m=3.0) | FLAT | $97,157 | -2.8% | -1.03 | 207 |
| MA_Crossover(10/50) | FLAT | $97,141 | -2.9% | -0.95 | 312 |
| MACD_Momentum(12/26/9) | FLAT | $96,811 | -3.2% | -1.11 | 739 |
| Parabolic_SAR(af=0.02,max=0.2) | FLAT | $96,662 | -3.3% | -1.19 | 763 |
| ATR_Vol_Breakout(14,k=1.5) | FLAT | $96,492 | -3.5% | -1.28 | 151 |
| VolProfile_Reversion(30) | FLAT | $95,853 | -4.1% | -1.14 | 3999 |
| CCI_Reversion(20,100) | FLAT | $95,412 | -4.6% | -1.55 | 3010 |
| Engulfing_Reversal(0.3) | FLAT | $95,033 | -5.0% | -1.81 | 781 |
