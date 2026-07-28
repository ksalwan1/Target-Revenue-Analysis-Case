# OECD Government Debt Forecasting

Forecasting central government debt-to-GDP for OECD countries from 2024–2028, built as a client engagement for a real estate investment firm deciding where debt stability makes property returns most defensible. The core question — *which country manages its debt best over the next five years* — is translated into a predictive modelling problem and answered with a model that can be stress-tested under alternative economic scenarios.

**Stack:** Python · pandas · NumPy · statsmodels · matplotlib

---

## The problem

Debt-to-GDP is extremely persistent — a country at 100% this year sits near 100% next year — so modelling the *level* just reproduces each country's band and explains almost no movement. Instead, the model predicts the **annual change** in debt-to-GDP, which isolates direction of travel and matches the standard debt-dynamics identity (change in the ratio = primary deficit + the gap between effective interest rate and nominal growth).

Every predictor is **lagged one year**. A 2025 forecast can't use 2025 data that doesn't exist yet, so the model only ever uses information available a year in advance — which also mirrors the real transmission lag from economic shock to public finances. Because no lagged value of the dependent variable is used, forecasts are produced in a single prediction step from a synthetic future dataset rather than a recursive loop.

## Data pipeline

Consolidates six raw source files (one Excel debt file plus five World Bank predictor CSVs) arriving in three incompatible layouts into a single tidy panel: **36 OECD countries × 2010–2023**.

- Reshapes wide "one column per year" World Bank files into long country-year rows and merges them onto the debt panel
- Maps inconsistent country naming between the IMF debt file and World Bank files
- Loads two extra years at the front (2008–2009) so the lag chain leaves 2010 intact
- Builds derived variables: nominal GDP growth, current account scaled to % of GDP, a time trend, and a COVID dummy for 2020–2021
- **Nothing is imputed** — rows with missing inputs are dropped and the resulting sample is reported

## Models

Five specifications, all estimated and scored on identical rows so their errors are comparable. Two are deliberately naive benchmarks, included so the value added by the economic drivers is *measured* rather than assumed. Split is by time (train ≤ 2021, test 2022–2023), because a forecasting model must be judged on periods it hasn't seen.

| # | Specification | Target |
|---|---------------|--------|
| 1 | Time trend only | Level |
| 2 | Prior-year level (random walk) | Level |
| 3 | COVID dummy only | Change |
| **4** | **Economic drivers + COVID dummy** | **Change** |
| 5 | Model 4 + prior-year level | Change |

**Model 4 is the recommended specification.** The random walk (Model 2) posts a lower error, but it has no economic content and produces an identical forecast under a boom and a severe recession — so it can't answer the question the client actually asked. Model 4 trades a small amount of backward-looking accuracy for a forecast where every coefficient is an economic lever that responds to scenario assumptions. All six coefficient signs match economic theory, which is the check against a model that fits well by fitting noise.

## Validation & forecasting

- Out-of-sample MAPE and adjusted R² reported across all five models; fit for the change variable is argued from an actual-vs-predicted chart and MAPE, not R² (which is low by construction for a change target)
- Per-country error is reported separately — aggregate accuracy isn't enough when the recommendation rests on one country
- Prediction ranges at 80% confidence
- The validated model is **refitted on the full 2010–2023 window** before forecasting, so the deployed model uses every available observation
- Three scenarios (base / adverse / optimistic) run the same model over different assumed driver paths, with the risk threshold defined *before* running to avoid cherry-picking

## Limitations (disclosed, not hidden)

- Debt measure is central government only, so federal countries look understated vs unitary ones
- GDP growth is computed from nominal USD GDP, mixing real growth with exchange-rate movement (notably Japan, Türkiye)
- Real interest rate excluded — 19 of 37 OECD countries have zero observations, including every euro-area member
- Japan dropped — no tax-revenue observations in the window, removing the highest-debt case
- The uncertainty band is a conservative accumulation, not a formal confidence interval

An appendix documents, with coverage numbers, why four supplied datasets were excluded.

---

