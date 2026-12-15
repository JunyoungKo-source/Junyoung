# KNHANES 2019–2024: Undiagnosed diabetes and income gradients

**Study:** Different glycemic criteria, different undiagnosed populations, denominator-dependent income gradients: Evidence from KNHANES 2019–2024

This repository provides the reproducible R analysis for a pooled repeated cross-sectional study of the Korea National Health and Nutrition Examination Survey (KNHANES). The pipeline reconstructs the analysis input from annual SAS files, runs the full statistical analysis, and exports manuscript tables, figures, supplementary results and quality-assurance checks. Individual-level data are not included.

## Data access

Obtain the annual ALL SAS archives for 2019–2024 (HN19–HN24) from the [KDCA KNHANES portal](https://knhanes.kdca.go.kr/), through its raw-data download service, in accordance with the provider's access and use conditions. Use the corresponding KNHANES VIII (2019–2021) and IX (2022–2024) raw-data user guides. Use data only within the authorized research scope.

Place one archive per survey year in `Input_data/Raw_source/` beside the Rmd. The preferred layout is:

```text
Junyoung/
├── KNHANES_analysis.Rmd
├── README.md
├── README.txt
├── codebook.csv
├── .gitignore
└── Input_data/
    └── Raw_source/
        ├── HN19_ALL(SAS).zip
        ├── HN20_ALL(SAS).zip
        ├── HN21_ALL(SAS).zip
        ├── HN22_ALL(SAS).zip
        ├── HN23_ALL(SAS).zip
        └── HN24_ALL(SAS).zip
```

Archive names above are illustrative; the program also accepts case variants and Windows duplicate suffixes, or the corresponding `hnYY_all.sas7bdat` files. Keep only one source for each year in the selected source directory. No prepared CSV, Python script, or separate analysis script is required.

## Software and execution

The final one-click analysis pipeline was run successfully with R 4.5.1, haven 2.5.5 and survey 4.5 under Windows 11. The final execution log also records knitr 1.51, rmarkdown 2.31 and rstudioapi 0.18.0. These are reference versions, not a locked dependency environment. Missing `haven` and `survey` packages are installed from CRAN if needed; initial installation requires internet access. RStudio is recommended. Knit also requires `knitr`, `rmarkdown` and Pandoc.

1. Download or clone this repository, and obtain the annual sources separately.
2. Open `KNHANES_analysis.Rmd` in a fresh RStudio session with UTF-8 encoding.
3. Click the green **Run Current Chunk** triangle at the upper-right corner of the single `run_complete_analysis` chunk. This executes the full pipeline in one operation. Alternatively, select **Knit** to HTML. If running outside RStudio, ensure the working directory is the repository root before rendering.
4. Inspect `Results/Analysis_QA.txt` and confirm that the console reports `PASS: complete analysis and verification.` The QA file should begin with `PASS: all analysis and numerical verification checks completed.`

The pipeline always rebuilds `Input_data/KNHANES_2019_2024_project_input.csv` from the six sources. This locally generated 42,750-row, 27-column participant-level file is private. The household identifier (`ID_fam`) and source anemia indicator (`HE_anem`) are used transiently for verification and excluded from the pooled CSV. A successful run replaces `Results/`; do not keep manually edited tables there. Close open CSV files before rerunning. If an analysis fails, the previous successful `Results/` is retained where possible; a temporary `knhanes_results_*` directory may remain. Diagnose the error before treating any output as final.

## Analysis overview

- Cohort: eligible nonpregnant adults aged ≥30 years, fasting ≥8 hours, with valid glycemic measurements, household income, diagnosis/treatment and survey-design variables.
- Glycemic criteria: fasting plasma glucose (FPG) ≥126 mg/dL, glycated hemoglobin (HbA1c) ≥6.5%, either test positive, and a dual-positive sensitivity definition; prior diagnosis or current treatment is included in each diabetes definition.
- Outcomes: conditional unawareness among criterion-defined diabetes cases and undiagnosed burden among all eligible adults. Population-level diabetes prevalence is additionally estimated.
- Exposure: annual household income quintile (`ho_incm5`); original strata and PSUs with pooled interview/examination weights (`wt_itvex / 6`).
- Models: survey-weighted logistic regression, marginal standardization, joint design-based covariance and Wald tests. The final reporting model uses restricted cubic splines for age, with sex and survey year adjustment.
- Sensitivity and exploratory analyses include alternative age/design specifications, HbA1c conversion for 2022 onward, survey-period comparisons, hemoglobin/anemia analyses, subgroup comparisons, direct age standardization, relaxed fasting/FPG conditions and education/BMI complete-case analyses. The main analysis uses unconverted HbA1c; the study was not preregistered. Analyses added after the initial plan are exploratory.

## Output and verification

A successful run produces one `Results/` directory: **36 CSV files, 6 PNG figures and 2 TXT files (44 files total)**. The numbered supplementary tables and panels are exported individually. Some table panels intentionally share estimates; identical files and duplicate archives are not exported. The files are machine-readable sources for the manuscript, not typeset journal tables.

| Output | Content |
| --- | --- |
| Table_1 | Participant characteristics |
| Table_2 | Undiagnosed proportions, adjusted income gaps and diabetes prevalence |
| Table_3A / Table_3B | Income odds ratios and joint interactions |
| Figure_1–3 | Participant flow, test-positive profiles and adjusted income probabilities |
| Table_S1–S21 | Final supplementary tables and diagnostics, including separate panels where applicable |
| Table_S16_documentation_note.txt | Survey coding and laboratory documentation |
| Figure_S1–S3 | Supplementary figures |
| Cohort_flow.csv / Raw_source_manifest.csv | Eligibility flow and annual source names, record counts and MD5 hashes |
| Analysis_QA.txt | Numerical verification, output inventory and session information |

Key checks include 42,750 source records, 28,928 eligible participants, 1,350 undiagnosed either-test cases (318 FPG-only, 469 HbA1c-only, 563 dual-positive), 54 strata, 1,140 PSUs, 1,086 design degrees of freedom, zero mismatches with the official combined diabetes classification among valid records, and agreement with HE_anem for all 28,921 hemoglobin-measured eligible adults (3,356 operational anemia cases). The script recomputes estimates and compares 375 aggregate reference rows; embedded reference values are used only for verification. It also checks the final-submission table values and row counts, output inventory, nonempty staged files and duplicate content.

## Repository contents and data protection

- `KNHANES_analysis.Rmd`: complete raw-to-results pipeline.
- `codebook.csv`: variable dictionary for the 27 pooled columns, the two transient source fields (`ID_fam` and `HE_anem`), and selected derived analytical variables. No observations are included.
- `README.md` and `README.txt`: equivalent execution and data-access instructions.
- `.gitignore`: excludes input data, generated results, archives and common R/IDE artifacts. It is a safeguard, not a substitute for checking staged files or removing previously tracked data.

Do not upload raw data, participant-level derived data, R workspace files, or rendered HTML reports. Aggregate output may be shared only when permitted by the data provider and authorized by the research team. Do not place credentials or personal information in this repository. A successful computational run does not establish research ethics approval or journal acceptance.
