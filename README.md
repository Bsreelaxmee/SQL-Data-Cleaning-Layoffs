# Global Layoffs Data Cleaning & Exploratory Analysis (MySQL)

## Project Overview
This project involves taking a raw, messy dataset of global company layoffs and transforming it into a clean, standardized dataset ready for analysis. The project was completed using MySQL Workbench.

## Tools Used
*   **MySQL Workbench** (Data Cleaning & Querying)

## Data Cleaning Steps Performed
1.  **Removed Duplicates:** Used Window Functions (`ROW_NUMBER()`) to identify and delete duplicate records.
2.  **Standardized Data:** Fixed inconsistent text formatting (e.g., trimming whitespace, standardizing industry names like "Crypto").
3.  **Handled Null/Blank Values:** Used `UPDATE` and `JOIN` statements to populate missing data where possible.
4.  **Removed Unnecessary Columns:** Used `ALTER TABLE` and `DROP COLUMN` to remove data that was no longer needed for analysis.

## Key SQL Skills Demonstrated
*   Joins 
*   Data Manipulation 
*   Aggregate Functions 

## Files in this Repository
*   `layoffs.csv` - The raw, unedited dataset.
*   `data_cleaning_layoffs.sql` - The complete SQL script used to clean and explore the data.

