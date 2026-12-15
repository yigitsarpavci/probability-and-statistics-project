# Probability & Statistics Project: Operation Sentinel

[![CI](https://github.com/yigitsarpavci/probability-and-statistics-project/actions/workflows/ci.yml/badge.svg)](https://github.com/yigitsarpavci/probability-and-statistics-project/actions/workflows/ci.yml)
[![Security: CodeQL](https://img.shields.io/badge/security-CodeQL%20%7C%20Dependabot-success?logo=github)](https://github.com/yigitsarpavci/probability-and-statistics-project/security)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A statistical analysis of a fictional survivor settlement, written as one executed Jupyter notebook ([`Operation_Sentinel.ipynb`](Operation_Sentinel.ipynb)) with Python, NumPy, pandas and SciPy. Seven tasks, each with the method, the code, the output and a plain-language conclusion for the decision makers: arrival modeling, capacity planning, Naive Bayes classification, hypothesis testing, regression, the Central Limit Theorem and a forecast.

This was the course project of CMPE 343 (Probability and Statistics) at Boğaziçi University, completed in a group of three. The notebook is saved with all outputs, so every table and plot can be read on GitHub without running anything.

---

## What the notebook answers

| Task | Question | Method | Result |
|---|---|---|---|
| **1. Arrivals** | How many survivors arrive per minute? | Poisson model, maximum-likelihood rate, chi-square goodness of fit | 4.5 arrivals per minute; Poisson fits well, with a mild time-of-day effect (p = 0.0025 on 10,080 minutes) |
| **2. Capacity** | How many screening stations minimize cost? | Expected cost `2C + 5·E[max(0, N − C)]` over the full Poisson distribution, sensitivity to the arrival rate | **5 stations**; a 6th is needed at about +13% arrivals |
| **3. Classification** | Which "survivors" are disguised androids (AY-IH)? | Naive Bayes on categorical features (Laplace smoothing) and on continuous features (Gaussian), stratified 80/20 split, cost-based threshold | Gaussian model at threshold 0.25 catches about 98% of androids and clears about 97% of humans on held-out data |
| **4. Two methods** | Does Method A score confirmed androids higher than Method B? | F-test for variances, Welch two-sample t-test | Yes (p ≈ 0.0003); a fair comparison would also need data on humans |
| **5. Trend** | Are confirmed cases increasing? | Simple linear regression, t-test on the slope, residual diagnostics | About +0.9 cases per month, R² = 0.74 |
| **6. Screening time** | Does the average screening time meet the 120 s target? | Central Limit Theorem, confidence interval, chi-square normality test, Q-Q plot | Mean 95% CI 108.9–111.8 s |
| **7. Forecast** | What will June 2043 look like? | Confidence and prediction intervals from the regression | About 68 cases expected, but the 95% prediction interval reaches 80.5, above the capacity of 70 |

The final section of the notebook turns the seven results into one recommendation: run 5 stations now, use the Gaussian screen with mandatory verification of every flagged person, gather data on humans to compare the two methods properly, and expand capacity before mid-2043.

---

## Selected figures

| | |
|:--:|:--:|
| ![Arrivals vs Poisson](docs/figures/arrivals-vs-poisson.png) | ![Station cost](docs/figures/station-cost.png) |
| Observed arrivals per minute against the fitted Poisson distribution | Expected cost against the number of stations, minimum at 5 |
| ![Threshold](docs/figures/classification-threshold.png) | ![Forecast](docs/figures/forecast-june-2043.png) |
| Missed androids and false alarms as the classification threshold moves | Regression forecast for June 2043 with confidence and prediction intervals |

---

## Design choices worth a look

- **Decisions follow costs, not averages.** The number of stations is chosen from the whole arrival distribution and the cost ratio, and the classification threshold follows from the relative cost of a missed android and a false alarm (3 : 1 gives 0.25).
- **No leakage.** Priors, conditional probabilities, means and variances come from the training set only; the threshold comes from the stated cost ratio and is not tuned on the test set. Both classifiers use the same subjects, so they are compared on equal terms.
- **Prediction interval, not just a prediction.** The June 2043 point forecast is below capacity, but the prediction interval is not, and that changes the recommendation.
- **Reproducible.** One fixed seed (`343`) drives the split and every random draw.

---

## Running it

The notebook reads seven CSV files that belong to the course and are **not** redistributed here (`survivor_arrivals`, `categorical_characteristics`, `continuous_characteristics`, `method_A_scores`, `method_B_scores`, `ayih_trend_history`, `screening_times`). With the files in a `Datasets/` folder next to the notebook:

```bash
pip install -r requirements.txt
jupyter notebook Operation_Sentinel.ipynb   # run all cells, top to bottom
```

Python 3.10 or newer. Without the data you can still read every result in the saved notebook.

---

## Known Limitations

- The data are synthetic and come from a course scenario; the results illustrate the methods, not a real population.
- Task 4 compares two methods only on confirmed androids, so it cannot say which method is better overall.
- The linear trend of Task 5 is extrapolated six months ahead; the prediction interval states that uncertainty but assumes the trend stays linear.

---

## License

[MIT](LICENSE)
