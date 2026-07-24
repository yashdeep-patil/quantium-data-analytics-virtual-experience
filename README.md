# Quantium Data Analytics Virtual Experience

This repository contains my solution for the **Quantium Data Analytics Virtual Experience** on Forage. The project focuses on customer analytics, purchasing behaviour, and evaluating the impact of a retail store trial using Python and data visualization.

---

## Project Overview

The objective of this project was to analyze retail transaction data to identify valuable customer segments, understand purchasing behaviour, and measure the effectiveness of a store trial.

The project is divided into two main tasks:

- **Task 1:** Customer Analytics
- **Task 2:** Store Trial Analysis & Business Recommendations

---

## Dataset

The analysis uses the following datasets:

- **QVI Transaction Data** – Product purchases, sales, quantity, and transaction details.
- **QVI Purchase Behaviour** – Customer information including Life Stage and Premium Customer segment.
- **QVI_data.csv** – Processed dataset created during Task 1 by cleaning and merging the transaction and customer datasets. This dataset is used for further analysis and visualization.

---

## Project Structure

```
quantium-data-analytics-virtual-experience/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── Customer_Analytics.ipynb
│   └── Store_Trial_Analysis.ipynb
│
├── reports/
│   ├── Quantium_Task3_Presentation.pptx
│   └── Observations.md
│
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

---

## Analysis Workflow

### Task 1 – Customer Analytics

- Loaded the transaction and customer datasets.
- Cleaned missing values and removed non-chip products.
- Engineered features such as **BRAND** and **PACK_SIZE**.
- Merged the datasets to create **QVI_data.csv**.
- Performed exploratory data analysis and customer segmentation.
- Analyzed:
  - Sales by Life Stage
  - Sales by Premium Customer Segment
  - Average Spend per Customer
  - Average Price per Unit
  - Customer purchasing behaviour

### Task 2 – Store Trial Analysis

- Selected appropriate control stores.
- Compared trial and control stores before and after the trial.
- Calculated sales uplift.
- Performed statistical significance testing.
- Evaluated trial effectiveness.
- Prepared business recommendations.

---

## Key Findings

- Older Singles/Couples generated the highest total sales.
- Mainstream customers contributed the largest share of category sales.
- Average spend per customer remained relatively consistent across customer segments.
- Average price per unit showed only small differences between customer groups.
- Trial Stores **77**, **86**, and **88** showed improved performance after the trial.
- **Store 86** demonstrated the strongest uplift.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook

---

## Business Recommendations

- Focus marketing efforts on high-value customer segments.
- Expand successful trial strategies to similar stores.
- Continue monitoring store performance using matched control stores.
- Use targeted promotions to improve customer engagement.

---

## How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/quantium-data-analytics-virtual-experience.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Open the notebooks

```bash
jupyter notebook
```

---

## Project Deliverables

- Customer Analytics Notebook
- Store Trial Analysis Notebook
- Business Presentation (PowerPoint)
- Project Documentation

---

## Author

**Yashdeep Patil**

GitHub: https://github.com/yashdeep-patil

LinkedIn: https://www.linkedin.com/in/yashdeep-patil-13158232b/