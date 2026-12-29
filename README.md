# F1 Tyre Degradation: 2025 Bahrain and Spanish Grands Prix

How fast do tyres lose pace, and does a model built on one race work on another?

## Part 1: Bahrain
An analysis of 972 clean race laps.

![Lap time vs tyre age by compound](chart.png)

### Findings
- **Older tyres were slower:** about 0.10 to 0.11 s per lap of tyre age, assuming a fuel effect of 0.06 s per lap.
- **The fuel assumption matters:** testing 0.04 to 0.08 s gave 0.06 to 0.17 s per lap, so the compounds can't be ranked.
- **A straight line was enough:** tyre age explained 58 to 67% of the variation in adjusted lap time.

### Method
Removed lap 1, pit laps and unusually slow laps, adjusted for fuel burn, compared each lap with the driver's own median, and fitted lines by least squares.

## Part 2: testing the model on Spain
The soft and medium lines from Bahrain, scored on 999 clean laps from Spain without refitting.

![Bahrain's lines against Spain's laps](spain_test_chart.png)

| R² | Soft | Medium |
|---|---|---|
| Bahrain line on Bahrain | 0.66 | 0.58 |
| Bahrain line on Spain | 0.17 | 0.26 |
| Spain's own line | 0.22 | 0.37 |

- **The model only partly carries over.** Most of the drop is not overfitting, because even Spain's own line scores low.
- **Mediums lost pace more slowly in Spain:** 0.065 s per lap against 0.097 in Bahrain, and lower at all three fuel assumptions. For softs, the answer depends on the fuel assumption.
- **The late safety car explains part of the soft result.** Using only the laps before it, R² on Spain rises to 0.36 for softs but slips to 0.21 for mediums.

## Limitations
Two races only. The fuel effect is assumed, not measured. Spain has only 6 clean laps on hard tyres, so hards are not tested. Track improvement, traffic and tyre management are not separated out.

## Tools
Python, pandas, SQLite, NumPy, Matplotlib, OpenF1 API.

Open in Colab: [Part 1, Bahrain](https://colab.research.google.com/github/LuizB77/f1-tyre-degradation/blob/main/f1_tyre_degradation.ipynb) | [Part 2, Spain test](https://colab.research.google.com/github/LuizB77/f1-tyre-degradation/blob/main/f1_tyre_spain_test.ipynb)
