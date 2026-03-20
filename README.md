# GLLSP-II Midline Survey Analysis

This was one of the more substantial pieces of work I did at Azat Foundation. The GLLSP-II is an IFAD-funded livelihood programme in Gwadar and Lasbela — the midline survey ran December 2024 through January 2025 covering 750 households.

My job covered the full pipeline: designing the KoboToolbox forms, training the enumerators, cleaning and validating the data, running the statistical analysis, and producing the donor-facing report. The main question was whether the programme had moved the needle on food security, income, and women's empowerment since baseline.

Short answer: yes, across all key indicators, and the changes were statistically significant.

---

## What this covers

- Baseline vs midline comparison across food security, income, and empowerment indicators
- Statistical significance testing (independent t-tests for all key outcomes)
- District and livelihood group breakdowns
- Summary formatted for IFAD donor reporting

## Data

Synthetic dataset (750 households) modelled on actual GLLSP-II midline survey structure. Real survey data is programme-confidential. Methodology is identical to the actual analysis.

## Tools

Python, Pandas, SciPy, Matplotlib

## How to run

```bash
git clone https://github.com/masoom-khan/gllsp2-survey-analysis.git
cd gllsp2-survey-analysis
pip install -r requirements.txt
jupyter notebook gllsp2_analysis.ipynb
```

## Key results (Baseline → Midline)

| Indicator | Baseline | Midline | Change |
|-----------|----------|---------|--------|
| Mean HDDS | 4.2 | 5.8 | +38% |
| Food secure households | 33% | 52% | +19pp |
| Mean monthly income | PKR 18,400 | PKR 26,200 | +42% |
| Women's decision index | 34% | 52% | +18pp |

All changes significant at p < 0.05.

---

**Muhammad Masoom Khan** — Information Management Officer, Azat Foundation  
[Portfolio](https://masoom-khan.github.io) · [LinkedIn](https://www.linkedin.com/in/muhammadmasoomkhan/)