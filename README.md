# E-commerce Sales & Customer Analytics

An exploratory data analysis project investigating customer
purchasing behavior, sales performance, product demand and
delivery efficiency within the Brazilian e-commerce market.

**Author:** Anamaria Huțuțucă  
**Project Status:** In Progress  
**Domain:** E-commerce & Business Intelligence

---

## 1. Project Overview

This project explores real-world e-commerce transaction data
provided by Olist, a Brazilian e-commerce platform.

The objective is to identify purchasing patterns, evaluate
operational performance and develop data-driven recommendations
that could support business decision-making.

The analysis combines data exploration, statistical analysis,
data visualization and, in subsequent stages, SQL-based
analysis and interactive dashboards.

---

## 2. Business Objectives

The project aims to answer the following business questions:

- How does sales performance evolve over time?
- Which product categories generate the highest sales?
- What is the average order value?
- Which geographical regions contribute the most to sales?
- How frequently do customers return to place additional orders?
- What are the preferred payment methods?
- How efficient is the delivery process?
- How are delivery delays associated with customer satisfaction?
- Which sellers demonstrate the strongest performance?

---

## 3. Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains approximately 100,000 orders placed
between 2016 and 2018 across multiple Brazilian marketplaces.

It consists of nine interconnected CSV files.

| Dataset | Description |
|---------|-------------|
| Customers | Customer identifiers and geographical information |
| Orders | Order status and transaction timestamps |
| Order Items | Product prices and freight costs |
| Order Payments | Payment methods and transaction values |
| Order Reviews | Customer ratings and feedback |
| Products | Product categories and physical characteristics |
| Sellers | Seller identifiers and locations |
| Geolocation | ZIP code geographical coordinates |
| Category Translation | English translations of product categories |

The original datasets are excluded from this repository
and can be downloaded directly from the source.

---

## 4. Tools and Technologies

| Technology | Purpose | Status |
|------------|---------|--------|
| Python | Data processing and analysis | In use |
| Pandas | Data manipulation and exploration | In use |
| NumPy | Numerical computations | Installed |
| Matplotlib | Data visualization | In use |
| Seaborn | Statistical visualization | In use |
| Jupyter Notebook | Interactive analysis and documentation | In use |
| Git & GitHub | Version control | In use |
| PostgreSQL | Relational database analysis | Planned |
| Power BI | Interactive dashboards | Planned |

---

## 5. Project Structure

```text
ecommerce-sales-analysis/
│
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── 01_data_exploration.ipynb
├── sql/
├── dashboards/
├── reports/
├── images/
│   └── customer_purchase_frequency.png
├── .gitignore
├── requirements.txt
└── README.md
```

The structure includes local data directories and folders
reserved for upcoming analysis stages.

---

## 6. Exploratory Data Analysis

### 6.1 Customer Analysis

The initial analysis focuses on customer identification,
data quality and order frequency.

[View the complete analysis notebook](notebooks/01_data_exploration.ipynb)

#### Key Performance Indicators

| Metric | Value |
|--------|------:|
| Total Customer Records | 99,441 |
| Unique Customers | 96,096 |
| One-time Customer Rate | 96.88% |
| Repeat Order Customer Rate | 3.12% |
| Distinct Cities | 4,119 |
| Distinct States | 27 |

### 6.2 Customer Purchase Frequency

<p align="center">
  <img src="images/customer_purchase_frequency.png"
       alt="Customer Purchase Frequency Distribution"
       width="650">
</p>

### Key Findings

- 96.88% of customers placed a single order during the
  observation period.
- 3.12% of customers placed more than one order.
- Repeat ordering was relatively uncommon within the
  observed dataset.
- Further investigation is required to understand the
  factors associated with repeat purchasing behavior.

### Business Recommendations

- Evaluate the potential effectiveness of loyalty programs.
- Investigate the relationship between customer satisfaction
  and repeat purchases.
- Assess whether delivery performance is associated with
  customer retention.
- Identify product categories with higher repeat purchase rates.

### Limitations

The initial analysis includes all recorded orders,
regardless of their delivery status.

Customers entering the dataset near the end of the observation
period had less opportunity to place additional orders.

Further analysis of completed orders and customer cohorts
is required before drawing conclusions about customer retention.

---

## 7. Project Roadmap

- [x] Development environment setup
- [x] Data collection
- [x] Initial customer data exploration
- [x] Customer purchase frequency analysis
- [x] Initial data visualization
- [ ] Order status analysis
- [ ] Data cleaning and preprocessing
- [ ] Sales performance analysis
- [ ] Product category analysis
- [ ] Geographical analysis
- [ ] Delivery performance analysis
- [ ] Customer satisfaction analysis
- [ ] Customer cohort analysis
- [ ] SQL-based analysis
- [ ] Power BI dashboard
- [ ] Final business recommendations

---

## 8. How to Run the Project

The Python analysis was developed on Windows using Python 3.15.3.

### Clone the repository

```bash
git clone https://github.com/anamariahut/ecommerce-sales-analysis.git
```

### Navigate to the project directory

```powershell
Set-Location ecommerce-sales-analysis
```

### Create a virtual environment

```powershell
python -m venv .venv
```

### Activate the virtual environment on Windows

```powershell
.\.venv\Scripts\Activate.ps1
```

### Install the required dependencies

```powershell
python -m pip install -r requirements.txt
```

### Prepare the data

1. Download the original dataset from Kaggle.
2. Create the data/raw directory.
3. Extract all nine CSV files into data/raw.
4. Ensure the images directory exists.
5. Open the notebooks directory in the project.
6. Select the virtual environment as the Jupyter kernel.
7. Run the notebook cells sequentially.

---

## 9. Author

**Anamaria Huțuțucă**

MSc Student in Applied Mathematics  
BSc in Mathematics and Computer Science  
Alexandru Ioan Cuza University of Iași, Romania

[LinkedIn](https://www.linkedin.com/in/anamaria-huțuțucă-7b3798296)
|
[GitHub](https://github.com/anamariahut)