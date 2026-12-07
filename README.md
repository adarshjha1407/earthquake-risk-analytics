# Earthquake Risk Analytics

### Regional earthquake probability forecasting and parametric insurance pricing

Can 60 years of earthquake history tell us how likely a strong earthquake is in a region next year, and what an insurer should charge to cover it?

This project uses the full USGS catalogue of M ≥ 5.5 earthquakes from 1965 to 2025 to estimate the **annual probability of at least one M ≥ 6.0 earthquake** in every 5° × 5° region of the world. It compares statistical and machine-learning models against simple historical baselines, then turns those probabilities into **illustrative parametric insurance premiums**. An interactive Streamlit app walks through the whole analysis in ten stages.

![Streamlit app overview](docs/images/01_overview.png)

---

## Highlights

- **28,557 earthquakes** (M ≥ 5.5, 1965–2025) aggregated into **722 regions** and **36,822 region-years**
- **Five models compared:** historical-frequency baseline, Logistic Regression, Complementary Log-Log, Random Forest and CART
- **Best model:** Random Forest, with ROC-AUC 0.892 and Brier score 0.0638. It beats the historical baseline by only about 1%.
- **2026 risk map** with a probability for every modelled region
- **Insurance calculator:** probability × payout ÷ target loss ratio, with a backtest showing why risk-based pricing beats flat pricing

---

## Research question

> Can a region's historical earthquake activity help estimate the probability of at least one magnitude 6.0+ earthquake occurring there in the following year?

The analysis focuses on three questions:

1. What geographical and historical patterns appear in earthquake activity?
2. Do machine-learning models outperform simple historical-frequency approaches?
3. How can regional earthquake probabilities be turned into insurance premiums?

The goal is an annual **regional occurrence probability**, not an exact date, a city-level hazard or a property-damage estimate.

## Dataset

| Attribute | Details |
|---|---|
| Source | [USGS Earthquake Catalog](https://earthquake.usgs.gov/fdsnws/event/1/) |
| Period | 1965–2025 |
| Recorded events | 28,557 |
| Minimum magnitude | 5.5 |
| Prediction target | At least one M ≥ 6.0 earthquake per region-year |
| Spatial unit | 5° × 5° latitude–longitude grid cell |
| Modelled regions | 722 |
| Region-year observations | 36,822 |
| Evaluation period | 2016–2025 (7,220 region-years, 763 positive) |

![Exploratory data analysis: global earthquake map](docs/images/03_explore_data.png)

## Methodology

| Stage | Method | Objective |
|---|---|---|
| 1. Data preparation | Cleaning, validation, depth and magnitude-type classification | Consistent earthquake records |
| 2. Exploratory analysis | Distributions, annual counts, maps, plate boundaries | Identify seismic patterns and data limits |
| 3. Feature engineering | Regional aggregation, recent counts, strongest magnitude, time since last strong event, long-term rates | Turn history into model inputs |
| 4. Predictive modelling | Historical baseline, Logistic, Cloglog, Random Forest, CART | Estimate annual regional probabilities |
| 5. Evaluation | Chronological split, ROC-AUC, Brier score, calibration, rolling-origin checks | Assess ranking and probability accuracy |
| 6. Insurance pricing | Expected payout, target loss ratio, risk tiers, experience adjustment | Translate probabilities into premiums |

## Model performance

Results for the 2016–2025 evaluation period:

| Model | ROC-AUC ↑ | Brier score ↓ |
|---|---:|---:|
| **Random Forest** | **0.8922** | **0.06383** |
| Historical-frequency baseline | 0.8896 | 0.06445 |
| CART | 0.8881 | 0.06503 |
| Logistic Regression | 0.8821 | 0.06487 |
| Complementary Log-Log | 0.8788 | 0.06522 |
| Constant-probability baseline | 0.5000 | 0.09453 |

![Model evaluation: ROC curves and Brier scores](docs/images/07_evaluation.png)

**What this shows:** a region's own earthquake history carries most of the predictive signal. Random Forest improves the Brier score over the historical-rate baseline by only about 0.96%, and the other three models do worse than the baseline. Model complexity buys very little here.

## 2026 regional forecast

Each modelled region gets a probability of at least one M ≥ 6.0 earthquake in 2026 (Logistic model) and a risk tier:

| Risk tier | Probability band | Regions | Mean probability |
|---|---|---:|---:|
| Low | ≤ 2.5% | 289 | 2.0% |
| Moderate | 2.5–10% | 253 | 5.1% |
| High | 10–30% | 98 | 17.1% |
| Very high | > 30% | 82 | 55.2% |

![2026 regional forecast heatmap](docs/images/08_forecasts_2026.png)

---

## Insurance pricing

The final step turns earthquake probabilities into prices for a **parametric (index-based) insurance policy**. Parametric cover doesn't assess damage. It pays a fixed, pre-agreed amount as soon as a measurable trigger occurs.

### The product

- **Trigger:** at least one M ≥ 6.0 earthquake inside the insured 5° region during the policy year
- **Payout:** one fixed annual payment (default €10,000,000). Several qualifying earthquakes in the same year still pay once.
- **Pricing models:** Logistic Regression and CART, the two models with final 2026 forecasts

### The pricing formula

```
Expected payout = P(M ≥ 6.0 in region next year) × fixed payout
Premium         = Expected payout ÷ target loss ratio
Rate on line    = Premium ÷ payout
```

The **target loss ratio** is the share of premium the insurer expects to pay back in claims. A 70% target means the premium carries a 42.9% loading above the expected payout, to cover expenses, capital and profit. A 30% loading corresponds to a 76.9% target (1 ÷ 1.30).

The app also flags any premium above an assumed **30% premium-to-payout ceiling** as a practical limit on insurability. In the 2026 forecast, 97 of the 722 regions exceed it: 15 High and 82 Very high.

![Insurance calculator for the Tokyo region](docs/images/09_insurance_calculator.png)

### City examples

The examples use a €10M payout and a 70% target loss ratio. Each city picks out the 5° region it sits in, so the probability covers that whole region, not just the city.

| City (region) | Model | Probability | Risk tier | Expected payout | Annual premium | Premium / payout |
|---|---|---:|---|---:|---:|---:|
| San Francisco (35_-125) | Logistic | 2.35% | Low | €235,017 | €335,739 | 3.4% |
| San Francisco (35_-125) | CART | 8.78% | Moderate | €877,944 | €1,254,206 | 12.5% |
| Istanbul (40_25) | Logistic | 7.62% | Moderate | €762,177 | €1,088,824 | 10.9% |
| Istanbul (40_25) | CART | 8.78% | Moderate | €877,944 | €1,254,206 | 12.5% |
| Kathmandu (25_85) | Logistic | 11.07% | High | €1,106,513 | €1,580,732 | 15.8% |
| Kathmandu (25_85) | CART | 16.26% | High | €1,625,723 | €2,322,461 | 23.2% |
| Tokyo (35_135) | Logistic | 25.63% | High | €2,562,936 | €3,661,338 | 36.6% ⚠️ |
| Tokyo (35_135) | CART | 28.44% | High | €2,843,511 | €4,062,159 | 40.6% ⚠️ |
| Santiago de Chile (-35_-75) | Logistic | 67.25% | Very high | €6,724,801 | €9,606,858 | 96.1% ⚠️ |
| Santiago de Chile (-35_-75) | CART | 70.08% | Very high | €7,007,739 | €10,011,055 | 100.1% ⚠️ |

⚠️ = above the 30% premium-to-payout ceiling.

Model choice matters. The two models agree closely for Santiago (CART is 4% higher) and Tokyo (11% higher), but CART prices San Francisco **274% higher** than Logistic. That gap reflects model uncertainty in low-activity regions; neither model is shown to be the correct one.

![Premium comparison between Logistic and CART](docs/images/09b_insurance_formula.png)

### Backtest: risk-based vs flat pricing

The Logistic model's yearly predictions were used to price every region-year from 2016 to 2025 at a 77% target loss ratio. The table compares the loss ratios with those of a single flat price charged everywhere.

| Risk tier | Region-years | Predicted P | Observed frequency | Loss ratio, risk-based | Loss ratio, flat |
|---|---:|---:|---:|---:|---:|
| Low | 2,704 | 2.0% | 1.1% | 42.1% | 7.8% |
| Moderate | 2,615 | 5.0% | 4.7% | 72.1% | 33.0% |
| High | 1,106 | 17.4% | 17.5% | 77.2% | 122.3% |
| Very high | 795 | 56.1% | 52.5% | 72.0% | 367.6% |
| **Total** | **7,220** | **11.4%** | **10.6%** | **71.2%** | **74.1%** |

Risk-based pricing keeps every tier close to the target. Flat pricing looks fine overall, but low-risk regions heavily subsidise high-risk ones, which pay out 3.7 times their premiums.

![Backtest loss ratios per risk tier](docs/images/10_findings.png)

### Experience adjustment

The app can optionally adjust a premium using each tier's observed-to-predicted ratio, weighted by a credibility factor `Z = min(1, √(n / 1082))`, where *n* is the number of positive region-years:

```
Adjusted premium = min(P × tier factor, 0.999) × payout ÷ target loss ratio
```

Low-tier regions saw fewer earthquakes than predicted (1.1% vs 2.0%), so their factor reduces the premium slightly. These factors come from the same 2016–2025 years and are illustrative only.

### Pricing caveats

The pricing is an educational illustration, not a commercial rate. It leaves out property exposure, building vulnerability, expenses, capital requirements and the correlation of losses across a portfolio.

---

## Interactive Streamlit app

The app is a read-only, ten-stage walkthrough of the research:

| Stage | What you can do |
|---|---|
| 1. Research question | Objectives, workflow and headline statistics |
| 2. Dataset & cleaning | Missing-value chart, cleaning decisions, data dictionary, sample records |
| 3. Explore the data | Filter by year, magnitude and depth; earthquake map, distributions, annual counts |
| 4. Regions & target | Pick a grid cell and year; see its events and binary target |
| 5. History → features | See how past activity becomes model features |
| 6. Models & methodology | Chronological split, model purposes, validation caveats |
| 7. Evaluate & calibrate | Interactive ROC and Brier charts, calibration, rolling origins, CART tree |
| 8. 2026 forecasts | Probability heatmap, risk tiers, region lookup |
| 9. Insurance calculator | Choose region, model, payout and target loss ratio; compare models; check any coordinate |
| 10. Findings & limitations | Conclusions, pricing backtest, downloadable metrics |

## Run locally

Python 3.13 is recommended. Streamlit 1.x does not yet install on Python 3.14.

```bash
git clone https://github.com/adarshjha1407/earthquake-risk-analytics.git
cd earthquake-risk-analytics

python3.13 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\Activate.ps1

pip install -r requirements.txt
streamlit run streamlit_app.py
```

Then open http://localhost:8501.

### Reproduce the analysis

```bash
pip install -r requirements-analysis.txt
jupyter nbconvert --to notebook --execute earthquake_risk_analysis.ipynb --output executed.ipynb
python -m pytest -q tests
```

Running the notebook from start to finish takes about 8 minutes, using the cached USGS data in `data/raw/`. It rewrites `data/processed/revised/` and `figures/revised/`. The app checks fingerprints of those files, so restore the committed versions before launching it again.

## Repository structure

```
earthquake_risk_analysis.ipynb   Full analysis notebook (data → models → pricing)
streamlit_app.py                 Ten-stage interactive walkthrough
app_support.py                   Data loading, integrity checks, plots and pricing maths
app_assets/                      Exported 2026 forecasts, CART classes, experience factors
data/raw/                        USGS catalogue snapshot (1965–2025, M ≥ 5.5)
data/processed/revised/          Cleaned events, features, predictions and metrics
data/external/                   PB2002 plate boundaries (map context only)
figures/revised/                 Figures from the notebook
scripts/                         One-time export and publication checks
tests/                           App and publication tests
docs/images/                     Screenshots used in this README
```

## Limitations

- **Exploratory evaluation:** the 2016–2025 years influenced model development, so they are not an untouched holdout.
- **Catalogue changes:** magnitude scales, completeness and later revisions vary over time.
- **Coarse geography:** 5° cells are large and unequal in area; they cannot represent city or property-level risk.
- **Dependence:** neighbouring cells, aftershocks and overlapping histories are not independent.
- **Rare events:** sparse high-risk bins and imperfect calibration add uncertainty.
- **Pricing:** illustrative only, with no damage, exposure, vulnerability or commercial requirements.

Results should be read as regional probability estimates and educational pricing examples, not earthquake predictions or insurance recommendations.

## Data sources and attribution

- Earthquake records: [USGS Earthquake Catalog](https://earthquake.usgs.gov/earthquakes/search/)
- Plate boundaries: [PB2002 via fraxen/tectonicplates](https://github.com/fraxen/tectonicplates), used for map context only

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for licensing details.

## Academic context

Developed as a group project for a university Data Analytics course. It applies exploratory data analysis, feature engineering, statistical modelling, machine learning, model validation and risk-based decision-making to a real-world dataset.
