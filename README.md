# F1 Tyre Degradation: 2025 Bahrain Grand Prix

How fast do tyres lose pace? An analysis of 972 clean race laps.

![Lap time vs tyre age by compound](chart.png)

## Findings
- **Older tyres were slower:** about 0.10 to 0.11 s per lap of tyre age, assuming a fuel effect of 0.06 s per lap.
- **The fuel assumption matters:** testing 0.04 to 0.08 s gave 0.06 to 0.17 s per lap, so the compounds can't be ranked.
- **A straight line was enough:** tyre age explained 58 to 67% of the variation in adjusted lap time.

## Method
Removed lap 1, pit laps and unusually slow laps, adjusted for fuel burn, compared each lap with the driver's own median, and fitted lines by least squares.

## Limitations
One race only. Track improvement, traffic and tyre management are not separated out.

## Tools
Python, pandas, SQLite, NumPy, Matplotlib, OpenF1 API.

[Open the notebook in Colab](https://colab.research.google.com/github/LuizB77/f1-tyre-degradation/blob/main/f1_tyre_degradation.ipynb)
