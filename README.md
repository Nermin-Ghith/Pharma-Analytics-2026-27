# Pharma Analytics 2026-27

Medication analytics built entirely on open, downloadable data, covering real-world evidence,
pharmacovigilance, market analytics and population drug use.

**Live report:** https://nermin-ghith.github.io/Pharma-Analytics-2026-27/

## Report

`medication_analytics_portfolio_v2.qmd` (Quarto, R) downloads the data and analyses it:

| Section | Data source | Analysis |
|---|---|---|
| Real-world evidence | MIMIC-IV Clinical Database Demo v2.2 (PhysioNet, ODbL) | Antibiotic days of therapy per 1,000 patient-days, culture results |
| Pharmacovigilance | FDA FAERS via openFDA | Disproportionality (PRR, ROR with 95% CI, Evans criteria) |
| Market analytics | NHS English Prescribing Dataset (OGL 3.0) | Oral anticoagulant market share, regional variation, cost |
| Population drug use | NHANES 2017–March 2020 (CDC/NCHS) | Survey-weighted polypharmacy and drug prevalence |

## Run

```r
quarto::quarto_render()   # from the repository folder
```

This writes `docs/index.html`, which GitHub Pages publishes.

The first render downloads the data into `data/` (which git ignores); later renders reuse it.
Optional: set `OPENFDA_API_KEY` in `.Renviron` for higher openFDA rate limits.
