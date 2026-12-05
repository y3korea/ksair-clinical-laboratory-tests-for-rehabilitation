# Clinical Laboratory Tests for Rehabilitation Professionals — Companion Notebooks

Practice notebooks for the textbook **_Clinical Laboratory Tests for Rehabilitation Professionals: Interpreting Results for Safe Exercise and Referral_** (1st edition, 2026; Wansuk Choi, Taeseok Choi, Seoyoon Heo, Yusung Jang et al.), published by the **Korean Society for Artificial Intelligence in Rehabilitation (KSAIR)** — [ksair.org](https://ksair.org).

Each chapter has one Google Colab notebook that reproduces the chapter's tables and figures from **real public laboratory data (NHANES)**. No installation is needed: click **Open in Colab** next to a chapter, then choose **Runtime → Run all**.

## Notebooks

| Ch | Chapter | Methods | Data | Run |
|---|---|---|---|---|
| 1 | Reference Intervals: What 'Normal' Means | Nonparametric intervals; bootstrap CI; exclusions; survey weights; sample size | NHANES 2017–2020 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-clinical-laboratory-tests-for-rehabilitation/blob/main/notebooks/Ch01_Reference_Intervals_What_Normal_Means.ipynb) |
| 2 | Analytical Quality and Biological Variation: When Has a Result Really Changed? | Westgard rules; reference change values; index of individuality; pseudohyperkalaemia | Simulated QC; NHANES | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-clinical-laboratory-tests-for-rehabilitation/blob/main/notebooks/Ch02_Analytical_Quality_and_Biological_Variation_When_Has_a_Resul.ipynb) |
| 3 | Interpreting Diagnostic Tests: HbA1c Against Fasting Glucose | 2 × 2 table; Wilson CI; ROC; likelihood ratios; post-test probability | NHANES 2017–2020 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-clinical-laboratory-tests-for-rehabilitation/blob/main/notebooks/Ch03_Interpreting_Diagnostic_Tests_HbA1c_Against_Fasting_Glucose.ipynb) |
| 4 | The Complete Blood Count and Anaemia | Anaemia prevalence; MCV and ferritin; Mentzer index | NHANES 2017–2020 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-clinical-laboratory-tests-for-rehabilitation/blob/main/notebooks/Ch04_The_Complete_Blood_Count_and_Anaemia.ipynb) |
| 5 | White Cells and Inflammation: Differential Count, NLR and C-Reactive Protein | Differential and NLR; CRP categories; adjusted regression | NHANES 2017–2020 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-clinical-laboratory-tests-for-rehabilitation/blob/main/notebooks/Ch05_White_Cells_and_Inflammation_Differential_Count_NLR_and_C_Re.ipynb) |
| 6 | Platelets, Coagulation and Venous Thromboembolism | Platelet thresholds; Wells + D-dimer; age-adjusted cut-off | NHANES; simulated DVT cohort | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-clinical-laboratory-tests-for-rehabilitation/blob/main/notebooks/Ch06_Platelets_Coagulation_and_Venous_Thromboembolism.ipynb) |
| 7 | Kidney Function: eGFR, Albuminuria and Drug-Dosing Estimates | CKD-EPI 2021/2009; Cockcroft-Gault; KDIGO heat map | NHANES 2017–2020 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-clinical-laboratory-tests-for-rehabilitation/blob/main/notebooks/Ch07_Kidney_Function_eGFR_Albuminuria_and_Drug_Dosing_Estimates.ipynb) |
| 8 | Liver Tests: Patterns, Muscle Sources and Fibrosis Scores | R ratio; AST by CK; FIB-4 | NHANES 2017–2020 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-clinical-laboratory-tests-for-rehabilitation/blob/main/notebooks/Ch08_Liver_Tests_Patterns_Muscle_Sources_and_Fibrosis_Scores.ipynb) |
| 9 | Glucose, HbA1c and Exercise Safety in Diabetes | ADA categories; undiagnosed diabetes; pre-exercise glucose function | NHANES 2017–2020 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-clinical-laboratory-tests-for-rehabilitation/blob/main/notebooks/Ch09_Glucose_HbA1c_and_Exercise_Safety_in_Diabetes.ipynb) |
| 10 | Lipids, LDL Equations and the Metabolic Syndrome | Friedewald, Martin-Hopkins, NIH LDL; metabolic syndrome | NHANES 2017–2020 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-clinical-laboratory-tests-for-rehabilitation/blob/main/notebooks/Ch10_Lipids_LDL_Equations_and_the_Metabolic_Syndrome.ipynb) |
| 11 | Electrolytes and Acid-Base Balance | Anion gap; albumin correction; blood gas interpreter | NHANES; constructed ABG cases | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-clinical-laboratory-tests-for-rehabilitation/blob/main/notebooks/Ch11_Electrolytes_and_Acid_Base_Balance.ipynb) |
| 12 | Muscle and Cardiac Injury Markers: Creatine Kinase, Troponin and Natriuretic Peptides | CK by sex and group; CK multiples; troponin rise and fall | NHANES; published recruits data; simulated troponin | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-clinical-laboratory-tests-for-rehabilitation/blob/main/notebooks/Ch12_Muscle_and_Cardiac_Injury_Markers_Creatine_Kinase_Troponin_a.ipynb) |
| 13 | Thyroid Function and Rheumatoid Arthritis Serology | TSH/free T4 limits; TPOAb; RA serology; ACR/EULAR score | NHANES 2011–2012; published accuracy | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-clinical-laboratory-tests-for-rehabilitation/blob/main/notebooks/Ch13_Thyroid_Function_and_Rheumatoid_Arthritis_Serology.ipynb) |
| 14 | Putting It Together: Laboratory Red Flags, Integrated Cases and Machine Learning | Red-flag screen; logistic regression vs gradient boosting; calibration | NHANES 2017–2020 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/y3korea/ksair-clinical-laboratory-tests-for-rehabilitation/blob/main/notebooks/Ch14_Putting_It_Together_Laboratory_Red_Flags_Integrated_Cases_an.ipynb) |

## Data

- **NHANES 2017–March 2020 pre-pandemic files** and the **NHANES 2011–2012 thyroid profile**, produced by the National Center for Health Statistics (NCHS), U.S. Centers for Disease Control and Prevention. NHANES files are U.S. government works in the public domain.
- `data/nhanes_b4.csv.gz` (one row per participant, 15,560 rows) and `data/nhanes_thyroid_2011.csv.gz` are analysis extracts built by the data cell of every notebook (`load_nhanes()`, `load_thyroid()`). If the repository copy cannot be reached, the notebooks rebuild them directly from the original CDC transport files. The variable list (`VARS`) in the data cell documents every NHANES variable used.
- Some analyses use **simulated data** (quality-control runs, suspected DVT with D-dimer, troponin after a marathon) or **constructed teaching cases** (blood gases, ACR/EULAR scores); these are labelled in every table and figure.
- Estimates are **unweighted teaching illustrations**. They describe the NHANES sample, not the U.S. population, and must not be used as reference values for patient care.

Suggested data citation: Centers for Disease Control and Prevention (CDC), National Center for Health Statistics (NCHS). National Health and Nutrition Examination Survey Data. Hyattsville, MD: U.S. Department of Health and Human Services.

## Reproducibility

- Fixed random seed (`SEED = 2026`); tables are saved as CSV and figures as 300-dpi PNG in `outputs/`.
- All notebooks are executed automatically by GitHub Actions on every change (see the **Actions** tab).
- Release **v1.0** matches the first edition of the book. Corrections are listed under **Releases**; please report problems under **Issues**.

## Licence

Code: MIT licence (see `LICENSE`). NHANES data: public domain. The book text is © 2026 the authors and is not part of this repository.
