# Li-ion Battery Remaining Useful Life (RUL) Prediction

Predicting how many discharge cycles a lithium-ion cell has left before its capacity falls below a chosen threshold, using only measurements from a single discharge (duration, voltage, temperature), and testing on cells the model has never seen.

![Capacity fade of the three cells](capacity_fade.png)

## Summary

- **Data:** three real NASA lab cells (B0005, B0006, B0007), 163 discharge cycles each.
- **Task:** regression. Predict RUL in cycles until capacity first drops to 1.5 Ah.
- **Validation:** leave-one-cell-out. Train on two cells, test on the third, rotate through all three.
- **Result:** the best models cut the average error from about 27 cycles (median baseline) to about 21 cycles. Accuracy varies a lot between cells, and early-life predictions can be off by tens of cycles. With only three cells, this is a small demonstration, not a deployable model.

## Data

**Source:** NASA Prognostics Center of Excellence, Li-ion Battery Aging Dataset (B. Saha and K. Goebel, 2007, NASA Ames Research Center). Please cite the original providers if you reuse it. The dataset's metadata lists no license, so the raw `.mat` files are **not** included in this repository.

| Item | Value |
|---|---|
| Cells | B0005, B0006, B0007 (18650 Li-ion, 2 Ah rated) |
| Ambient temperature | 24 °C |
| Discharge cycles per cell | 163 (489 in total) |
| Starting capacity | about 1.86, 2.04 and 1.89 Ah |
| Features per cycle | discharge time, mean and minimum voltage, mean and maximum temperature, capacity |

From each discharge cycle I extract summary statistics and save them to `data/discharge_cycles.csv` (489 rows).

**Note:** discharge cut-off voltages differ between cells in the NASA description (2.7 V, 2.5 V and 2.2 V for B0005, B0006 and B0007), so capacity is not perfectly comparable across cells.

## Method

**RUL label.** RUL = (first cycle where capacity <= 1.5 Ah) minus the current cycle. Cycles after the crossing are dropped, leaving 291 rows: B0005 crosses at cycle 95, B0006 at 74, and B0007 at 122.

**Why 1.5 Ah and not NASA's 1.4 Ah?** B0007 never reaches 1.4 Ah (its lowest capacity is about 1.4005 Ah), so its true end of life is not observed. A 1.5 Ah analysis threshold lets all three cells be labeled. This is my own choice, not NASA's end-of-life criterion. I use the first crossing because capacity occasionally rises slightly between cycles.

**Features.** Discharge-curve shape only: discharge time, mean and minimum voltage, mean and maximum temperature. Some models also receive capacity.

**Validation.** Leave-one-cell-out cross-validation, because rows from one cell are strongly correlated and a random split would look far better than reality.

**Models.** Median baseline, linear regression on capacity only, Random Forest (300 trees), and XGBoost (200 trees, depth 2, learning rate 0.05), each with and without capacity where relevant. No heavy tuning, given the small data.

## Results

Mean absolute error in cycles on the held-out cell (lower is better):

| Model | B0005 | B0006 | B0007 | Mean |
|---|---:|---:|---:|---:|
| Median baseline | 23.8 | 22.6 | 33.3 | 26.6 |
| Linear (capacity only) | 8.3 | 35.9 | 23.7 | 22.6 |
| Random Forest | 14.1 | 27.3 | 21.6 | 21.0 |
| XGBoost | 10.2 | 28.3 | 23.4 | 20.6 |
| Random Forest + capacity | 14.9 | 27.0 | 22.7 | 21.6 |
| XGBoost + capacity | 10.4 | 28.1 | 24.7 | 21.1 |

![Predicted vs actual RUL for each held-out cell](rul_predictions.png)

**What the results show**

- Discharge-curve features carry real signal: predicted RUL falls as cells age and is most accurate close to the threshold.
- Gains over the median baseline are modest, and the models differ from each other by only about one cycle on average, so no model is clearly best.
- B0006 (higher starting capacity, faster fade) is predicted worse than the median baseline by every model. Models trained on the other two cells do not transfer well to it.
- Adding capacity does not help on average. I also tried fade-rate features, and they did not improve the average error meaningfully.

## Limitations

- Only three cells from one lab, one temperature, and one chemistry. Results say little about other batteries.
- Three independent degradation curves are too few to estimate how well this would generalize. Error differs strongly between cells.
- The 1.5 Ah threshold is a choice made so every cell could be labeled.
- Cut-off voltages differ across cells.
- Small numerical differences may appear with other library versions.

## Repository contents

| Path | Description |
|---|---|
| `notebooks/01_battery_rul.ipynb` | Loading, labeling, modeling and plots |
| `data/discharge_cycles.csv` | Per-cycle summary extracted from the NASA files |
| `capacity_fade.png`, `rul_predictions.png` | Figures used above |
| `data/raw/` | Place the NASA `.mat` files here (not committed) |
| `requirements.txt` | Python dependencies |

## How to run

1. Download `B0005.mat`, `B0006.mat` and `B0007.mat` from the NASA Prognostics Data Repository (copies are also distributed through MathWorks support files) and place them in `data/raw/`.
2. Install dependencies and open the notebook:

```bash
git clone https://github.com/Vicky-042/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
jupyter notebook notebooks/01_battery_rul.ipynb
```

3. Run all cells. The first cell rebuilds `data/discharge_cycles.csv` from the raw files.

## Possible next steps

- Add more cells (for example the fourth NASA cell or another public dataset) and re-test across cells.
- Report prediction intervals instead of single values.
- Try alternative end-of-life definitions and check how sensitive the results are.

## Author

Vignesh | [GitHub](https://github.com/Vicky-042)
