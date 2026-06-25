# ☕ Cafe Sales Analysis 
 
A Power BI dashboard analysing café sales transactions, covering revenue trends, item performance, payment behaviour, and location distribution. This project also demonstrates a **data cleaning workflow** — the source table is named `dirty_cafe_sales`, reflecting that raw, uncleaned data was transformed as part of the project.
 
---
 
## 📊 Dashboard Overview
 
The report is a single-page interactive dashboard with the following visuals:
 
| Visual | Chart Type | Description |
|---|---|---|
| Monthly % | Line Chart | Month-over-month percentage change in sales |
| Items Sold | Clustered Bar Chart | Quantity sold per menu item |
| Weekly Quantity | Clustered Column Chart | Total quantity sold broken down by day of the week |
| Item Revenue | Clustered Column Chart | Total revenue generated per menu item |
| Payment Method | Donut Chart | Distribution of transactions by payment method |
| Location | Donut Chart | Distribution of transactions by café location |
 
### KPI Cards
 
Four summary cards are displayed on the dashboard:
 
| Card | Description |
|---|---|
| **Total Transactions** | Count of all sales transactions |
| **Quantity Sold** | Total number of items sold |
| **Revenue** | Total revenue across all transactions |
| **Most Sold Item** | The top-selling menu item |
 
---

## Dashboard
<img width="974" height="520" alt="cafe sales dashboard" src="https://github.com/user-attachments/assets/307a5ac3-1bed-4d5e-ac67-757ffd9a82f8" />

---

## 💡 Key Insights the Dashboard Answers
 
- Which menu items generate the most revenue vs. the most volume?
- How do sales vary across days of the week?
- What is the month-on-month growth trend?
- How do customers prefer to pay?
- Which café location drives the most transactions?

---
 
## 🗂️ Data Model
 
The report is powered by a single table:
 
### `dirty_cafe_sales`
 
> The table name reflects the raw/uncleaned state of the original dataset. Data cleaning and transformation were applied as part of this project (via Power Query).
 
| Column / Measure | Type | Description |
|---|---|---|
| `Item` | Column | Name of the café menu item sold |
| `Quantity` | Column | Number of units sold per transaction |
| `Total Spent` | Column | Revenue value for each transaction |
| `Payment Method` | Column | Method used to pay (e.g. cash, card) |
| `Location` | Column | Café location or branch |
| `Month` | Column | Month derived from transaction date |
| `Week Name` | Column | Day of the week derived from transaction date |
| `Total Transactions` | Measure | Count of all transactions |
| `Quantity Sold` | Measure | Sum of all quantities sold |
| `Revenue` | Measure | Sum of total spent across all transactions |
| `Most Sold Item` | Measure | Item with the highest total quantity sold |
| `Month %` | Measure | Month-over-month percentage change in sales |


---
 
## 📌 Notes
 
- The dataset originates from a dirty/raw source — Power Query transformations within the file handle cleaning
- All visuals are cross-filtered and interactive
