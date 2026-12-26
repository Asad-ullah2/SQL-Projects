# Layoffs Data Cleaning and Exploratory Analysis

A MySQL project that prepares a layoffs dataset for analysis, then explores patterns by company, time period, funding, and company stage.

## Project workflow

1. Load the raw CSV into a `layoffs` table.
2. Run the cleaning script to stage the data, check duplicates, standardize values, and review missing data.
3. Run the exploratory analysis script on the cleaned staging table.

## Files

- `layoffs.csv.csv` — Raw dataset included in the repository.
- `Data_Cleaning_Project_1.sql` — Data-cleaning workflow.
- `EDA.sql` — Exploratory queries, including totals by company, year, stage, and month.

## Run

Use MySQL or a compatible SQL environment. Load the CSV with column names that match the scripts, then run the cleaning and EDA scripts in order. Check the database and table references in the scripts against your local setup before running them.
