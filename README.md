# NHANES Adult Body Measurements — Multidimensional NumPy Analysis

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Matrix%20Computing-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualizations-11557C)
![Dataset](https://img.shields.io/badge/Data-NHANES%202020-2F855A)

A comprehensive exploratory data analysis (EDA) and statistical visualization report examining adult male and female body measurements from the **U.S. Centers for Disease Control and Prevention (CDC) National Health and Nutrition Examination Survey (NHANES 2017–March 2020)** using pure **NumPy** matrix operations and **Matplotlib**.

---

## Project Highlights

* **Pure NumPy Matrix Pipeline:** Loads raw NHANES CSV excerpts directly into 2D `float64` NumPy matrices (`male` and `female`) and computes all statistical moments, z-score standardisations, tie-aware Spearman correlations, and derived anthropometric indices without heavy external wrappers.
* **Publication-Grade Visualizations:**
  * Aligned dual histograms with shared horizontal bounds (`xlim`), mean, and median markers.
  * Side-by-side box-and-whisker plots comparing weight distributions across sexes.
  * Full $5 \times 5$ scatterplot matrix (pairplot) with regression trendlines and annotated Pearson ($r$) & Spearman ($\rho$) correlation heatmaps.
  * Four-group cross-sex boxplot comparing **Waist-to-Height Ratio (WHtR)** and **Waist-to-Hip Ratio (WHR)** against WHO/public-health thresholds.
  * Diverging z-score heatmap profiling the 5 lowest-BMI and 5 highest-BMI female participants.
* **Report-Style Structure:** Every analytical step includes a clear statement of purpose prior to code execution and a structured interpretation of the resulting outputs.

---

## Key Verified Findings

* **Cohort Sizes:** `4,081` adult males and `4,221` adult females (`0` missing values).
* **Weight Distributions:** Both cohorts are right-skewed (`1.033` female skewness vs. `0.984` male skewness), with males averaging `88.36 kg` (median `85.00 kg`) and females averaging `77.40 kg` (median `73.60 kg`).
* **Female BMI:** Mean `30.10 kg/m^2` (median `28.89 kg/m^2`, SD `7.76`), with `44.2%` in the obese range, `27.9%` overweight, `25.9%` normal weight, and `2.0%` underweight.
* **Correlations (Female):** Weight, hip circumference, waist circumference, and BMI correlate strongly ($r = 0.8974\text{–}0.9466$), whereas standing height correlates weakly with BMI ($r = 0.0331$).
* **Waist Ratios:** WHtR medians overlap closely across sexes (`0.6097` female vs. `0.5819` male), whereas WHR clearly separates them (`0.9029` female vs. `0.9767` male).

---

## Dataset Schema

Excerpts sourced from [`gagolews/teaching-data`](https://github.com/gagolews/teaching-data/tree/master/marek) (`nhanes_adult_male_bmx_2020.csv` & `nhanes_adult_female_bmx_2020.csv`):

| Index | Variable | Measurement | Units |
| :---: | :--- | :--- | :---: |
| `0` | `BMXWT` | Weight | kg |
| `1` | `BMXHT` | Standing Height | cm |
| `2` | `BMXARML` | Upper Arm Length | cm |
| `3` | `BMXLEG` | Upper Leg Length | cm |
| `4` | `BMXARMC` | Arm Circumference | cm |
| `5` | `BMXHIP` | Hip Circumference | cm |
| `6` | `BMXWAIST` | Waist Circumference | cm |

Derived columns added during analysis:
* `BMI` (Female matrix, column `7`)
* `WHtR` — Waist-to-Height Ratio (Male column `7`, Female column `8`)
* `WHR` — Waist-to-Hip Ratio (Male column `8`, Female column `9`)

---

## Repository Structure

```text
nhanes-numpy-capstone/
├── nhanes_body_measurements_analysis.ipynb   # Main report & analysis notebook
├── nhanes_adult_male_bmx_2020.csv            # Adult male NHANES measurements
├── nhanes_adult_female_bmx_2020.csv          # Adult female NHANES measurements
├── requirements.txt                          # Python package dependencies
├── .gitignore                                # Git ignore rules for Python/Jupyter
└── README.md                                 # Project documentation
```

---

## Quick Start

1. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # macOS / Linux:
   source .venv/bin/activate
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter and run all cells:**
   ```bash
   jupyter notebook nhanes_body_measurements_analysis.ipynb
   ```
