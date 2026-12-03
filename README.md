# Health is Local: How Hardship, Habits, and Geography affect the Chronic Diseases Across the U.S. Counties

**MATH 014 – Introduction to Data Science (Honors), Howard University, Fall 2026 · Final Project**
**Author:** Suhit Dhungana

---

## 1. Project Description

Chronic disease is not spread evenly across the United States. This project uses county-level health estimates from the CDC to investigate **how adult chronic disease varies across U.S. counties, and how much of that variation is linked to health behaviors versus social hardship** such as food insecurity.

Three research questions guide the analysis:

1. **Geography:** How does county-level adult obesity prevalence vary across states and Census regions, and which states have the highest and lowest typical levels?
2. **Factors associated with diabetes:** Among the 2,299 counties with social-needs data, how strongly is diabetes prevalence associated with obesity, physical inactivity, and food insecurity, and which of the three is most strongly associated?
3. **Food insecurity and health:** Do counties with higher food insecurity have worse health outcomes across the board, and how large is the gap between the highest- and lowest-need counties?

The notebook loads, cleans, explores, and visualizes the data (10 visualizations, including 2 interactive Plotly charts). The written report explains the method and presents five key visualizations with their interpretation.

## 2. Dataset Information

| | |
|---|---|
| **Dataset name** | PLACES: Local Data for Better Health, County Data, 2025 release |
| **Source** | Centers for Disease Control and Prevention (CDC), National Center for Chronic Disease Prevention and Health Promotion, via data.cdc.gov |
| **Original link** | <https://data.cdc.gov/500-Cities-Places/PLACES-Local-Data-for-Better-Health-County-Data-20/swc5-untb/about_data> |
| **Date downloaded** | November 23, 2026 |

**Brief description:** PLACES provides model-based small-area estimates of health for U.S. counties. The 2025 release combines Behavioral Risk Factor Surveillance System (BRFSS) data (2023 for 35 measures and 2022 for 5 measures), Census Bureau 2023 county population estimates, and American Community Survey estimates. It reports 40 measures in six categories (Health Outcomes, Prevention, Disability, Health Risk Behaviors, Health Status, and Health-Related Social Needs) as both crude and age-adjusted prevalence with confidence limits. The raw file has 229,298 rows and 22 columns in a long format (one row per county, measure, and value type). In this release, Kentucky and Pennsylvania have only 5 of the 40 measures, and the social-needs measures are available for 39 states and D.C.

**Analysis dataset:** After cleaning, the age-adjusted prevalence of 22 measures was reshaped to one row per county, giving **2,956 counties (48 states and D.C.) × 33 columns** (`Suhit_Dhungana_final_project.csv`). Six social-needs measures exist for 2,299 of these counties.

## 3. Tools and Technologies

- **Python 3** – the notebook was run on Python 3.14. Python 3.12 or newer is required because some f-strings reuse double quotes.
- **pandas** – loading, cleaning, reshaping, and grouping the data
- **NumPy** – numerical operations
- **Matplotlib** – static charts
- **Seaborn** – histograms, box plots, the regression plot, the correlation heatmap, and boxen plots
- **Plotly Express** – the two interactive charts (box plot and county map)
- **Jupyter Notebook** – the reproducible analysis environment

## 4. Key Findings

Adult obesity is highest in the South (median county 39.3%) and the Midwest (38.9%) and lowest in the West (33.0%) and the Northeast (31.5%); among states with at least five counties, Mississippi has the highest median county obesity (42.6%) and Hawaii the lowest (26.2%). Among the 2,299 counties with social-needs data, diabetes is most strongly associated with food insecurity (r = 0.94), followed by physical inactivity (r = 0.85) and obesity (r = 0.67), and the highest diabetes rates appear in the Deep South, along the Texas–Mexico border, and in South Dakota. Counties in the highest food-insecurity quintile have 1.85 times the uninsured rate, 1.64 times the diabetes rate, and 1.60 times the stroke rate of those in the lowest quintile, but depression (1.02×) and annual checkups (1.03×) are nearly flat, so the gap does not run "across the board." These are associations between model-based county estimates and do not show that food insecurity causes diabetes.

## 5. Repository Contents

| File | Description |
|---|---|
| `README.md` | This file: project overview, dataset information, tools, findings, and file guide. |
| `Suhit_Dhungana_final_project_report.pdf` | Final project report (PDF): objective, introduction, method, five key visualizations with interpretation, conclusion, and references. |
| `Suhit_Dhungana_final_project_report.docx` | Editable Word version of the same report. |
| `Suhit_Dhungana_final_project.ipynb` | Jupyter Notebook with the full, reproducible analysis: loading, cleaning, exploration, all 10 visualizations, and conclusions. |
| `Suhit_Dhungana_final_project.html` | Rendered HTML export of the notebook, including the interactive Plotly charts (an internet connection is needed to display them). |
| `Suhit_Dhungana_final_project.csv` | Cleaned analysis dataset (2,956 counties × 33 columns). County FIPS codes are 5-digit codes with leading zeros, so read the `county_fips` column as text. |
| `Suhit_Dhungana_final_presentation.pptx` | Slides for the final project presentation. |

The original 63 MB CDC file is not stored in this repository; download it from the link in Section 2.

### How to reproduce the analysis

1. Install the libraries: `pip install pandas numpy matplotlib seaborn plotly jupyter`
2. Download the dataset from the link above and save it in the same folder as the notebook, named exactly `PLACES__Local_Data_for_Better_Health_County_Data_2025_release_20261123.csv` (or edit the file name in the data-loading cell of the notebook).
3. Open `Suhit_Dhungana_final_project.ipynb` and choose **Kernel → Restart & Run All**. The notebook regenerates the cleaned CSV, the saved figures, and the two interactive HTML charts.

## 6. Project Contributors

This was an **individual project**. **Suhit Dhungana** completed all parts of the work: selecting the dataset, writing the research questions, cleaning and analyzing the data, creating and interpreting the visualizations, and writing the notebook, report, and presentation. Thanks to Professor Meenakshi Nerolu for the course materials and project guidelines, and to the CDC PLACES team for making the county-level estimates publicly available.

*AI assistance disclosure:* Claude (an AI assistant from Anthropic) helped with portions of the notebook code, which are marked in the code comments, and with creating the web portfolio and the README document.

## Data Citation

Centers for Disease Control and Prevention, National Center for Chronic Disease Prevention and Health Promotion. (2025). *PLACES: Local Data for Better Health, County Data, 2025 release* [Data set]. data.cdc.gov. https://data.cdc.gov/500-Cities-Places/PLACES-Local-Data-for-Better-Health-County-Data-20/swc5-untb/about_data (accessed November 23, 2026).
