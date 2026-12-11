# MES Paper Trading (5min) — updated 2026-12-11T20:47:35.574832+00:00

Latest bar: 2026-12-11 20:35:00 · 37,280 bars of history · $100,000 starting capital per strategy

| Strategy | Position | Equity | Total Return | Sharpe | Trades |
|---|---|---|---|---|---|
| *Buy & Hold (benchmark)* | — | $93,239 | -6.8% | — | 1 |
| Keltner_Breakout(20,m=2.0) | SHORT | $104,140 | +4.1% | 0.74 | 566 |
| Donchian_Breakout(20) | SHORT | $103,440 | +3.4% | 0.62 | 880 |
| Opening_Range_Breakout(6) | LONG | $103,144 | +3.1% | 0.63 | 277 |
| ORB_ATR_Target(6,1.5xATR) | LONG | $101,957 | +2.0% | 0.65 | 637 |
| Inside_Bar_Breakout(0.6) | SHORT | $101,437 | +1.4% | 0.27 | 274 |
| Bollinger_Reversion(20,2sd) | LONG | $100,360 | +0.4% | 0.10 | 1298 |
| ZScore_Reversion(20,z=2.0) | LONG | $100,291 | +0.3% | 0.09 | 1460 |
| VWAP_Reversion(20,2%) | FLAT | $100,000 | +0.0% | — | 0 |
| RSI_Reversion(14,30/70) | FLAT | $99,120 | -0.9% | -0.40 | 1005 |
| Stochastic_Reversion(14,20/80) | LONG | $98,982 | -1.0% | -0.27 | 1391 |
| TPO_Reversion(60,p=5) | LONG | $98,384 | -1.6% | -0.40 | 2839 |
| Supertrend(10,m=3.0) | FLAT | $97,157 | -2.8% | -1.03 | 207 |
| MA_Crossover(10/50) | FLAT | $97,141 | -2.9% | -0.95 | 312 |
| MACD_Momentum(12/26/9) | FLAT | $96,811 | -3.2% | -1.11 | 739 |
| Parabolic_SAR(af=0.02,max=0.2) | FLAT | $96,662 | -3.3% | -1.19 | 763 |
| ATR_Vol_Breakout(14,k=1.5) | FLAT | $96,492 | -3.5% | -1.27 | 151 |
| VolProfile_Reversion(30) | FLAT | $95,681 | -4.3% | -1.17 | 4037 |
| CCI_Reversion(20,100) | FLAT | $95,396 | -4.6% | -1.56 | 3009 |
| Engulfing_Reversal(0.3) | FLAT | $95,033 | -5.0% | -1.80 | 781 |
