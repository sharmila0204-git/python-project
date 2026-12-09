# 🍔 QuickBite Food Delivery Data Analytics Project

An end-to-end Exploratory Data Analysis (EDA) project built with Python to evaluate revenue drivers, customer behavior, restaurant performance, and delivery operations for **QuickBite**, an online food delivery platform.

---

## 📌 Project Overview

The goal of this analysis is to transform raw transactional data across five relational datasets into actionable business recommendations. The workflow is divided into two main phases:
1. **Data Cleaning & Preprocessing:** Auditing missing values, checking for duplicates, parsing timestamps, and engineering date features.
2. **Exploratory Data Analysis (EDA):** Merging datasets to uncover high-performing markets, segment customers by lifetime spend, identify operational bottlenecks, and evaluate payment gateway reliability.

---

## 🛠️ Tech Stack & Libraries

* **Language:** Python 3.x
* **Environment:** Jupyter Notebook
* **Data Manipulation:** `Pandas`, `NumPy`
* **Data Visualization:** `Matplotlib`, `Seaborn`

---

## 📂 Dataset Architecture

The analysis integrates five core datasets:
* `customers.csv` — Customer demographics, signup dates, and membership tiers (`Regular`, `Premium`, `New`).
* `orders.csv` — Order timestamps, delivery durations, order amounts, discounts, and order statuses (`Delivered`, `Cancelled`, `Pending`).
* `restaurants.csv` — Restaurant locations, cuisine types, and customer ratings.
* `menu_items.csv` — Item categories and pricing per restaurant.
* `payments.csv` — Payment methods (`Debit Card`, `Credit Card`, `UPI`, `Cash`) and transaction statuses (`Paid`, `Pending`, `Failed`).

---

## 🧹 Data Cleaning & Feature Engineering

* **Missing Value Imputation:** 
  * Replaced missing values in `customer_segment` with `'Unknown'`.
  * Imputed missing `delivery_minutes` using the column mean (`48.98` mins).
* **DateTime Extraction:** Converted `signup_date`, `order_date`, and `payment_date` to `datetime` objects to extract `year`, `month`, `day`, and `day_name` features.
* **Metric Creation:** Calculated net revenue per order (`Revenue = order_amount - discount`) and performed relational joins (`customer_orders` and `restaurant_performance`).

---

## 🔍 Key Findings & Insights

### 1. Business & Regional Performance
* **Overall Revenue:** Generated **₹46,244.73** in net revenue across **50 orders** (38 Delivered, 6 Cancelled, 6 Pending), with an Average Order Value (AOV) of **₹956.79**.
* **City Breakdown:** **Kolkata** led all markets in net revenue (**₹8,040.89**), followed by Delhi and Pune. **Hyderabad** generated the lowest revenue (**₹936.10**).
* **Top Cuisines:** **Indian** cuisine generated the highest revenue (**₹12,819.50**) and order volume (14 orders), while Fast Food generated the lowest (**₹841.37**).
* **Discount Impact:** Observed a slight negative correlation (**-0.14**) between discount size and net revenue, indicating that flat discounting reduces overall margins.

### 2. Customer Analytics
* **Segment Drivers:** `Regular` and `Premium` segments accounted for the majority of platform revenue.
* **Value Tiering:** Used quantile-based binning (`pd.qcut`) to group active users into **Low**, **Medium**, and **High-Value** cohorts, with **Tanya Sinha** leading total spend at **₹4,963.76**.
* **Churn / Ghost Users:** Identified **3 registered customers** (Riya Bose, Neha Krishnan, and Sana Khan) who have never placed an order.

### 3. Restaurant & Operational Efficiency
* **Delivery Times:** The overall average delivery time was **48.98 minutes**, with **62% of orders** exceeding 45 minutes. Pune experienced the longest average wait time (**56.66 minutes**).
* **Monthly Trend:** Average delivery time peaked in **July (56.70 mins)** before dropping significantly in **August (43.60 mins)** and **September (45.54 mins)**.
* **Top Performers:** **Dosa Corner** and **Chai & Snacks** stood out for maintaining high order volume, strong revenue, and sub-45-minute average delivery times.

### 4. Payment Analytics
* **Popularity vs. Reliability:** **Debit Card** was the most frequently used method (15 transactions), while **Credit Card** achieved a **100% payment success rate**. Only **3 failed payments** occurred across the dataset.

---

## 💡 Strategic Recommendations

1. **Expand & Optimize in Hyderabad:** Address the low order volume and >45-minute delivery times in Hyderabad through localized marketing campaigns and delivery partner incentives.
2. **Convert Ghost Users:** Launch automated onboarding promotions (e.g., first-order vouchers) targeting registered users with zero order history.
3. **Re-evaluate Discount Strategy:** Replace broad discounts with targeted promotions on high-AOV cuisines to protect net revenue.
4. **Partner with High-Delay Restaurants:** Work with high-revenue restaurants experiencing slow delivery times (such as Mumbai Meals and Spice Route) to streamline kitchen prep times and prevent rating drops.

---

## 🚀 How to Run This Project

1. Clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Install the required dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Run the notebooks in order:
   * `01_data_cleaning.ipynb` — Cleans raw CSVs and exports processed files.
   * `02_exploratory_analysis.ipynb` — Performs aggregations, statistical checks, and generates visualizations.
