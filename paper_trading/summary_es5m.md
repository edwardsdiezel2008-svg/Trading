# MES Paper Trading (5min) — updated 2026-12-11T03:30:47.765429+00:00

Latest bar: 2026-12-11 03:15:00 · 37,073 bars of history · $100,000 starting capital per strategy

| Strategy | Position | Equity | Total Return | Sharpe | Trades |
|---|---|---|---|---|---|
| *Buy & Hold (benchmark)* | — | $92,432 | -7.6% | — | 1 |
| Keltner_Breakout(20,m=2.0) | SHORT | $103,512 | +3.5% | 0.64 | 562 |
| Donchian_Breakout(20) | SHORT | $103,217 | +3.2% | 0.58 | 876 |
| Opening_Range_Breakout(6) | SHORT | $103,195 | +3.2% | 0.64 | 275 |
| ORB_ATR_Target(6,1.5xATR) | FLAT | $101,826 | +1.8% | 0.61 | 631 |
| Bollinger_Reversion(20,2sd) | LONG | $101,358 | +1.4% | 0.34 | 1299 |
| ZScore_Reversion(20,z=2.0) | FLAT | $100,938 | +0.9% | 0.26 | 1456 |
| Inside_Bar_Breakout(0.6) | SHORT | $100,767 | +0.8% | 0.15 | 262 |
| VWAP_Reversion(20,2%) | FLAT | $100,000 | +0.0% | — | 0 |
| RSI_Reversion(14,30/70) | FLAT | $99,198 | -0.8% | -0.36 | 997 |
| Stochastic_Reversion(14,20/80) | LONG | $98,674 | -1.3% | -0.36 | 1384 |
| TPO_Reversion(60,p=5) | LONG | $98,506 | -1.5% | -0.38 | 2828 |
| Supertrend(10,m=3.0) | FLAT | $97,157 | -2.8% | -1.03 | 207 |
| MA_Crossover(10/50) | FLAT | $97,141 | -2.9% | -0.95 | 312 |
| MACD_Momentum(12/26/9) | FLAT | $96,811 | -3.2% | -1.11 | 739 |
| Parabolic_SAR(af=0.02,max=0.2) | FLAT | $96,662 | -3.3% | -1.19 | 763 |
| ATR_Vol_Breakout(14,k=1.5) | FLAT | $96,492 | -3.5% | -1.28 | 151 |
| VolProfile_Reversion(30) | LONG | $95,806 | -4.2% | -1.15 | 4010 |
| CCI_Reversion(20,100) | FLAT | $95,412 | -4.6% | -1.55 | 3010 |
| Engulfing_Reversal(0.3) | FLAT | $95,033 | -5.0% | -1.80 | 781 |
