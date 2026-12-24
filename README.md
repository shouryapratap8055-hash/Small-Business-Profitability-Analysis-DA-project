# Small Business Profitability Analysis

An animated data analytics project exploring retail sales, profitability, discount bands, product categories and regional performance using Python and Plotly.

![Dashboard overview generated from the cleaned dataset](images/dashboard-overview.svg)

*Static dashboard overview generated from the cleaned CSV; the interactive and animated dashboard is in the notebook.*

## Project overview

This project uses the [Superstore Dataset – Final](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) from Kaggle as a retail proxy for small-business profitability analysis. The data represents retail transactions, not a verified sample of small businesses.

## Key results

Calculated from the cleaned CSV included in this repository:

| KPI | Value |
|---|---:|
| Total sales | 2,297,200.86 |
| Total profit | 286,397.02 |
| Profit margin (profit / sales) | 12.47% |
| Unique orders | 5,009 |
| Transaction rows | 9,994 |

### Findings and recommendations

- **Technology** generated 145,454.95 in profit, ahead of Office Supplies (122,490.80) and Furniture (18,451.27). Investigate the product mix and costs behind Furniture's weaker profitability.
- **West** led regional profit at 108,418.45; Central generated 39,706.36. Compare product mix and operating conditions before transferring strategies between regions.
- The **25–50% discount band** recorded a loss of 58,817.00 and the **50%+ band** a loss of 76,559.05. Review deep-discount policies and test targeted promotions against margin thresholds. These are observational associations, not proof that discounts caused the losses.

## Features

- Monthly animated sales and profit charts
- Category, region and discount analysis
- Interactive notebook filters and KPI summaries
- Cleaned dataset and presentation report

## Repository structure

```text
.
├── README.md
├── data/
│   └── cleaned_small_business_profitability.csv
├── notebooks/
│   └── Small_Business_Profitability_Analysis_Animated_Dashboard.ipynb
├── reports/
│   └── Small_Business_Profitability_Analysis.pdf
└── images/
    └── dashboard-overview.svg
```

## Run the notebook

1. Open the notebook in Google Colab, or clone this repository and open it in Jupyter.
2. Run the dependency installation cell, then run the cells in order.
3. The loading cell uses the included cleaned CSV when available; otherwise it downloads the source dataset with KaggleHub. In Colab, upload the CSV to the expected data path if you want to use the included file.
4. Explore the animated charts and use the dashboard filters.

For local use, install Python and Jupyter, then install pandas, numpy, plotly, ipywidgets and kagglehub. Some export/download cells use Google Colab's `google.colab.files`; run those in Colab or replace the download calls with local file saves.

## Data source

[Kaggle: Superstore Dataset – Final](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final). The cleaned CSV is included for reproducibility. Consult the source for dataset terms.
