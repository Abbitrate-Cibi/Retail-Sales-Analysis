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

## Data Visualization & Business Insights (Tableau)

![Retail_Sales_Performance_Dashboard](./images/Retail_Sales_Performance_Dashboard.png)

1. **Annual Sales by Payment Method (*Annual revenue for each payment method*)**
   * **Insight:** Total sales stayed steady from 2022 (`R510,330`) to 2023 (`R491,312`) and reached a high in 2024 (`R524,881`), while 2025 (`R25,549`) only includes January sales. Across all full years, **Cash** brought in the most money (`R187,458` in 2024), followed closely by **Digital Wallet** (`R172,340`) and **Credit Card** (`R165,084`), with customers spending about the same amount per order (`R125–R134`) regardless of how they paid.
   * **Recommendation:** Keep checkout fast and easy for all three payment methods instead of spending extra money pushing just one payment option, since customers use all three almost equally.

2. **Category Sales vs. Average Item Price (*Revenue by category and average price per unit in a category*)**
   * **Insight:** Categories with higher item prices bring in the most money. **Butchers** (`R208,118` total sales; `R25.20` average price) and **Electric household essentials** (`R203,814` total sales; `R24.49` average price) lead in revenue, while **Milk Products** (`8,339` units sold) brings in the least money (`R180,112`) because its items cost less on average (`R21.34`).
   * **Recommendation:** Offer multi-item bundles (such as "buy 3 and save") for popular, lower-priced items like **Milk Products** and **Food** so customers spend more per trip, while keeping top earners like **Butchers** and **Electric household essentials** well-stocked and easy to find.

3. **In-Store vs. Online Sales (*Location revenue %share*)**
   * **Insight:** Sales are split almost 50/50 between **Online (`50.99%` / `R791,401`)** and **In-store (`49.01%` / `R760,670`)**. Online brings in slightly more orders (`6,068` vs. `5,903`) and a slightly higher average spend per order (`R130.42` vs. `R128.86`).
   * **Recommendation:** Connect both shopping channels more closely—for example, by letting customers buy online and pick up in-store—and run the same deals both online and in physical stores so both continue to grow together.

4. **Impact of Discounts (*Discount Effectiveness*)**
   * **Insight:** Customers spend almost the exact same amount per order whether they get a discount (`R130.49`) or not (`R129.95`), and they buy roughly the same number of items (`5.53` vs. `5.58` items). Right now, discounts are mostly giving away profit on items customers would likely buy anyway.
   * **Recommendation:** Stop offering general discounts on small orders and switch to minimum-spend deals (such as *"Spend R150, get 10% off"* or *"Buy 7 or more items to save"*) so discounts encourage customers to add more to their basket.
