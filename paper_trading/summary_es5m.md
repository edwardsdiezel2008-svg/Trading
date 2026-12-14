# MES Paper Trading (5min) — updated 2026-12-14T14:18:19.495369+00:00

Latest bar: 2026-12-14 14:05:00 · 37,476 bars of history · $100,000 starting capital per strategy

| Strategy | Position | Equity | Total Return | Sharpe | Trades |
|---|---|---|---|---|---|
| *Buy & Hold (benchmark)* | — | $94,193 | -5.8% | — | 1 |
| Keltner_Breakout(20,m=2.0) | LONG | $103,820 | +3.8% | 0.68 | 571 |
| Donchian_Breakout(20) | LONG | $103,091 | +3.1% | 0.55 | 887 |
| Opening_Range_Breakout(6) | LONG | $102,892 | +2.9% | 0.57 | 281 |
| ORB_ATR_Target(6,1.5xATR) | FLAT | $101,736 | +1.7% | 0.57 | 642 |
| Inside_Bar_Breakout(0.6) | LONG | $101,112 | +1.1% | 0.21 | 275 |
| Bollinger_Reversion(20,2sd) | SHORT | $100,464 | +0.5% | 0.12 | 1303 |
| ZScore_Reversion(20,z=2.0) | SHORT | $100,457 | +0.5% | 0.13 | 1466 |
| VWAP_Reversion(20,2%) | FLAT | $100,000 | +0.0% | — | 0 |
| RSI_Reversion(14,30/70) | FLAT | $99,384 | -0.6% | -0.27 | 1010 |
| Stochastic_Reversion(14,20/80) | FLAT | $99,197 | -0.8% | -0.21 | 1401 |
| TPO_Reversion(60,p=5) | FLAT | $98,462 | -1.5% | -0.38 | 2848 |
| Supertrend(10,m=3.0) | FLAT | $97,157 | -2.8% | -1.03 | 207 |
| MA_Crossover(10/50) | FLAT | $97,141 | -2.9% | -0.95 | 312 |
| MACD_Momentum(12/26/9) | FLAT | $96,811 | -3.2% | -1.10 | 739 |
| Parabolic_SAR(af=0.02,max=0.2) | FLAT | $96,662 | -3.3% | -1.18 | 763 |
| ATR_Vol_Breakout(14,k=1.5) | FLAT | $96,492 | -3.5% | -1.27 | 151 |
| VolProfile_Reversion(30) | FLAT | $95,671 | -4.3% | -1.16 | 4054 |
| CCI_Reversion(20,100) | FLAT | $95,396 | -4.6% | -1.55 | 3009 |
| Engulfing_Reversal(0.3) | FLAT | $95,033 | -5.0% | -1.79 | 781 |
