# CodeAlpha - Unemployment Analysis with Python

> **CodeAlpha Data Science Internship | Task 2**

Analysis of Indian unemployment rate data to study regional differences, the impact of the Covid-19 lockdown, and seasonal patterns.

---

## Table of Contents
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Workflow](#workflow)
- [Key Findings](#key-findings)
- [Tech Stack](#tech-stack)
- [How to Run](#how-to-run)

---

## Problem Statement
Unemployment affects economic stability and social welfare. This project analyzes unemployment trends to answer:
- Which regions have the highest average unemployment?
- How did the Covid-19 lockdown (March to June 2020) affect unemployment?
- Are there seasonal patterns in unemployment?
- What policy actions could help based on these patterns?

## Dataset
- **File:** `Unemployment_Rate_upto_11_2020.csv`
- **Source:** CodeAlpha task dataset (Indian unemployment data)
- **Coverage:** Data up to November 2020, including the Covid-19 period
- **Key columns:** Region, Date, Frequency, Estimated Unemployment Rate (%), Estimated Employed, Estimated Labour Participation Rate (%)

## Workflow
1. **Data loading:** Read the CSV with Pandas and clean column names
2. **Data cleaning:** Handled missing values, removed duplicates, converted dates
3. **EDA:** Average unemployment by region and national trend over time
4. **Covid-19 analysis:** Compared lockdown period (Mar to Jun 2020) with other months, and region-wise impact
5. **Seasonal analysis:** Monthly averages and distribution using line and box plots
6. **Correlation:** Relationship between unemployment rate, employment, and labour participation

## Key Findings
- **Highest unemployment region:** (yahan likho)
- **Lockdown impact:** Average unemployment rose from (X)% to (Y)% during the lockdown period.
- **Most affected region during lockdown:** (yahan likho)
- **Seasonal pattern:** Unemployment is typically higher in (months yahan likho).

## Policy Insights
- Lockdown ke dauran unemployment ka sudden rise dikhta hai, isliye emergency income support aur migrant worker relief zaroori hai.
- Jin regions mein unemployment baar baar high rehta hai, wahan skill development aur local employment schemes chahiye.
- Seasonal months mein employment generation programs (jaise rural work schemes) planned tarike se chalaye jaayein.

## Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Google Colab

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/sumeet7878/codealpha_tasks.git
   cd codealpha_tasks/Task2_UnemploymentAnalysis
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
3. Open `unemployment_analysis.ipynb` in Jupyter or Google Colab and run all cells.

---
*CodeAlpha Data Science Internship | Task 2: Unemployment Analysis with Python*
