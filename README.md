# Google Play Store PySpark Analysis

Exploratory data analysis, data cleaning, and market analysis of Google Play Store application data using PySpark, Pandas, and Tableau.

## Project Overview

This project analyzes Google Play Store application data to identify patterns in app availability, ratings, reviews, installs, and pricing models.

PySpark was used as the primary tool for exploring, cleaning, transforming, and analyzing the dataset, while Pandas was used where appropriate for additional data handling and validation. Tableau was used to develop interactive dashboards for communicating the final findings.

The project follows a structured data analysis workflow consisting of business understanding, analytical question formulation, exploratory data analysis, data cleaning and validation, analysis, visualization, and interpretation of results.

## Business Objective

The objective of the project is to understand the structure and performance of applications in the Google Play Store marketplace and identify patterns that may help app developers and other stakeholders make informed decisions about app categories, pricing models, and market performance.

## Dataset

The project uses the Google Play Store dataset containing information about applications, including:

- App name
- Category
- Rating
- Reviews
- Size
- Installs
- Type
- Price
- Content rating
- Genres
- Last updated date
- Current version
- Android version

The original dataset contains **10,841 records and 13 columns**.

The raw dataset is not included in this repository to follow good data-management practices.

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
- Tableau Public
- Git
- GitHub

## Analysis Workflow

### Phase 1: Business and Data Understanding

The dataset was examined to understand its structure, variables, potential data-quality issues, and how the available information could be used to analyze the Google Play Store marketplace.

### Phase 2: Analytical Question Formulation

Analytical questions were developed to guide the analysis and ensure that the visualizations addressed meaningful aspects of the Google Play Store market.

The analysis focused on questions related to:

- Distribution of apps across categories
- App ratings across categories
- App installs and market reach
- User reviews and engagement
- Differences between free and paid applications
- Relationship between app ratings and installs

### Phase 3: Exploratory Data Analysis

Exploratory data analysis was performed primarily using PySpark to investigate:

- Dataset structure and data types
- Descriptive statistics
- Missing values
- Duplicate records
- Unique-value distributions
- Malformed records
- Potential anomalies and outliers

### Phase 4: Data Cleaning and Validation

PySpark and Pandas were used to clean and prepare the dataset.

The cleaning process included:

- Removing exact duplicate records
- Handling malformed and misaligned records
- Standardizing missing values
- Converting columns to appropriate data types
- Cleaning rating and review values
- Removing formatting characters from installs
- Cleaning and converting price values
- Standardizing app size values
- Handling `Varies with device` values
- Standardizing date information
- Validating the cleaned dataset
- Exporting the cleaned dataset for visualization

## Key Data Quality Findings

The exploratory analysis identified several data-quality issues, including:

- **483 exact duplicate records**
- Missing application ratings
- Malformed and misaligned records
- Numerical columns initially stored as strings
- Formatting characters such as `+` and `,` in the `Installs` column
- Currency symbols in the `Price` column
- Mixed measurement units in the `Size` column
- `Varies with device` values in app size and version-related fields
- Potential outliers in variables such as price, reviews, and installs

These issues were addressed before conducting the final analysis and creating the Tableau visualizations.

## Data Analysis

After cleaning and validating the dataset, the analysis examined Google Play Store applications using measures such as median installs, median reviews, median ratings, and application counts.

Median values were used for several comparisons because variables such as installs and reviews are highly skewed and contain extreme values. The median therefore provides a more representative measure of a typical application than the mean in these cases.

The analysis examined:

- Number of applications by category
- Top categories by median rating
- Top categories by median installs
- Top categories by median reviews
- Median installs for free versus paid applications
- Relationship between app rating and number of installs

## Tableau Dashboards

The final cleaned dataset was visualized using Tableau Public.

A **multi-dashboard approach** was used to improve readability and prevent overcrowding.

### Dashboard 1: Market Overview

The Market Overview dashboard provides a high-level view of the Google Play Store marketplace and includes:

- Number of apps by category
- Top categories by median rating
- Median installs for free versus paid apps
- Interactive Category and Type filters

### Dashboard 2: App Performance

The App Performance dashboard focuses on measures associated with app performance and includes:

- Top 10 categories by median installs
- Top 10 categories by median reviews
- Relationship between app rating and installs
- Interactive Category and Type filters

### Interactive Dashboard

**Tableau Public:**  
https://public.tableau.com/app/profile/kevin.ngunjiri/viz/Google_Playstore_Market_Analysis/MarketOverview
https://public.tableau.com/app/profile/kevin.ngunjiri/viz/Google_Playstore_Market_Analysis_2/PerformanceAnalysis

## Key Findings

The analysis produced several notable findings:

- App availability is concentrated in several major Google Play Store categories, with some categories containing substantially more applications than others.
- The highest-rated categories generally have strong median ratings, although differences among the leading categories are relatively small.
- Free applications achieve substantially higher median installs than paid applications, indicating considerably greater typical market reach.
- Categories with high install counts do not necessarily rank identically when measured using reviews or ratings, demonstrating that app performance should be evaluated using multiple measures.
- Ratings, reviews, installs, pricing model, and category provide different perspectives on application performance and should be considered together when evaluating the Google Play Store marketplace.

## Dashboard Design

The dashboards were designed with readability, usability, and interactivity in mind.

The analysis was separated into two dashboards rather than placing all visualizations on a single screen. This reduced visual overcrowding and created a clearer analytical flow from overall market characteristics to app performance.

Horizontal bar charts were used for category comparisons because they make differences between categories easy to interpret while accommodating longer category names.

A scatter plot was used to examine the relationship between app ratings and installs because both variables are numerical.

Interactive Category and Type filters allow users to explore specific market segments and compare results dynamically.

## Repository Structure

```text
google-playstore-pyspark-analysis/
│
├── data/
│   └── raw/
│       └── googleplaystore.csv        # Raw data excluded from Git
│
├── images/
│   └── googleappmarketanalysis.jpg
│
├── cleaned_googleplaystore_dataset.csv
├── play_store_analysis.ipynb
├── README.md
├── .gitignore
└── LICENSE
```

## Conclusion

This project demonstrates how PySpark can be used to explore, clean, transform, and analyze application-market data while handling common real-world data-quality problems.

The analysis shows that app performance cannot be evaluated using a single measure. Installs provide an indication of market reach, reviews provide insight into user interaction, and ratings provide information about user evaluation of applications.

Combining PySpark-based data processing with interactive Tableau dashboards provides a workflow for transforming raw application data into clear and interpretable market insights.

## Author

**Kevin Ngunjiri**
