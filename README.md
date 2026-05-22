**Name:** Era Sarda &nbsp;·&nbsp; **Email:** es6790@nyu.edu

# Who Benefits from Urban Expansion?
### Resident Access, Travel Time, and Safety — Ethiopia Urban Expansion Initiative (UEI)

> **Interactive visualization:** open `index.html` in any browser, or view via GitHub Pages once the repository is published.

---

## Overview

Using the Ethiopia UEI household survey (8 cities; 4,000 households; balanced Impact vs. Control sample), this project analyzes how residents experience urban expansion: reported travel times and transportation modes to the city center, workplaces, food markets, schools, and health facilities — compared between Impact areas (within 500 m of new arterial roads) and Control areas, with full gender stratification.

**Key finding:** The clearest impact of new road infrastructure is on **healthcare access** — Impact area residents report 5–10 fewer median minutes to health clinics and last-visited health facilities. Work commutes, school access, and safety perceptions show no statistically significant area differences.

---

## Key Results at a Glance

| Outcome | Impact median | Control median | p-value | Significant? |
|---------|:---:|:---:|:---:|:---:|
| City center | 30 min | 30 min | < 0.0001 | ★ Yes |
| Regular workplace | 25 min | 25 min | 0.874 | No |
| Nearest grocery | 25 min | 25 min | 0.001 | ★ Yes |
| Nearest meat/fish | 20 min | 20 min | 0.017 | ★ Yes |
| **Nearest health clinic** | **20 min** | **25 min** | **< 0.0001** | **★ Yes** |
| Nearest primary school | 20 min | 20 min | 0.406 | No |
| Nearest secondary school | 30 min | 30 min | 0.255 | No |
| **Last health facility visit** | **20 min** | **30 min** | **0.001** | **★ Yes** |

Crime safety perception: both areas median 0.0, p = 0.955 (no difference).  
Traffic injury rate: < 2.5% across all area × gender groups.

---

## Repository Contents

| File | Purpose |
|------|---------|
| `index.html` | **Interactive web visualization** — charts, key findings, statistical table |
| `analysis.ipynb` | Executed Jupyter notebook (code + outputs + figures) |
| `generate_uei_poster.py` | Regenerates `POSTER.pdf` and figure PNGs from the survey CSV |
| `ethiopia_UEI_survey.csv` | Source microdata (CC BY 4.0; cite DOI below) |
| `ethiopia_UEI_survey_data_dictionary.csv` | Variable documentation |
| `UEI_median_minutes_by_area_gender.csv` | Summary export: medians by destination × area × gender |
| `POSTER.pdf` | 24 × 36 in. static visualization poster |
| `figures/` | High-resolution PNGs: boxplots, median bars, traffic/crime |

---

## How to Run

**Interactive page (no dependencies):**
```
Open index.html in any modern browser.
```

**Full analysis (Python):**
```bash
pip install pandas numpy matplotlib seaborn scipy
# Place ethiopia_UEI_survey.csv in the project folder
jupyter notebook analysis.ipynb          # run all cells
# OR regenerate poster + figures:
python generate_uei_poster.py
```

---

## Methods

- **Treatment:** Column `9` — "Impact area" (≤ 500 m from new arterials) vs. "Control area."
- **Gender:** Column `17`, restricted to Female / Male.
- **Travel time:** Numeric minute columns (82, 86, 88–93, 98); conditional subsamples for work (employed only) and last health visit (visited in past 4 weeks).
- **Time bands:** Derived fields (83, F33–F39), ordered categories 0–15 / 16–30 / 31–45 / 46+ min, used as secondary robustness check.
- **Statistical test:** Two-sided Mann–Whitney U comparing Impact vs. Control on non-missing values. No adjustment for multiple comparisons.
- **Encoding:** CSV read with `cp1252` (Windows-style punctuation in the source file).

---

## Abstract

Mann–Whitney U tests compare Impact and Control groups on reported travel minutes and ordered time-band scores for eight destination types. The clearest pattern is **better reported healthcare access in Impact areas** — shorter median minutes to the nearest clinic and, among recent visitors, to the last-used facility (both p < 0.0001 or p = 0.001). Commute and school travel show no significant median differences. City center and grocery trips show significant test statistics despite equal medians, indicating distributional differences (fewer extreme-long trips in Impact areas). A derived crime-perception score (Q114) does not differ by area. Gender stratification reveals that male residents in Impact areas appear to benefit more in some trip categories.

---

## Limitations

- **Weights / clustering:** Design-based survey weights and primary-sampling-unit clustering are not applied.
- **Multiple comparisons:** Many hypotheses tested; p-values are uncorrected.
- **Item wording:** Q114 is crime in your neighborhood vs. ten years ago, not travel-specific safety. Q113 is any household member injured in a traffic crash in the recall window.
- **Conditional samples:** Work and last-visit analyses use smaller, potentially selected subsamples.
- **Causal interpretation:** Associations between area label and outcomes are descriptive. Causal attribution to road investment requires the full UEI evaluation design and methods documentation.

---

## Dataset Citation

Downs, C., Tafesse, T., Angel, S., Kumar, S., Tafesse, G., Tadesse, F., & Lamson-Hall, P. (2025). *Ethiopia Urban Expansion Initiative (UEI) Household Survey and Geospatial Analysis Data* [Data set]. New York University. https://doi.org/10.58153/xwvc0-mse16

License: Creative Commons Attribution 4.0 International (CC BY 4.0).  
Files used: `ethiopia_UEI_survey.csv`, `ethiopia_UEI_survey_data_dictionary.csv`.

---

## Software

| Component | Notes |
|-----------|-------|
| Python 3.x | Colab runtime; also runs in local Jupyter |
| pandas, numpy | Tabular data and arrays |
| matplotlib, seaborn | Static plots and poster |
| scipy.stats.mannwhitneyu | Non-parametric group comparisons |
| Chart.js 4.x | Interactive web charts (CDN, no install required) |

---

*Contest: Re/presenting Data — Urban Data Visualization Contest, NYU Data Services / Marron Institute.*
