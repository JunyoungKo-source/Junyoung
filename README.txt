Undiagnosed diabetes and household income in KNHANES, 2019–2024
---------------------------------------------------------------

This R Markdown analysis compares fasting plasma glucose and glycated hemoglobin criteria in six annual waves of the Korea National Health and Nutrition Examination Survey (KNHANES). It estimates the proportion of people with diabetes who are unaware of their condition and the proportion of all eligible adults who have undiagnosed diabetes. The two estimates use different denominators.

Files in this package
---------------------

- KNHANES_analysis.Rmd contains the complete analysis and verification code.
- codebook.csv describes the input fields, temporary fields and selected derived variables. It contains variable definitions only.
- README.md and README.txt give the same instructions in Markdown and plain text.
- .gitignore excludes common local data, output and workspace files from Git tracking.

Obtain the data
---------------

Obtain the 2019–2024 annual ALL SAS files from the KDCA KNHANES portal (https://knhanes.kdca.go.kr/) under the provider's access and use conditions. Consult the KNHANES VIII (2019–2021) and IX (2022–2024) raw data user guides. The package does not distribute individual records or download them automatically.

Create Input_data/Raw_source/ beside the R Markdown file. Place one source archive for each survey year in that directory. The project folder can have any name.

analysis/
├── KNHANES_analysis.Rmd
├── codebook.csv
├── README.md
├── README.txt
├── .gitignore
└── Input_data/
    └── Raw_source/
        ├── HN19_ALL(SAS).zip
        ├── HN20_ALL(SAS).zip
        ├── HN21_ALL(SAS).zip
        ├── HN22_ALL(SAS).zip
        ├── HN23_ALL(SAS).zip
        └── HN24_ALL(SAS).zip

The ZIP names above are examples. Each archive must contain exactly one corresponding dataset, such as hn19_all.sas7bdat for 2019. The code also accepts the six extracted SAS files. Keep only one source per year and avoid alternative input folders containing older copies.

Run the analysis
----------------

The reference environment uses R 4.5.1, haven 2.5.5 and survey 4.5. The script installs haven and survey from CRAN if missing, which requires internet access and a writable package library. Package versions are not locked.

1. Start a fresh RStudio session and open KNHANES_analysis.Rmd as UTF-8. Use the directory containing the file as the working directory.
2. Choose Run All Chunks. Alternatively, use Knit to render HTML with knitr, rmarkdown and Pandoc installed.
3. Look for PASS: complete analysis and verification. in the run output. Check Results/Analysis_QA.txt for the checks, file inventory and R session information.

Each run rebuilds Input_data/KNHANES_2019_2024_project_input.csv from the annual sources. This local file contains participant-level data. The code reads 28 annual fields, retains ID_fam and HE_anem temporarily for validation, removes those two fields from the pooled file and adds source_file, leaving 27 columns.

A successful run replaces the entire Results/ directory. Keep any files you need to preserve elsewhere. If the run stops, inspect the error and check the run date before using existing results. A previous run's results or a temporary directory may still be present.

Analysis decisions
------------------

The eligible population comprises nonpregnant adults aged 30 years or older who fasted for at least 8 hours and met the measurement, questionnaire, income and survey-design criteria in the code. Household income quintiles come from the annual ho_incm5 variable. The pooled analysis uses the original strata and primary sampling units and divides the annual wt_itvex weights by six.

The main analysis uses fasting plasma glucose ≥126 mg/dL, HbA1c ≥6.5%, or either test positive. Each diabetes definition also includes prior physician diagnosis or current diabetes treatment. A sensitivity analysis requires both laboratory thresholds or prior diagnosis or treatment.

Survey-weighted logistic models and marginal standardization estimate income differences. The final reporting model uses a restricted cubic spline for age and adjusts for sex and survey year. The primary analysis uses unconverted HbA1c values. Additional analyses examine laboratory conversion, survey periods, age models, fasting restrictions, subgroups and anemia. The study was not preregistered. The manuscript describes the initial analysis plan and subsequent exploratory analyses.

Expected results
----------------

A successful run produces 44 files in Results/, comprising 36 CSV files, 6 PNG images and 2 text files. The following names match the output inventory in the script. Tables with multiple panels can use several files.

- Main tables (4 CSV files) — Table 1, Table 2 and Tables 3A and 3B.
- Supplementary tables (30 CSV files and 1 text file) — Table_S1_documentation_note.txt describes questionnaire coding and laboratory methods. Tables S2–S21 contain estimates, diagnostics and supporting tests, including separate panel files. Table S17 reports anemia sensitivity interactions.
- Figures (6 PNG files) — Figures 1–3 and supplementary Figures S1–S3.
- Supporting files (2 CSV files) — Cohort_flow.csv and Raw_source_manifest.csv.
- Run log (1 text file) — Analysis_QA.txt.

The code checks for 42,750 source records, 28,928 eligible participants and 1,350 undiagnosed cases positive on either test. The expected breakdown is 318 fasting-glucose-only, 469 HbA1c-only and 563 dual-positive cases. The script checks 375 aggregate reference rows after estimating the models, then checks selected reported values, row counts and output files. These are expected checks for a local run. The package does not include a completed run log.

Keep data local
---------------

Do not upload the source archives, extracted SAS files, pooled CSV, individual-level derived files, R workspaces, rendered reports or local output directories. Inspect every file before sharing it. Git ignore rules cannot protect files already tracked or manually selected in a web uploader. The source manifest can include local filenames and the QA log contains session details.
