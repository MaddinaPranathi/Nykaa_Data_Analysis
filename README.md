# Nykaa Product Data Analysis

An end-to-end beginner-friendly exploratory data analysis project based on a Kaggle
Nykaa product dataset. The project covers data inspection, cleaning, feature
engineering, exploratory analysis, visualization, business insights, and a project
retrospective.

## Tools used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook

## Project structure

```text
Nykaa-Product-Analysis/
├── README.md
├── Nykaa_Beginner_Data_Analysis_Checked.ipynb
├── data/
│   └── Nykaa_Products_2023.csv
└── outputs/
    └── nykaa_products_clean_beginner.csv
```

## Analysis performed

- Inspected data types, missing values, and duplicate records.
- Converted currency, discount, and review-count text into numerical fields.
- Created estimated brand, category, sub-category, and price-tier fields.
- Compared product volume, prices, discounts, promotions, and review engagement.
- Created nine visualizations with explanations of why each chart was selected.
- Documented limitations, cleaning decisions, and future improvements.

## Key findings

- After duplicate removal, the cleaned dataset contains 9,940 product records.
- The median offer price is approximately ₹484 and the median discount is 15%.
- Budget products form the largest price tier.
- Budget products have higher median review engagement than premium products.
- Review counts and prices are strongly right-skewed, making medians and logarithmic
  charts more representative than averages alone.

## Important limitation

The source dataset does not contain genuine star ratings, brands, categories, or
sub-categories. Review count is treated as engagement, not satisfaction. Brand and
category fields are transparently labelled as estimates derived from product names.

## How to run

1. Clone or download the repository.
2. Install the required packages:

```bash
python -m pip install pandas numpy matplotlib seaborn jupyter
```

3. Open `Nykaa_Beginner_Data_Analysis_Checked.ipynb`.
4. Restart the kernel and select **Run All**.

The cleaned dataset is exported to `outputs/nykaa_products_clean_beginner.csv`.
