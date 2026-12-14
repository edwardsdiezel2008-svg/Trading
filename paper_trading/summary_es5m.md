# MES Paper Trading (5min) — updated 2026-12-14T11:18:47.299489+00:00

Latest bar: 2026-12-14 11:05:00 · 37,440 bars of history · $100,000 starting capital per strategy

| Strategy | Position | Equity | Total Return | Sharpe | Trades |
|---|---|---|---|---|---|
| *Buy & Hold (benchmark)* | — | $94,223 | -5.8% | — | 1 |
| Keltner_Breakout(20,m=2.0) | LONG | $103,832 | +3.8% | 0.68 | 571 |
| Donchian_Breakout(20) | LONG | $103,274 | +3.3% | 0.59 | 885 |
| Opening_Range_Breakout(6) | LONG | $102,903 | +2.9% | 0.58 | 281 |
| ORB_ATR_Target(6,1.5xATR) | FLAT | $101,736 | +1.7% | 0.57 | 642 |
| Inside_Bar_Breakout(0.6) | SHORT | $101,063 | +1.1% | 0.20 | 274 |
| ZScore_Reversion(20,z=2.0) | SHORT | $100,442 | +0.4% | 0.12 | 1465 |
| Bollinger_Reversion(20,2sd) | SHORT | $100,406 | +0.4% | 0.11 | 1302 |
| VWAP_Reversion(20,2%) | FLAT | $100,000 | +0.0% | — | 0 |
| RSI_Reversion(14,30/70) | FLAT | $99,396 | -0.6% | -0.26 | 1009 |
| Stochastic_Reversion(14,20/80) | SHORT | $99,179 | -0.8% | -0.21 | 1400 |
| TPO_Reversion(60,p=5) | SHORT | $98,468 | -1.5% | -0.38 | 2848 |
| Supertrend(10,m=3.0) | FLAT | $97,157 | -2.8% | -1.03 | 207 |
| MA_Crossover(10/50) | FLAT | $97,141 | -2.9% | -0.95 | 312 |
| MACD_Momentum(12/26/9) | FLAT | $96,811 | -3.2% | -1.10 | 739 |
| Parabolic_SAR(af=0.02,max=0.2) | FLAT | $96,662 | -3.3% | -1.19 | 763 |
| ATR_Vol_Breakout(14,k=1.5) | FLAT | $96,492 | -3.5% | -1.27 | 151 |
| VolProfile_Reversion(30) | SHORT | $95,690 | -4.3% | -1.16 | 4052 |
| CCI_Reversion(20,100) | FLAT | $95,396 | -4.6% | -1.55 | 3009 |
| Engulfing_Reversal(0.3) | FLAT | $95,033 | -5.0% | -1.80 | 781 |
