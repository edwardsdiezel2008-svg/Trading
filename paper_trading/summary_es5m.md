# MES Paper Trading (5min) — updated 2026-12-10T07:18:41.599959+00:00

Latest bar: 2026-12-10 07:05:00 · 36,843 bars of history · $100,000 starting capital per strategy

| Strategy | Position | Equity | Total Return | Sharpe | Trades |
|---|---|---|---|---|---|
| *Buy & Hold (benchmark)* | — | $95,217 | -4.8% | — | 1 |
| Keltner_Breakout(20,m=2.0) | LONG | $104,112 | +4.1% | 0.75 | 557 |
| Donchian_Breakout(20) | LONG | $102,861 | +2.9% | 0.53 | 869 |
| Opening_Range_Breakout(6) | SHORT | $102,556 | +2.6% | 0.52 | 275 |
| ORB_ATR_Target(6,1.5xATR) | SHORT | $101,436 | +1.4% | 0.49 | 629 |
| Inside_Bar_Breakout(0.6) | SHORT | $101,365 | +1.4% | 0.26 | 268 |
| Bollinger_Reversion(20,2sd) | SHORT | $100,149 | +0.1% | 0.05 | 1283 |
| VWAP_Reversion(20,2%) | FLAT | $100,000 | +0.0% | — | 0 |
| ZScore_Reversion(20,z=2.0) | SHORT | $99,937 | -0.1% | -0.01 | 1444 |
| Stochastic_Reversion(14,20/80) | SHORT | $99,188 | -0.8% | -0.22 | 1375 |
| RSI_Reversion(14,30/70) | FLAT | $98,939 | -1.1% | -0.49 | 988 |
| TPO_Reversion(60,p=5) | SHORT | $98,552 | -1.4% | -0.37 | 2806 |
| Supertrend(10,m=3.0) | FLAT | $97,157 | -2.8% | -1.04 | 207 |
| MA_Crossover(10/50) | FLAT | $97,141 | -2.9% | -0.95 | 312 |
| MACD_Momentum(12/26/9) | FLAT | $96,811 | -3.2% | -1.11 | 739 |
| Parabolic_SAR(af=0.02,max=0.2) | FLAT | $96,662 | -3.3% | -1.19 | 763 |
| ATR_Vol_Breakout(14,k=1.5) | FLAT | $96,492 | -3.5% | -1.28 | 151 |
| VolProfile_Reversion(30) | FLAT | $96,079 | -3.9% | -1.08 | 3990 |
| CCI_Reversion(20,100) | FLAT | $95,392 | -4.6% | -1.57 | 3009 |
| Engulfing_Reversal(0.3) | FLAT | $95,033 | -5.0% | -1.81 | 781 |
