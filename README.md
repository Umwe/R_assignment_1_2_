# R_assignment_1_2_

Author: **Umwe** (`quizerahubert@gmail.com`)

Practice from: https://rpubs.com/Mapara_lee/1434996 and class intake notes.

## Assignments in this repo

| File | Topic |
|------|--------|
| `HW1_data_import.Rmd` | Install packages + import text/Excel/SPSS/Stata/SQLite |
| `HW2_ggplot2_geoms.Rmd` | ggplot2 geoms with `singer` / `voice.part` |
| `HW3_functions_ttest.Rmd` | Summary-stat functions + two-sample t-test function |
| `HW4_multiple_regression.Rmd` | Multiple linear regression + diagnostics + interpretation |

## Scripts (HW1 support)

| File | Purpose |
|------|---------|
| `scripts/01_install_packages.R` | Install/load packages |
| `scripts/02_create_sample_sources.R` | Build sample data files in `data/` |
| `scripts/03_practice_import_and_explore.R` | Import + explore practice |

## How to run (RStudio)

1. Open each `.Rmd` → click **Knit**  
2. Or source scripts in order for HW1: `01` → `02` → `03`

## Package → data source (HW1)

- Text / CSV → `read.table` / `readr`
- Excel → `readxl`
- SPSS / Stata → `haven`
- SQLite → `DBI` + `RSQLite`
