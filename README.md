# Google Play Store PySpark Analysis

Exploratory data analysis and data cleaning of Google Play Store data using PySpark and Pandas.

## Project Overview

This project analyzes Google Play Store application data using PySpark and Pandas. The goal is to explore the dataset, identify data quality issues, clean and validate the data, and prepare it for further analysis.

The project follows a structured data analysis workflow including business understanding, question formulation, exploratory data analysis, data cleaning, and validation.

## Dataset

The project uses the Google Play Store dataset containing information about applications, including their categories, ratings, reviews, sizes, installs, prices, content ratings, genres, and versions.

The original dataset contains 10,841 records and 13 columns.

The raw dataset is not included in this repository to follow good data-management practices for larger datasets.

The original dataset can be downloaded from Kaggle:

https://www.kaggle.com/datasets/yusufdelikkaya/google-play-store-apps-dataset

### Data Files

- `googleplaystore.csv` — original/raw dataset (not tracked by Git)
- `cleaned_googleplaystore_dataset.csv` — cleaned dataset generated during the analysis

## Technologies Used

- Python
- PySpark
- Apache Spark
- Pandas
- Jupyter Notebook
- Git and GitHub

## Analysis Workflow

### Phase 1: Business and Data Understanding
The dataset and analytical objectives were examined to understand the available information and establish the purpose of the analysis.

### Phase 2: Question Formulation
Analytical questions were developed based on the business objectives and available dataset attributes.

### Phase 3: Exploratory Data Analysis
EDA was performed using PySpark to investigate:

- Dataset structure and data types
- Descriptive statistics
- Missing values
- Duplicate records
- Unique-value distributions
- Malformed records
- Potential anomalies and outliers

### Phase 4: Data Cleaning and Validation
PySpark and Pandas were used to:

- Remove exact duplicates
- Handle malformed records
- Standardize missing values
- Convert data types
- Clean ratings, reviews, installs, prices, and app sizes
- Standardize date information
- Validate the cleaned dataset
- Export and verify the cleaned CSV

## Key Data Quality Findings

The exploratory analysis identified several issues, including:

- 483 exact duplicate records
- Missing application ratings
- Malformed and misaligned records
- Numerical columns initially stored as strings
- Formatting characters in `Installs` and `Price`
- Mixed units and `Varies with device` values in `Size`
- Potential outliers in variables such as price, reviews, and installs

## Repository Structure

```text
google-playstore-pyspark-analysis/
│
├── data/
│   └── raw/                       # Raw data excluded from Git
├── images/
│   └── googleappmarketanalysis.jpg
├── cleaned_googleplaystore_dataset.csv
├── play_store_analysis.ipynb
├── README.md
├── .gitignore
└── LICENSE
