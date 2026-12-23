# Task 1: Retail Sales Data Analysis & Business Insights

Exploratory data analysis and profit/discount insights on a retail sales dataset using Python (`pandas`, `numpy`, `matplotlib`, `seaborn`) for the Personal Data Analysis Project Data Science Internship (Slab 1).

## Internship Context
- **Program:** Personal Data Analysis Project Internship — Data Science (Slab 1, Task 1)
- **Submission Deadline:** 04 January 2027
- **Tools Used:** Python, `pandas`, `numpy`, `matplotlib`, `seaborn`

## Project Structure
```text
Personal Data Analysis Project task/
├── data/
│   ├── sales.csv
│   └── sales_cleaned.csv
├── output/
│   ├── 01_bar_category.png
│   ├── 02_line_discount_profit.png
│   ├── 03_scatter_sales_profit.png
│   └── 04_heatmap_corr.png
├── task1_retail_sales.ipynb   # or .py
└── README.md
```

## Data Cleaning & Preprocessing
- Standardized column names to lowercase snake_case (`ship_mode`, `segment`, `country`, `city`, `state`, `postal_code`, `region`, `category`, `sub_category`, `sales`, `quantity`, `discount`, `profit`).
- Removed duplicate rows and trimmed/title-cased text columns.
- Preserved `postal_code` as a zero-padded string rather than a numeric measure.
- Enforced numeric types on `sales`, `quantity`, `discount`, and `profit`, filtered out invalid/non-positive quantities and negative sales, and exported `data/sales_cleaned.csv`.
- Engineered `profit_margin` (`profit / sales` where `sales > 0`) and `order_id_proxy`.
- **Dataset limitation:** This CSV lacks an `Order Date` column, so discount-tier profit trends were used instead of monthly time-series analysis.

## Key Metrics
| Metric | Value |
| :--- | :--- |
| Total Sales | $2,296,195.59 |
| Total Profit | $286,241.42 |
| Total Quantity | 37,820 |
| Overall Profit Margin | 12.47% |
| Average Discount | 15.63% |

## Performance Breakdown

### By Category
| Category | Sales | Profit | Quantity |
| :--- | ---: | ---: | ---: |
| Technology | $836,154.03 | $145,454.95 | 6,939 |
| Furniture | $741,306.31 | $18,421.81 | 8,020 |
| Office Supplies | $718,735.24 | $122,364.66 | 22,861 |

### By Region
| Region | Sales | Profit |
| :--- | ---: | ---: |
| West | $725,255.64 | $108,329.81 |
| East | $678,435.20 | $91,506.31 |
| Central | $500,782.85 | $39,655.88 |
| South | $391,721.91 | $46,749.43 |

### By Segment
| Segment | Sales | Profit |
| :--- | ---: | ---: |
| Consumer | $1,160,833.00 | $134,007.44 |
| Corporate | $706,070.10 | $91,954.98 |
| Home Office | $429,292.70 | $60,279.00 |

### Worst 5 Sub-Categories by Profit
| Sub-Category | Sales | Profit |
| :--- | ---: | ---: |
| Tables | $206,965.53 | -$17,725.48 |
| Bookcases | $114,880.00 | -$3,472.56 |
| Supplies | $46,673.54 | -$1,189.10 |
| Fasteners | $3,024.28 | $949.52 |
| Machines | $189,238.63 | $3,384.76 |

## Visualizations (`output/`)
- `01_bar_category.png` — Sales vs. profit comparison across product categories.
- `02_line_discount_profit.png` — Average profit across discount tiers, highlighting the zero-profit threshold.
- `03_scatter_sales_profit.png` — Order-level sales vs. profit colored by category.
- `04_heatmap_corr.png` — Correlation matrix across numeric sales and profitability metrics.

## Key Business Insights & Recommendations
1. **Technology and Office Supplies carry profitability; Furniture lags badly:** Technology leads in both sales ($836,154.03) and profit ($145,454.95), and Office Supplies delivers strong profit ($122,364.66) on the highest volume (22,861 units). Furniture generates similar revenue ($741,306.31) but only $18,421.81 in profit (~2.49% margin).
2. **Discounts above 20% push average orders into a loss:** The line chart shows positive average profit at 0%–20% discount levels, turning sharply negative starting at 30% and hitting the deepest dip around 50% (below -$300 average profit). The heatmap confirms a strong negative correlation between **discount and profit margin (-0.86)** and a negative correlation with **profit (-0.22)**.
3. **High sales do not guarantee profit:** The scatter plot shows that while most large Technology orders are profitable (up to ~$8,000+ profit), several high-value transactions ($4,000–$22,000+ in sales) still generate heavy losses—likely due to steep discounting. Sales and profit have only a moderate positive correlation (0.48).
4. **Regional & Segment performance:** **West** is the strongest region in both sales and profit, while **Central** generates more revenue than **South** ($500,782.85 vs. $391,721.91) yet less profit ($39,655.88 vs. $46,749.43). **Consumer** drives the largest revenue share, while **Home Office** achieves a slightly healthier margin (~14.04% vs. ~11.54% for Consumer).
5. **Major profit leaks:** Three sub-categories are net loss-makers: **Tables (-$17,725.48)**, **Bookcases (-$3,472.56)**, and **Supplies (-$1,189.10)**.

### Actionable Recommendations
- **Cap discounts at 20%** across standard orders, especially in Furniture (`Tables`, `Bookcases`) and `Supplies`, where aggressive markdowns erase margins.
- **Audit the Central region** to understand why its profit trails the smaller South region (check discount frequency and freight/shipping mix).
- **Double down on Technology & Office Supplies** and target repeat buyers in the higher-margin **Home Office** and **Corporate** segments.

## How to Run
```bash
pip install pandas numpy matplotlib seaborn
```
Open `Personal Data Analysis Project task` in VS Code and run your notebook or script from top to bottom.

