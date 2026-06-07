[한국어](README_ko.md) | **English**

# 14th EDA Sports — KBO vs NPB League Competitiveness Analysis

An exploratory data analysis (EDA) project using **2005–2024** time-series data from the KBO (Korea Baseball Organization) and NPB (Nippon Professional Baseball). It examines pitching and batting metric gaps between the two leagues, Korea–Japan national team Elo ratings, and the relationship between a **league quality index (PCA)** and **changes in national-team Elo**.

---

## Project Overview

| Item | Details |
|------|---------|
| **Analysis period** | 2005 – 2024 (some analyses: 2015 – 2024) |
| **Leagues** | KBO, NPB |
| **Supplementary data** | Korea–Japan international tournament games (for Elo) |
| **Methods** | EDA, yearly aggregation, Min-Max scaling, Elo rating, PCA, regression |
| **Environment** | Python 3, Jupyter Notebook / Google Colab |

---

## Key Questions

1. **Q1.** How have KBO and NPB pitching and batting metrics changed over 20 years?
2. **Q2.** How do Korea–Japan national team Elo ratings shift with international tournament results?
3. **Q3.** Is there a relationship between the league quality index (PCA) and year-over-year national-team Elo change?

---

## Directory Structure

```
14th_EDA_sports/
├── Code/
│   ├── q1-1_finaldata.ipynb   # KBO preprocessing & 20-year trend analysis
│   ├── q1-2_finaldata.ipynb   # KBO·NPB league gap (NPB − KBO) analysis
│   ├── q2_ELO.ipynb           # Korea–Japan national team Elo ratings
│   └── q3_FINAL.ipynb         # PCA league quality index + Elo change correlation
├── Dataset/
│   ├── NPB_투구_05-24.csv     # NPB qualified-inning pitching data (2005–2024)
│   └── NPB_타격_05-24.csv     # NPB qualified-PA batting data (2005–2024)
├── README_ko.md
└── README_en.md
```

---

## Notebook Guide

### Q1-1 — KBO Preprocessing & Trends (`q1-1_finaldata.ipynb`)

- Load KBO batting/pitching Excel sources and unify year formats
- Merge metrics such as batter `ev` (exit velocity) and pitcher `FAv` (average velocity)
- Compute yearly means and apply **Min-Max scaling (0–1)**
- Visualize 20-year time series for key pitching and batting metrics

### Q1-2 — League Gap Analysis (`q1-2_finaldata.ipynb`)

- Aggregate four KBO/NPB datasets (batting & pitching) by year
- Compute **NPB − KBO** differences (`*_diff`) for the same year  
  - Positive → NPB advantage / Negative → KBO advantage
- Apply Min-Max scaling and plot time series by metric

**Key Metrics**

| Type | Metrics | Description |
|------|---------|-------------|
| Pitching | K-BB%, ERA, FAv | Strikeout-minus-walk dominance, ERA, average velocity |
| Batting | BB/K, IsoP, ev | Walk-to-strikeout ratio, isolated power, exit velocity |

**Key Insights (Summary)**

- **Pitching**: KBO has closed the gap with NPB on K-BB%, FIP-, etc., reversing in some years
- **Batting**: NPB has a clear recent edge on wRC+, ev, etc. — gap widening
- **Conclusion**: Pitching levels are similar, but NPB is pulling ahead again in batting (power and run-scoring efficiency)

### Q2 — Elo Rating (`q2_ELO.ipynb`)

Computes Elo ratings from Korea–Japan international game data (`한일전_데이터_정리.xlsx`).

**Model Parameters**

| Parameter | Value | Description |
|-----------|-------|-------------|
| Initial rating | 1500 | Team starting value |
| Home advantage | +30 | Home-team adjustment |
| Year decay | 0.75 | Rating regression at season change |

- **K-factor** varies by tournament tier (WBC, Olympics, Premier12, etc.)
- Weights applied by roster tier (A/B/C)
- Outputs: `elo_history.csv`, Korea–Japan Elo gap time series

### Q3 — PCA + Elo Integrated Analysis (`q3_FINAL.ipynb`)

- Build a **first principal component (league quality index)** from six metrics: `IsoP`, `EV`, `BB/K`, `ERA`, `FAv`, `K-BB%`
- Merge with year-end Elo ratings and **year-over-year Elo change**
- Scatter plots + regression lines: **quality index vs. Elo change** for KBO and NPB separately

---

## Dataset

### Files Included in This Repository

| File | Description |
|------|-------------|
| `Dataset/NPB_투구_05-24.csv` | NPB qualified-inning pitching stats (ERA, FIP, FAv, K-BB%, etc.) |
| `Dataset/NPB_타격_05-24.csv` | NPB qualified-PA batting stats (OPS, IsoP, ev, wRC+, etc.) |

### Additional Files Required to Run Notebooks

KBO source and auxiliary files must be placed **locally or on Colab** according to paths in each notebook.

- `KBO_타격_05-24_규정*.csv` / `.xlsx`
- `KBO_투구_05-24_규정*.csv` / `.xlsx`
- `KBO_타격_ev.csv`, `KBO_투구_FAv.csv`
- `한일전_데이터_정리.xlsx` (Q2)
- `elo_history.csv` (Q2 output, Q3 input)

> Data sources: FanGraphs, Baseball Savant, Listly, etc. (collected, processed, then used for analysis)

---

## How to Run

### 1. Environment Setup

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
```

### 2. Notebook Execution Order

```
q1-1 → q1-2 → q2 → q3
```

1. **Q1-1, Q1-2**: Update KBO/NPB Excel/CSV paths for your environment
2. **Q2**: Update path to `한일전_데이터_정리.xlsx`, run → generates `elo_history.csv`
3. **Q3**: If using Colab, mount Google Drive and update `base_path`

### 3. Path Update Examples

```python
# Local example
df = pd.read_csv('../Dataset/NPB_타격_05-24.csv')

# Colab example (q3_FINAL.ipynb)
base_path = "/content/drive/MyDrive/your_folder/"
```

---

## Dependencies

- `pandas`, `numpy` — data processing
- `matplotlib`, `seaborn` — visualization
- `scikit-learn` — MinMaxScaler, PCA, LinearRegression
- `openpyxl` — Excel file I/O

---

## Generated Outputs (from notebook runs)

| File | Notebook | Description |
|------|----------|-------------|
| `elo_history.csv` | Q2 | Korea–Japan team Elo time series |
| `pca_quality_trend.png` | Q3 | League quality index trend |
| `scatter_plot_with_years.png` | Q3 | Quality index vs. Elo change scatter plot |

---

## Notes

- Some notebook cells reference **personal local paths** (`/Users/...`, Google Drive, etc.). Update paths before running.
- KBO source Excel files may not be included in this repository.
- Elo model parameters (K-factor, decay, etc.) are tuned for this analysis.

---

## License

This project is intended for educational and analytical purposes.  
Data copyright and terms of use follow each source (FanGraphs, Baseball Savant, etc.).

---

## Contact

Please report bugs and suggest improvements via the Issues tab.
