# Religion in the Netherlands in 2036: believing, belonging, practice

Forecast of three dimensions of religiosity in the Netherlands to 2036, using the EVS/WVS trend files (Integrated Values Surveys 1981–2022).

## Main result (specification S1)

| | 2022 observed | 2036 forecast | Base range | Wide range |
|---|---|---|---|---|
| Believing (believe in God & God matters ≥ 6/10) | 28.8% | **28%** | 24–33% | 19–38% |
| Belonging (any denomination) | 37.6% | **32%** | 28–37% | 27–39% |
| Practice (services at least monthly) | 12.4% | **13%** | 10–18% | 8–21% |

Results are robust to the methodology: the alternative specification S2 (jump-off for all three dimensions) gives 28% / 32% / 12%, with almost equal back-cast error (3.1 vs 3.2 pp).

## Files
| File | What it is |
|---|---|
| `MY_FORECAST.md` | My own forecast, written before looking at the data (first commit) |
| `religion_2036.ipynb` | The system: data → believing/belonging/practice by cohort and wave → model → 2036 forecast with a range → back-cast → robustness checks |
| `results/` | Tables (CSV): by wave, by cohort × wave, scenarios, main result, back-cast |
| `figures/` | Charts |

## Data (not included)
Redistribution is prohibited, so download the data yourself and put it into `data/`:
- EVS Trend File 1981-2017, ZA7503 v3.0.0 (GESIS), doi:10.4232/1.14021
- WVS Trend File 1981-2022 (worldvaluessurvey.org), SPSS version

## How to run
```bash
pip install pandas numpy matplotlib statsmodels pyreadstat jupyter
jupyter notebook religion_2036.ipynb
```
