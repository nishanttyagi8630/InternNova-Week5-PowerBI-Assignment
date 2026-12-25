# Week 5 Assignment: Power BI & Business Intelligence
**Project Title:** Sales & Business Performance Dashboard (2025)

---

## Task 1: Power BI Introduction & Data Import
- **Purpose of Power BI in Data Analytics:** Power BI is a business intelligence tool used to connect raw data from different sources, clean and transform it, build relationships between tables, and create interactive visual reports so businesses can make data-driven decisions easily.
- **Dataset Imported:** Imported 3 related CSV tables into Power BI Desktop:
  1. `sales_orders.csv` (`Order_ID`, `Order_Date`, `Customer_ID`, `Product_ID`, `Quantity`, `Discount(%)`, `Payment_Mode`, `Internal_Log_Code`)
  2. `customers.csv` (`Customer_ID`, `Customer_Name`, `Segment`, `City`, `Region`)
  3. `products.csv` (`Product_ID`, `Product_Name`, `Category`, `Unit_Cost`, `Unit_Price`)
- **Data Types Verified:** Checked column headers in Power Query to ensure IDs and text fields are set to **Text**, dates are set to **Date**, and quantities, prices, and discounts are set to **Numeric** types.

---

## Task 2: Data Cleaning & Preparation (Power Query)
Performed the following cleaning steps in Power Query Editor before loading the data:
1. **Removed Unnecessary Columns:** Removed `Internal_Log_Code` from `sales_orders` as it was not needed for business analysis.
2. **Removed Duplicates:** Removed duplicate records based on primary keys (`Order_ID` in `sales_orders`, `Customer_ID` in `customers`, and `Product_ID` in `products`).
3. **Handled Missing Values:** Replaced `null` values in `Quantity` with `1` and missing values in `Payment_Mode` with `UPI`.
4. **Cleaned Text & Formatting:** Applied `Transform -> Trim` on `Customer_Name` to remove extra leading/trailing spaces.
5. **Renamed Columns & Fixed Types:** Renamed `Discount_Pct` to `Discount(%)` and verified `Order_Date` as Date and `Quantity` as Numeric.

---

## Task 3: Data Modeling & Relationships
Created a star-schema data model in the **Model View** with `sales_orders` as the central fact table connected to two dimension tables:
- **`products` -> `sales_orders` (`One-to-Many`, `1:*`):** Connected via `Product_ID`. One product can appear in multiple sales orders.
- **`customers` -> `sales_orders` (`One-to-Many`, `1:*`):** Connected via `Customer_ID`. One customer can place multiple orders over time.

---

## Task 4: DAX Calculated Columns & Measures
Created **2 Calculated Columns** in `sales_orders` and **5 DAX Measures**:

### Calculated Columns:
1. **Sales Amount:**
   ```dax
   Sales Amount = sales_orders[Quantity] * RELATED(products[Unit_Price]) * (1 - sales_orders[Discount(%)] / 100)
   ```
2. **Profit:**
   ```dax
   Profit = sales_orders[Sales Amount] - (sales_orders[Quantity] * RELATED(products[Unit_Cost]))
   ```

### DAX Measures & Results:
1. **Total Sales:** `Total Sales = SUM(sales_orders[Sales Amount])` -> **₹14,21,000.55 (1.42M)**
2. **Total Profit:** `Total Profit = SUM(sales_orders[Profit])` -> **₹5,21,455.55 (521.46K)**
3. **Average Sales:** `Average Sales = AVERAGE(sales_orders[Sales Amount])` -> **₹4,736.67 (4.74K)**
4. **Total Orders:** `Total Orders = COUNTROWS(sales_orders)` -> **300**
5. **Max Order Value:** `Max Order Value = MAX(sales_orders[Sales Amount])` -> Highest single order revenue

---

## Task 5 & Task 6: Visualizations & Interactive Dashboard
Built an interactive single-page dashboard (**Sales & Business Performance Dashboard 2025**) containing:
- **4 KPI Cards:** Average Sales (`4.74K`), Total Sales (`1.42M`), Total Profit (`521.46K`), and Total Orders (`300`).
- **Clustered Column Chart:** Total Sales by Category (`Furniture`, `Electronics`, `Office Supplies`).
- **Line Chart:** Monthly Sales Trend from January to December.
- **Donut Chart:** Total Sales Share by Payment Mode (`UPI`, `Credit Card`, `Debit Card`, `Net Banking`, `Cash on Delivery`).
- **Summary Table:** Product-wise `Total Orders`, `Total Sales`, and `Total Profit`.
- **2 Interactive Slicers:** `Segment` (`Consumer`, `Corporate`, `Home Office`) and `Region` (`East`, `North`, `South`, `West`) to dynamically filter all visuals.

---

## Task 7: Business Insights & Recommendations

### Key Business Insights:
1. **Strong Overall Profitability:** Across **300 total orders**, the business generated **₹1.42M in Total Sales** and **₹521.46K in Total Profit**, achieving a healthy overall profit margin of roughly **36.7%** with an average order value of **₹4.74K**.
2. **Highest & Lowest Performing Categories:** **Furniture** and **Electronics** are the top revenue drivers (contributing the majority of total sales, led by high-ticket items like *24 Inch Monitor*, *Ergonomic Office Chair*, and *Wooden Study Desk*), whereas **Office Supplies** is the lowest performing category in terms of total revenue despite steady order counts.
3. **Seasonal Sales Peak in Q4:** The monthly trend line shows noticeable growth in the second half of the year, peaking sharply in **October** and **December** due to festive and year-end demand, while **November** saw a temporary dip after the October surge.
4. **Digital Payments Dominate:** **UPI** is the most preferred payment method among customers, accounting for the largest share of revenue (~38%, around **₹485.5K**), followed by **Credit Card** (~27%) and **Debit Card** (~18%).
5. **High-Value vs. High-Volume Products:** High-unit-price products like *24 Inch Monitor* (₹3.20L sales) and *Ergonomic Office Chair* (₹2.87L sales) generate the highest revenue and profit, whereas low-cost items like *Wireless Mouse* and *Desk Organizer* drive high order volume (27–28 orders each) but lower total revenue.

### Actionable Business Recommendations:
1. **Bundle Office Supplies with Electronics & Furniture:** Since **Office Supplies** has the lowest revenue share despite regular demand, introduce combo discounts (e.g., offering a *Wireless Mouse*, *USB-C Hub*, or *Desk Organizer* at a bundled price with laptops, monitors, or study desks) to increase average order value.
2. **Run Targeted Promotions in November & Promote UPI Cashback:** To smooth out the post-October sales dip seen in **November**, launch targeted mid-quarter campaigns for Corporate and Consumer segments, and partner with **UPI** payment providers for instant cashback offers since UPI is already the top customer choice.
