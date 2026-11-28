# Retail-Sales-Analysis

* **Business Scenario:** A multi-category retailer wants to evaluate annual sales performance, identify underperforming locations, and                              optimize category discounts.
* **Core Business Questions to Answer:**
  - What are total revenue, total quantity sold, and average order value across all payment channels?
  - Which product categories drive the highest profit margins vs. revenue volume?
  - How does sales performance vary between in-store vs. online across different regions?
  - Are applied discounts driving higher purchase volume, or just eroding overall margins?

* **A preview of raw retail sales data:**

     The sales data covers the period from 2022 to 2025.This dataset is from Kaggle.
  ![Sales Data Preview](./images/raw_sales_data_preview.png)
  Access the full dataset in Excel here: [Retail Sales Raw Data(2022-2025)](https://1drv.ms/x/c/a282aff7861e3197/IQDPNTdEtCgBQoU2jLDB22wdAddUrRxGkN5AaStfGCBvBGg?e=i9LoMt&nav=MTVfezE5RDE5MkRFLTRCQ0QtNDUyMS1BQ0I1LTA1MEE3N0VBRTg0N30)
    
## Data Cleaning Process
* **A preview of the cleaned retail sales data:**
   
  The full sales dataset was cleaned using Excel and it can be accessed here : [Cleaned Retail Sales Data(2022-2025)](https://1drv.ms/x/c/a282aff7861e3197/IQDPNTdEtCgBQoU2jLDB22wdAddUrRxGkN5AaStfGCBvBGg?e=Fuq3Pj)
  ![Cleaned Sales Data](./images/cleaned_retail_sales_data.png)

---

 **1. Handling Missing Values**

* **Deducing Missing Prices (`Price Per Unit`):**
  * Calculated missing unit prices by dividing `Total Spent` by `Quantity` ($\text{Price Per Unit} = \frac{\text{Total Spent}}{\text{Quantity}}$). 
  * This successfully filled all missing price fields across the dataset.

* **Addressing Unresolvable Missing Values (`Quantity` & `Total Spent`):**
  * Identified that missing values in `Quantity` always co-occurred with missing values in `Total Spent`.
  * Because neither value could be mathematically inferred without the other, these incomplete records will be filtered out during sales total calculations.

* **Inferring Missing Product Names (`Item`):**
  * Applied category-by-category lookup rules using nested `XLOOKUP` and `FILTER` functions, referencing the product catalog metadata from the [Retail Store Sales: Dirty for Data Cleaning](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning/data) dataset.
  * This successfully populated all missing item names based on their unique static prices within each respective category.

---

**2. Standardising Data Types & Formatting**

* **Text Formatting (IDs & Categories):**
  * Formatted `Transaction ID`, `Customer ID`, `Category`, `Item`, `Payment Method`, and `Location` columns as **Text**.
  * *Purpose:* Prevents Excel from stripping leading zeros, converting numerical IDs into scientific notation, or truncating text.

* **Numeric & Currency Formatting:**
  * Formatted `Quantity`, `Price Per Unit`, and `Total Spent` as **Number**.
  * Added **2 decimal places** to `Price Per Unit` and `Total Spent` to align with standard currency representation.

---

**3. Visual Layout & Alignment**

* **Left Alignment:**
  * Standardised cell alignment across all columns to the **left** to ensure visual consistency and improved readability across all data types.

  ## Exploratory Data Analysis (Python)

The full exploratory data analysis (EDA) code and rendered outputs are available in [Retail_Sales_Analysis.ipynb](Python%20Notebook/Retail_Sales_Analysis.ipynb). This notebook contains the data cleaning steps, aggregations, and tables that generate the insights and answers for each of the core business questions.
