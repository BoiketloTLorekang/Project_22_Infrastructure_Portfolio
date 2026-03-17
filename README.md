# 📊 Project 22: Infrastructure Investment Portfolio Analytics

## 📌 Overview

This project presents a comprehensive analysis of an infrastructure investment portfolio across Africa. It focuses on evaluating asset performance, operational efficiency, and capital allocation strategies.

The analysis simulates how large-scale investment firms assess infrastructure assets such as energy plants, transport networks, and logistics hubs to drive long-term value creation.

---

## 🎯 Objectives

* Analyze overall portfolio performance (Revenue, Cost, Profit)
* Evaluate asset-level efficiency and profitability
* Identify high-performing and underperforming assets
* Support strategic capital allocation decisions

---

## 🗂️ Dataset Description

The dataset consists of three integrated tables:

### Infrastructure_Assets

* Asset_ID
* Asset_Name
* Country
* Region
* Asset_Type
* Capacity
* Year_Operational

### Financial_Performance

* Asset_ID
* Year
* Revenue_USD
* Operating_Cost_USD
* Maintenance_Cost_USD
* Capital_Investment_USD

### Utilization_Metrics

* Asset_ID
* Utilization_Rate
* Downtime_Days
* Output_Units

---

## 🔗 Data Model

* Infrastructure_Assets[Asset_ID] → Financial_Performance[Asset_ID]
* Infrastructure_Assets[Asset_ID] → Utilization_Metrics[Asset_ID]

---

## 📈 Key Measures (DAX)

```DAX id="1l8m7k"
Total Revenue = SUM(Financial_Performance[Revenue_USD])

Total Operating Cost = SUM(Financial_Performance[Operating_Cost_USD])

Total Maintenance Cost = SUM(Financial_Performance[Maintenance_Cost_USD])

Total Cost = [Total Operating Cost] + [Total Maintenance Cost]

Total Profit = [Total Revenue] - [Total Cost]

Total Assets = DISTINCTCOUNT(Infrastructure_Assets[Asset_ID])

Avg Utilization = AVERAGE(Utilization_Metrics[Utilization_Rate])

Profit Margin = DIVIDE([Total Profit], [Total Revenue], 0)

ROI = DIVIDE([Total Profit], SUM(Financial_Performance[Capital_Investment_USD]), 0)
```

---

## 📊 Dashboards

---

### 🧩 Portfolio Overview

![Portfolio Overview](./screenshots/Portfolio_Overview.png)

#### Insights:

* Displays total revenue, cost, profit, and asset count
* Highlights revenue distribution by asset type and region
* Shows geographic concentration of infrastructure assets

---

### 🔍 Asset Performance Analysis

![Asset Performance](./screenshots/Asset_Performance.png)

#### Insights:

* Identifies top-performing assets by revenue and profit
* Highlights cost vs revenue relationships through scatter analysis
* Provides detailed asset-level performance evaluation

#### Conditional Formatting Logic:

* Profit Margin above **35%** → High Performance (Green)
* Average Utilization above **79%** → Efficient Asset (Green)
* Total Profit above **$250 Million** → Strong Performer (Green)
* Total Profit below **$250 Million** → Underperformance Risk (Red)

---

### 💰 Investment Strategy & Capital Allocation

![Investment Strategy](./screenshots/Investment_Strategy.png)

#### Insights:

* Evaluates capital investment against profitability
* Identifies assets suitable for expansion or optimization
* Supports strategic investment decision-making

#### Strategic Indicators:

* High ROI + High Utilization → Expansion Opportunity
* Moderate ROI → Maintain Position
* Low ROI → Re-evaluate Investment

---

## 🧠 Key Insights

* High capital investment does not always guarantee high returns
* Mid-sized assets often deliver strong efficiency and profitability
* Regional performance varies significantly across the portfolio
* Underutilized assets present optimization opportunities

---

## 🚀 Strategic Value

This project demonstrates how data analytics supports:

* Infrastructure investment strategy
* Capital allocation decisions
* Portfolio performance optimization
* Risk identification and mitigation

---

## 🛠️ Tools Used

* Microsoft Excel
* Microsoft Power BI
* DAX (Data Analysis Expressions)

---

## 🔗 Connect With Me

**GitHub:** https://github.com/BoiketloTLorekang
**LinkedIn:** https://www.linkedin.com/in/boiketlo-lorekang-931337241

---

## 📌 Conclusion

This project reflects a real-world infrastructure investment analysis approach, combining financial performance metrics with strategic decision-making frameworks.

It demonstrates the ability to translate raw data into actionable insights for long-term value creation.
