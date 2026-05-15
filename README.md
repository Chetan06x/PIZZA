# PIZZA

# Pizza Sales Analytics Dashboard – README

## Project Overview

The **Pizza Sales Analytics Dashboard** is an interactive multi-page Power BI dashboard designed to analyze pizza sales performance, revenue trends, customer orders, and quantity distribution. The dashboard provides business insights into sales categories, outlet performance, payment methods, order behavior, and product popularity. 

---

# Dashboard Objectives

This dashboard helps users:

* Monitor pizza sales revenue
* Analyze customer order trends
* Track product quantity performance
* Compare category-wise sales
* Understand outlet and city performance
* Improve restaurant sales decision-making

---

# Dashboard Pages

The dashboard contains 4 major analysis pages:

1. Overview Dashboard
2. Revenue Analysis
3. Total Orders Analysis
4. Quantity Analysis

---

# 1. Overview Dashboard

The overview page provides a high-level summary of pizza business performance. 

## KPIs

| KPI                 | Value |
| ------------------- | ----- |
| Total Revenue       | 1441  |
| Total Orders        | 50    |
| Total Quantity      | 96    |
| Average Order Value | 29    |
| Avg Pizza Per Order | 2     |

---

## Visualizations Included

### Revenue Trends

Line chart showing revenue fluctuations over time.

### Revenue by Category

Pie/Donut chart comparing:

* Chicken
* Veggie
* Classic
* Supreme

### Total Revenue by Size

Bar chart comparing pizza sizes.

### Sales by Days

Trend analysis of daily sales.

### Average Sales Price by Shift

Line chart analyzing:

* Morning
* Afternoon
* Evening shifts

---

# 2. Revenue Analysis Dashboard

This page focuses on revenue-related business insights. 

## Revenue KPIs

| KPI                  | Value |
| -------------------- | ----- |
| Total Revenue        | 1441  |
| Monthly Growth %     | 0     |
| Max Daily Revenue    | 416   |
| Top Revenue Category | 540   |

---

## Revenue Visualizations

### Revenue Trends

Tracks revenue performance over time.

### Revenue by Payment Method

Analysis of:

* Card
* Online
* Cash payments

### Total Revenue by Outlet

Outlet performance comparison:

* Downtown Outlet
* Uptown Outlet
* West Side Outlet

### Revenue by Category

Treemap visualization comparing pizza categories.

### Revenue by City

Map visualization displaying geographic revenue analysis.

---

# 3. Total Orders Dashboard

This page analyzes customer ordering behavior and outlet performance. 

## Order KPIs

| KPI               | Value   |
| ----------------- | ------- |
| Total Orders      | 50      |
| Orders Per Day    | 50      |
| Sum of Order Time | 749     |
| First Category    | Chicken |

---

## Order Visualizations

### Orders by Hours

Bar chart showing hourly order distribution.

### Order Type Distribution

Pie chart analyzing:

* Weekday orders
* Weekend orders

### Orders by Type

Comparison of order counts.

### Orders by Outlet

Outlet-wise order count:

* Downtown Outlet – 19
* Uptown Outlet – 18
* West Side Outlet – 13

### Order Trends Map

Geographic trend visualization using map analytics.

---

# 4. Quantity Analysis Dashboard

This page focuses on pizza quantity performance and product popularity. 

## Quantity KPIs

| KPI                      | Value   |
| ------------------------ | ------- |
| Total Quantity           | 96      |
| Avg Qty Per Order        | 2       |
| Highest Selling          | Chicken |
| Top Category by Quantity | Chicken |

---

## Quantity Visualizations

### Quantity by Pizza

Bar chart showing best-selling pizzas.

Top products include:

* The Thai Chicken
* The California Chicken
* The Classic
* The Spinach
* The Veggie

### Quantity by Category

Pie chart comparing:

* Chicken
* Veggie
* Classic
* Supreme

### Total Quantity by Year and Category

Scatter/line chart analyzing yearly category trends.

### Total Quantity by Size

Combo chart comparing:

* Large (L)
* Medium (M)
* XL
* Small (S)

### Day and Shift Analysis

Map/chart visualization comparing:

* Morning
* Afternoon
* Evening shifts

---

# Dashboard Design

## Theme

The dashboard uses a vibrant fast-food-inspired design with:

* Pink gradient background
* Purple visual elements
* Pizza-themed graphics and icons
* Rounded KPI cards

## UI Features

* Interactive navigation buttons
* Multi-page layout
* Dynamic visual interactions
* Modern restaurant analytics styling

---

# Filters & Navigation

The dashboard includes page navigation buttons for:

* Overview
* Revenue
* Total Orders
* Quantity Analysis

This creates a smooth interactive user experience.

---

# Tools & Technologies Used

* Power BI Desktop
* DAX Measures
* Power Query
* Data Modeling
* Interactive Charts
* Map Visualizations

---

# Suggested DAX Measures

## Total Revenue

```DAX
Total Revenue = SUM(Sales[Revenue])
```

## Total Orders

```DAX
Total Orders = DISTINCTCOUNT(Sales[Order_ID])
```

## Total Quantity

```DAX
Total Quantity = SUM(Sales[Quantity])
```

## Average Order Value

```DAX
Avg Order Value =
DIVIDE(
    [Total Revenue],
    [Total Orders]
)
```

## Avg Pizza Per Order

```DAX
Avg Pizza Per Order =
DIVIDE(
    [Total Quantity],
    [Total Orders]
)
```

---

# Business Insights

* Chicken pizzas generate the highest sales and quantity.
* Large-size pizzas contribute the highest quantity sales.
* Downtown Outlet performs best in total orders.
* Card and online payments are major transaction methods.
* Sales fluctuate significantly across days and shifts.

---

# Future Improvements

Possible enhancements:

* Customer segmentation analysis
* Profit margin tracking
* Delivery performance analysis
* Customer feedback integration
* Real-time sales monitoring
* Forecasting future demand
* Mobile responsive dashboard

---

# Dataset Fields Used

The dashboard analyzes:

* Revenue
* Orders
* Quantity
* Pizza Category
* Pizza Name
* Size
* Shift
* Payment Method
* Outlet
* City
* Order Time

---

# Conclusion

The **Pizza Sales Analytics Dashboard** provides a complete restaurant business intelligence solution using Power BI. It combines revenue tracking, order analysis, quantity monitoring, and outlet performance into an engaging and interactive dashboard experience for better operational and sales decision-making. 
