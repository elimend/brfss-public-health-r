# Predicting Mental Health Burden from CDC BRFSS Public Health Data
 
A regression analysis in R examining whether mental health burden — the number of days a respondent reports poor mental health in the past 30 days — can be predicted from a combination of physical health, current employment status, and prior clinical depression diagnosis. Uses the CDC's 2021 Behavioral Risk Factor Surveillance System (BRFSS), one of the largest continuously-conducted public-health survey systems in the world.
 
## Research Question
 
Can `MENTHLTH` (days of poor mental health, past 30) be predicted from a combination of `PHYSHLTH` (days of poor physical health), `EMPLOY1` (employment status), and `ADDEPEV3` (ever diagnosed with clinical depression)?
 
The four variables were chosen deliberately to represent three dimensions that public health literature identifies as relevant to mental health outcomes:
 
- **Somatic** — recent physical health (`PHYSHLTH`)
- **Economic** — current employment status (`EMPLOY1`), as a proxy for economic security
- **Prior psychological** — history of clinical depression diagnosis (`ADDEPEV3`)
## Why this dataset is interesting
 
Real survey data is much messier than the tidy datasets in ML tutorials. BRFSS uses coded response values where, for example, `88` means "None" (encoded as a sentinel to distinguish it from a missing response), `77` means "Don't know / Not sure," `99` means "Refused," and blank cells are true missings. Getting these right requires reading the codebook variable-by-variable and making explicit decisions about which values to filter, which to recode, and which to keep. Naive `na.omit()` would treat "None" as missing and destroy the zero-inflation that is the whole point of the response variable. A significant portion of this project is that codebook-driven cleaning work.
 
## Approach
 
1. **Variable selection and cleaning** — codebook-driven filtering of "refused" / "don't know / not sure" / NA responses; recoding of the `88 = None` sentinel to `0` for day-count variables to preserve numeric integrity; factorization of categorical variables with descriptive labels.
2. **Outlier handling** — IQR-based outlier check on the two day-count variables, with a deliberate decision to *not* filter aggressive outliers because doing so would remove nearly 100,000 records and destroy the essential variation the project is trying to explain.
3. **Exploratory visualization** — `ggplot2` histograms, bar charts, and boxplots for univariate distributions plus combined-variable views of mental health by employment status and by depression diagnosis.
4. **Descriptive statistics** — continuous variable summaries via `psych::describe()`, categorical frequency tables, and grouped summary stats.
5. **Regression modeling** — two OLS regression models compared on Adjusted R² and AIC.
## Results
 
**Model comparison:**
 
| Model | Predictor(s) | Adjusted R² | AIC |
|-------|-------------|-------------|-----|
| Model 1 | `PHYSHLTH` | 0.095 | 2,866,643 |
| **Model 2** | `ADDEPEV3 + EMPLOY1` | **0.203** | **2,814,311** |
 
**Interpretation:**
 
- Recent physical health alone (Model 1) explains only about 9.5% of the variability in mental health burden. Physical and mental health are related but the relationship is not strong enough for physical health to serve as a stand-alone predictor.
- Combining prior clinical depression diagnosis with current employment status (Model 2) more than doubles the explained variance to 20.3%, and the AIC comparison confirms Model 2 as the better fit even after accounting for the added model complexity.
- Both Model 2 predictors carry independent explanatory weight: prior diagnosis captures psychological history, and employment status captures current economic circumstance. Neither alone would tell the same story.
## Tech Stack
 
- R, Quarto (`.qmd`)
- `tidyverse` — data manipulation
- `psych` — descriptive statistics
- `olsrr` — regression diagnostics
- `ggplot2` — visualization
## Files
 
- `brfss-public-health-analysis.qmd` — analysis notebook
- `brfss2021.csv` — dataset (download from CDC as the file is more than 25MB and cannot be added in the repo)
- `BRFSS_2021_Codebook.pdf` — variable codebook (download from CDC as this is 100+ pages)
## How to Run
 
```r
install.packages(c("tidyverse", "psych", "olsrr"))
# Place brfss2021.csv in the working directory
# In RStudio, open the .qmd file and Render to HTML
```
 
## Data Source
 
Centers for Disease Control and Prevention. **Behavioral Risk Factor Surveillance System Survey Data, 2021.** Atlanta, Georgia: U.S. Department of Health and Human Services, CDC. Available at [https://www.cdc.gov/brfss/](https://www.cdc.gov/brfss/).
 
## Notes on Survey Data
 
The BRFSS is a **complex-survey** design with respondent weights, stratification, and clustering. This project uses unweighted analysis for interpretive clarity, which is appropriate for identifying relationships and comparing model families but is *not* what the CDC would use for producing population-level prevalence estimates. Weighted analysis via `survey::svyglm()` would be the correct approach for a public-health inference paper.


## Context
Projects for Data Analytics with R at Eastern University, self-directed. Instructor provided the topic space; all code, analysis, and interpretation are my own.
