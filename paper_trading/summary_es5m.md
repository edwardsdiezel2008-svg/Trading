# MES Paper Trading (5min) — updated 2026-12-10T00:18:13.347651+00:00

Latest bar: 2026-12-10 00:05:00 · 36,760 bars of history · $100,000 starting capital per strategy

| Strategy | Position | Equity | Total Return | Sharpe | Trades |
|---|---|---|---|---|---|
| *Buy & Hold (benchmark)* | — | $96,043 | -4.0% | — | 1 |
| Keltner_Breakout(20,m=2.0) | LONG | $104,148 | +4.1% | 0.76 | 555 |
| Donchian_Breakout(20) | LONG | $102,905 | +2.9% | 0.54 | 865 |
| Opening_Range_Breakout(6) | LONG | $102,823 | +2.8% | 0.58 | 274 |
| ORB_ATR_Target(6,1.5xATR) | FLAT | $101,326 | +1.3% | 0.46 | 625 |
| Inside_Bar_Breakout(0.6) | SHORT | $101,049 | +1.0% | 0.21 | 268 |
| Bollinger_Reversion(20,2sd) | SHORT | $100,290 | +0.3% | 0.08 | 1280 |
| ZScore_Reversion(20,z=2.0) | SHORT | $100,174 | +0.2% | 0.06 | 1441 |
| VWAP_Reversion(20,2%) | FLAT | $100,000 | +0.0% | — | 0 |
| Stochastic_Reversion(14,20/80) | SHORT | $99,562 | -0.4% | -0.11 | 1372 |
| RSI_Reversion(14,30/70) | FLAT | $99,122 | -0.9% | -0.40 | 987 |
| TPO_Reversion(60,p=5) | FLAT | $98,573 | -1.4% | -0.36 | 2804 |
| Supertrend(10,m=3.0) | FLAT | $97,157 | -2.8% | -1.04 | 207 |
| MA_Crossover(10/50) | FLAT | $97,141 | -2.9% | -0.95 | 312 |
| MACD_Momentum(12/26/9) | FLAT | $96,811 | -3.2% | -1.11 | 739 |
| Parabolic_SAR(af=0.02,max=0.2) | FLAT | $96,662 | -3.3% | -1.20 | 763 |
| ATR_Vol_Breakout(14,k=1.5) | FLAT | $96,492 | -3.5% | -1.28 | 151 |
| VolProfile_Reversion(30) | SHORT | $96,129 | -3.9% | -1.07 | 3985 |
| CCI_Reversion(20,100) | FLAT | $95,396 | -4.6% | -1.57 | 3009 |
| Engulfing_Reversal(0.3) | FLAT | $95,033 | -5.0% | -1.81 | 781 |
