# 🎗️ Breast Cancer Patient Profiling with Multiple Correspondence Analysis

Identifying clinically meaningful patient profiles in the **Rotterdam Breast Cancer**
dataset (n = 2,982) through Multiple Correspondence Analysis (MCA) with Benzécri
eigenvalue correction.

> Coursework project — ESI (École Supérieure d'Informatique), 2ᵉ année cycle
> supérieur, Option SIQ2 — supervised by Mme Bessah Naima.

---

## 🔍 What this project does

Seven clinical and therapeutic variables (age, menopausal status, tumor size,
histological grade, hormone therapy, chemotherapy, recurrence) are combined
through MCA to answer three questions:

- Which patient profiles (age, tumor grade, tumor size) receive which treatments?
- Which characteristics are associated with a high risk of recurrence?
- Are there surprising patterns in therapeutic strategy?

## 📊 Key results

| Metric | Value |
|---|---|
| Patients analyzed | 2,982 |
| Variables in MCA | 7 (1 quantitative discretized + 6 qualitative) |
| Axis 1 — corrected inertia | 68.8% |
| Axis 2 — corrected inertia | 28.9% |
| **Total (2 axes), corrected** | **97.7%** |
| Best-represented variables (cos² > 0.9) | `recur` |

The Benzécri correction shows the data structure is essentially **two-dimensional**:

<p align="center">
  <img src="reports/figures/highlights/benzecri_correction.png" width="720">
</p>

**Axis 1 — demographic / therapeutic profile:** young, pre-menopausal patients
under chemotherapy vs. older, post-menopausal patients under hormone therapy.
**Axis 2 — prognostic severity:** small, grade-2 tumors with no recurrence vs.
large, grade-3 tumors with recurrence.

<p align="center">
  <img src="reports/figures/highlights/correlation_circle.png" width="640">
</p>

### Three clinical profiles emerge

| Profile | Age / status | Tumor | Recurrence | Typical treatment |
|---|---|---|---|---|
| 🟢 **Young, favorable prognosis** | 20–50y, pre-menopause | ≤20mm, grade 2 | No | Chemotherapy if needed |
| 🔴 **Older, high risk** | >60y, post-menopause | >50mm, grade 3 | Frequent | Hormone therapy prioritized |
| ⚪ **Intermediate** (majority, ~73%) | Mixed | 20–50mm, grade 2 | Variable | Personalized |

<p align="center">
  <img src="reports/figures/highlights/full_biplot.png" width="640">
</p>

## 📁 Repository structure

```
.
├── data/
│   ├── raw/               RotterdamBreastCancer_df.csv (source data)
│   └── processed/         data_clean.csv (7 variables, no missing values)
├── notebooks/
│   └── mca_breast_cancer_analysis.ipynb   ← main notebook, run top to bottom
├── src/
│   └── mca_analysis.py    cleaning pipeline + ACM_BreastCancer class
├── reports/
│   ├── figures/           all 13 generated plots (one folder per figure)
│   └── MCA_Breast_Cancer_Report_FR.pdf   full written report (French)
└── requirements.txt
```

## 🚀 Getting started

```bash
git clone <repo-url>
cd <repo-name>
pip install -r requirements.txt
jupyter notebook notebooks/mca_breast_cancer_analysis.ipynb
```

Run the notebook top to bottom: it cleans the raw data, fits the MCA, applies
the Benzécri correction, and regenerates every figure in `reports/figures/`.

## 🧠 Method summary

1. **Cleaning** — median imputation for numeric variables, mode imputation for
   categorical variables; `age` discretized into quartiles (`age_cat`).
2. **MCA** — complete disjunctive table → weighted PCA (`ACM_BreastCancer` class).
3. **Benzécri correction** — rescales eigenvalues above the 1/p threshold to
   correct for the inertia dilution inherent to disjunctive coding.
4. **Diagnostics** — contributions and cos² (quality of representation) computed
   for both individuals and modalities.
5. **Visual report** — 13 figures: scree plot, correlation circle, per-variable
   projections, contribution maps, cos² maps, and biplots.

## 👥 Authors

- Romaisa Djoghlal
- Ikram Chouider

ESI — École Supérieure d'Informatique, SIQ2, 2025/2026
