# E-Commerce Sales Data Explorer

### Dataset Exploration and Statistical Summary using Python & Pandas

## 📌 Overview

**E-Commerce Sales Data Explorer** is a Python-based data analysis project designed to explore, inspect, and understand an e-commerce sales dataset using **Pandas, NumPy, Matplotlib, and Seaborn**.

The project demonstrates fundamental data analysis techniques, including dataset loading, structural inspection, statistical analysis, missing-value detection, duplicate detection, column selection, and record exploration.

The dataset contains **100 e-commerce orders and 13 attributes**, covering information about customers, locations, products, quantities, prices, discounts, sales, ratings, and payment methods.

---

## 🎯 Objectives

The main objectives of this project are to:

* Load an e-commerce CSV dataset into a Pandas DataFrame.
* Understand the basic structure of the dataset.
* Inspect the first and last records.
* Examine random and selected records.
* Determine the number of rows and columns.
* Identify available columns and their data types.
* Generate descriptive statistical summaries.
* Check for missing values.
* Calculate missing-value percentages.
* Detect duplicate records.
* Remove duplicate records when necessary.
* Select individual and multiple columns.
* Understand numerical and categorical data within the dataset.

---

## 📊 Dataset

The project uses:

```text
Day8_Ecommerce_Sales_Dataset.csv
```

The dataset contains **100 rows and 13 columns**.

### Dataset Columns

| Column             | Description                        |
| ------------------ | ---------------------------------- |
| `Order_ID`         | Unique identifier for each order   |
| `Order_Date`       | Date on which the order was placed |
| `Customer`         | Customer name                      |
| `City`             | Customer/order city                |
| `Region`           | Geographic region                  |
| `Category`         | Product category                   |
| `Product`          | Product name                       |
| `Quantity`         | Number of units purchased          |
| `Unit_Price`       | Price per unit                     |
| `Discount_Percent` | Discount applied to the order      |
| `Total_Sales`      | Final sales value                  |
| `Rating`           | Customer/product rating            |
| `Payment_Method`   | Method used for payment            |

The notebook confirms all 13 columns and their names.

---

## 🛠️ Technologies Used

* **Python 3**
* **Pandas** – Data loading, manipulation, inspection, and analysis
* **NumPy** – Numerical operations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **Google Colab** – Development environment

The notebook imports Pandas, NumPy, Matplotlib, and Seaborn at the beginning of the analysis.

---

## 🔍 Analysis Performed

### 1. Dataset Loading

The CSV file is uploaded through Google Colab and loaded into a Pandas DataFrame using:

```python
from google.colab import files

uploaded = files.upload()
filename = list(uploaded.keys())[0]

df = pd.read_csv(filename)
```

This allows the analysis to work with a user-provided CSV file.

---

### 2. Inspecting Dataset Records

The project uses:

```python
df.head()
```

to inspect the first five records and:

```python
df.tail()
```

to inspect the final five records.

It also uses:

```python
df.iloc[0:10]
```

## to examine the first ten records.

### 3. Dataset Dimensions

The dataset contains:

```text
100 Rows
13 Columns
```

This is obtained using:

```python
df.shape
```

The notebook reports:

```text
Rows and Columns: (100, 13)
```

---

### 4. Dataset Information

The `df.info()` function is used to inspect:

* Number of entries
* Column names
* Non-null values
* Data types
* Memory usage

The dataset contains 100 non-null values in every column. The numerical columns include integer and floating-point fields, while categorical/textual information is stored as object data types in the loaded DataFrame.

---

### 5. Statistical Analysis

The project uses:

```python
df.describe(include='all')
```

to generate descriptive statistics for numerical and categorical columns.

Some important numerical statistics include:

| Metric  | Quantity | Unit Price | Discount | Total Sales | Rating |
| ------- | -------: | ---------: | -------: | ----------: | -----: |
| Mean    |     2.94 |    1647.00 |     6.50 |     4472.63 |  4.322 |
| Minimum |        1 |        499 |        0 |      449.10 |    3.5 |
| Maximum |        5 |       3499 |       15 |    13995.00 |    5.0 |

The notebook's statistical summary also reports 23 unique products, 15 cities, 5 categories, 4 regions, and 5 payment methods.

---

### 6. Missing Value Analysis

Missing values are checked using:

```python
df.isnull().sum()
```

The analysis reports **0 missing values across all 13 columns**.

The percentage of missing values is also calculated using:

```python
(df.isnull().sum() / len(df)) * 100
```

The result is **0% missing data for every column**.

---

### 7. Duplicate Detection

Duplicate records are identified using:

```python
df.duplicated().sum()
```

The dataset contains:

```text
0 duplicate rows
```

The notebook also demonstrates duplicate removal with:

```python
df = df.drop_duplicates()
```

The dataset remains at **100 rows and 13 columns** after this operation.

---

### 8. Column Exploration

The project displays all available columns using:

```python
for i, column in enumerate(df.columns, 1):
    print(i, ":", column)
```

It also demonstrates selecting individual columns:

```python
df['Total_Sales'].head()
```

and multiple columns:

```python
df[['Product', 'Category', 'City', 'Total_Sales', 'Quantity']].head()
```

## This demonstrates practical Pandas column-selection techniques.

## 📈 Dataset Summary

The analyzed dataset contains:

* **100 orders**
* **13 columns**
* **23 unique products**
* **25 unique customers**
* **15 cities**
* **4 regions**
* **5 product categories**
* **5 payment methods**
* **No missing values**
* **No duplicate rows**

The average order quantity is **2.94 units**, average unit price is **₹1,647**, average discount is **6.5%**, average total sales value is **₹4,472.63**, and average rating is **4.322**.

---

## 📂 Project Structure

```text
E-Commerce-Sales-Data-Explorer/
│
├── Day8_Ecommerce_Sales_Dataset.csv
├── ECommerce_Sales_Data_Explorer.ipynb
└── README.md
```

---

## ▶️ How to Run

### Option 1: Google Colab

1. Open Google Colab.
2. Upload the `.ipynb` notebook.
3. Run the cells sequentially.
4. When prompted, upload:

   ```text
   Day8_Ecommerce_Sales_Dataset.csv
   ```
5. Execute the remaining cells to perform the analysis.

### Option 2: Jupyter Notebook

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook and run the cells sequentially.

---

## 💡 Key Learning Outcomes

This project demonstrates practical understanding of:

* Pandas DataFrames
* CSV file handling
* DataFrame inspection
* Dataset dimensions
* Column and index exploration
* Data types
* Descriptive statistics
* Missing-value analysis
* Duplicate detection
* Data cleaning
* Column selection
* Basic exploratory data analysis

---

## 🚀 Future Improvements

The project can be extended by adding:

* Monthly sales trend analysis
* Sales analysis by region and city
* Top-selling products
* Category-wise revenue analysis
* Payment-method analysis
* Customer purchase analysis
* Discount versus sales analysis
* Rating versus sales analysis
* Correlation analysis
* Interactive dashboards
* Advanced data visualizations
* Sales forecasting using machine learning

---

## 📄 License

This project is intended for **educational and academic purposes**.
