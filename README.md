# Marketing Campaign Analysis

## Overview

This project analyzes a marketing campaign's effectiveness using customer-level data. The analysis aims to understand customer response, identify key drivers of conversion and sales, segment customers for targeted marketing, and provide actionable recommendations to improve Return on Investment (ROI).

The analysis is implemented in a Jupyter Notebook (`Marketing_Campaign_Analysis_Rewritten.ipynb`) and covers:

- Data exploration and cleaning
- Exploratory Data Analysis (EDA)
- A/B testing for campaign effectiveness
- Statistical testing and logistic regression modeling
- Customer segmentation via clustering
- ROI calculation and recommendations

## Table of Contents

- [Installation](#installation)
- [Usage](#usage)
- [Data](#data)
- [Analysis Overview](#analysis-overview)
- [Key Findings](#key-findings)
- [Dependencies](#dependencies)
- [License](#license)
- [Author](#author)

## Installation

1. Clone or download this repository.
2. Ensure you have Python 3.7+ installed.
3. Install the required libraries using pip:

   ```bash
   pip install pandas numpy matplotlib seaborn scipy statsmodels scikit-learn
   ```

4. Place the dataset file `marketing_AB.csv` in the appropriate directory (see [Data](#data) section).

## Usage

1. Open the Jupyter Notebook `Marketing_Campaign_Analysis_Rewritten.ipynb` in Jupyter Lab or Jupyter Notebook.
2. Run the cells sequentially to execute the analysis.
3. The notebook includes visualizations, statistical tests, and modeling outputs.

To run the notebook from the command line:

```bash
jupyter notebook Marketing_Campaign_Analysis_Rewritten.ipynb
```

## Data

The analysis uses a CSV file named `marketing_AB.csv` containing customer-level data from the marketing campaign. Key variables include:

- `test group`: Indicates whether the user was in the "ad" (treatment) or "psa" (control) group
- `converted`: Binary variable indicating if the user converted (1) or not (0)
- `total ads`: Total number of ads seen by the user
- `most ads day`: Day of the week with the most ad exposure
- `most ads hour`: Hour of the day with the most ad exposure

**Note:** The notebook loads the data from `../Desktop/Programming/marketing_AB.csv`. Ensure this path is correct or update it in the notebook.

## Analysis Overview

### 1. Data Cleaning and Exploration

- Data type conversions and duplicate removal
- Summary statistics and missing value checks

### 2. Exploratory Data Analysis (EDA)

- Conversion rate calculation
- Distribution analysis of ad impressions, days, and hours
- Correlation analysis

### 3. A/B Testing

- Comparison of conversion rates between ad-exposed and control groups
- Two-proportion Z-test for statistical significance

### 4. Statistical Testing and Modeling

- T-test for differences in ad exposure between converted and non-converted users
- Logistic regression to identify key predictors of conversion

### 5. Customer Segmentation

- K-means clustering based on ad exposure and timing
- Identification of customer segments for targeted marketing

### 6. ROI Analysis

- Calculation of incremental lift and ROI
- Business recommendations based on findings

## Key Findings

- **Campaign Effectiveness:** The ad campaign significantly increased conversion rates (2.55% vs. 1.78% in control group).
- **Key Drivers:** Total ads viewed and timing (hour of day) are significant predictors of conversion.
- **Customer Segments:**
  - Cluster 0: Passive viewers (low exposure, evening active)
  - Cluster 1: Engaged audience (high exposure, midday active)
  - Cluster 2: Potential converters (low exposure, morning active)
- **ROI:** The campaign achieved a 334.3% ROI, generating ₹2.17M in incremental revenue from a ₹0.5M investment.

## Dependencies

- pandas
- numpy
- matplotlib
- seaborn
- scipy
- statsmodels
- scikit-learn

## License

This project is open-source. Feel free to use and modify as needed.

## Author

Ritesh Ranjan - Marketing Campaign Analysis Project

For questions or contributions, please open an issue or submit a pull request.