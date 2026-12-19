@'
# 📦 Multi-SKU Demand Planning & Inventory Optimization

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

An FMCG supply chain analytics project integrating demand forecasting, inventory optimization, procurement analysis and Sales & Operations Planning (S&OP) using Microsoft Excel and Power BI.

## 📊 Dashboard Overview

![Power BI Dashboard](fmcg-supply-chain-analytics/Sreenshots/1.png)

## 📌 Project Overview

The project explores how demand variability, inventory availability and procurement decisions influence supply chain performance across multiple products and geographical regions.

| Attribute | Details |
|---|---|
| Industry | FMCG |
| Products | 15 SKUs |
| Regions | North, South, West |
| Warehouses | Delhi, Mumbai, Bangalore |
| Historical Demand | 24 Months |
| Forecast Horizon | 6 Months |
| Tools | Microsoft Excel, Power BI |

## 🎯 Business Objectives

- Forecast product demand across multiple regions.
- Evaluate inventory requirements and replenishment thresholds.
- Analyse procurement expenditure and ordering volume.
- Identify products facing potential supply shortages.
- Measure demand amplification across the supply chain.
- Support inventory planning through interactive dashboards.

## 📈 Key Performance Indicators

| KPI | Result |
|---|---:|
| Six-Month Forecast Demand | 1.40M Units |
| Total Closing Inventory | 196,500 Units |
| Average Days of Cover | 28.36 Days |
| SKUs in Shortage | 5 |
| SKUs in Surplus | 10 |
| Overall Monthly Shortage | 10.02% |
| Projected Monthly Shortage | 23,385 Units |

These results represent the published simulation.

## 🔍 Analytical Modules

### 1. Demand Forecasting

Demand forecasting was performed across multiple products and regions to support inventory and procurement planning.

#### Techniques

- Moving Average
- Exponential Smoothing
- Mean Absolute Percentage Error (MAPE)
- Product-level demand forecasting
- Regional demand analysis
- Six-month demand projections

![Demand Forecasting](fmcg-supply-chain-analytics/Sreenshots/2.Forecst.png)

![Forecast Analysis](fmcg-supply-chain-analytics/Sreenshots/2.1%20Forecst.png)

### 2. Inventory Optimization

Inventory planning incorporates operations research techniques to evaluate ordering quantities, safety stock requirements and replenishment decisions.

| Metric | Purpose |
|---|---|
| Economic Order Quantity | Balance ordering and holding costs |
| Safety Stock | Protect against demand uncertainty |
| Reorder Point | Identify replenishment requirements |
| Days of Cover | Measure inventory availability |
| Stock Status | Identify inventory risks |

#### Economic Order Quantity

$$EOQ = \sqrt{\frac{2DS}{H}}$$

#### Reorder Point

$$ROP = (d \times LT) + SS$$

#### Days of Cover

$$DOC = \frac{Available\ Inventory}{Average\ Daily\ Demand}$$

![Product Planning](fmcg-supply-chain-analytics/Sreenshots/Product.png)

![Inventory Analysis](fmcg-supply-chain-analytics/Sreenshots/Inventory.png)

### 3. Procurement Analysis

The Power BI dashboard provides visibility into monthly procurement activity through expenditure and ordering volume analysis.

#### Key Metrics

- Monthly Procurement Spend
- Monthly Order Volume
- Purchase Order Value
- Quantity Ordered
- Regional Demand Distribution

The combined analysis helps evaluate the relationship between procurement expenditure and purchasing volume.

### 4. Bullwhip Effect Analysis

The bullwhip effect is evaluated by comparing the coefficient of variation of orders with the coefficient of variation of demand.

$$CV = \frac{\sigma}{\mu}$$

$$Bullwhip\ Ratio = \frac{CV_{Orders}}{CV_{Demand}}$$

| Ratio | Interpretation |
|---|---|
| Less than 1 | Dampened variability |
| Equal to 1 | Equal relative variability |
| Greater than 1 | Demand amplification |

The dashboard shows lower relative ordering variability than demand variability across the displayed SKUs.

![Bullwhip Analysis](fmcg-supply-chain-analytics/Sreenshots/Bullwhip.png)

### 5. Sales & Operations Planning (S&OP)

The S&OP analysis integrates available inventory, incoming purchase orders and forecast demand to identify product-level supply shortages.

#### Calculations

- Total Supply = Current Stock + Incoming Purchase Orders
- Monthly Forecast = Six-Month Forecast / 6
- Monthly Supply Gap = Total Supply - Monthly Forecast
- Monthly Shortage = Maximum of zero and the negative supply gap

![S&OP Analysis](fmcg-supply-chain-analytics/Sreenshots/S%26OP.png)

## 🚨 Key Business Findings

Five products were identified as having projected monthly supply shortages.

| SKU | Product | Shortage Units | Shortage % |
|---|---|---:|---:|
| SKU006 | Lifebuoy 125g | 10,880 | 29.63% |
| SKU003 | Vim Bar 200g | 5,961 | 18.88% |
| SKU004 | Vim Liquid 500ml | 3,403 | 32.95% |
| SKU013 | Pepsodent 150g | 1,891 | 14.29% |
| SKU014 | Close Up 80g | 1,250 | 9.68% |

### Business Insights

- Five out of fifteen products face projected monthly supply shortages.
- The overall demand-weighted monthly shortage is 10.02%.
- Lifebuoy 125g records the largest shortage in absolute units.
- Vim Liquid 500ml records the highest proportional shortage.
- Lifebuoy 125g and Vim Bar 200g together account for approximately 72% of projected shortage units.
- Aggregate inventory availability can conceal individual product shortages.

## 💡 Business Recommendations

- Prioritize replenishment for products contributing the largest shortage quantities.
- Review incoming purchase orders against forecast demand.
- Monitor inventory coverage across warehouses.
- Evaluate safety stock requirements periodically.
- Track procurement expenditure alongside purchasing volume.
- Review forecast performance as additional demand observations become available.

## 🖥️ Power BI Dashboard Features

| Visualization | Business Purpose |
|---|---|
| Six-Month Demand Forecast by Product | Identify high-demand products |
| Regional Demand Distribution | Compare geographical demand |
| Monthly Procurement Spend & Volume | Monitor purchasing activity |
| Inventory Coverage by Product | Evaluate inventory availability |
| Demand Amplification by SKU | Assess ordering variability |
| Monthly Supply Shortfall by SKU | Identify replenishment priorities |

Interactive product and region filters support detailed analysis.

## 🛠️ Tools & Techniques

### Microsoft Excel

- SUMIFS
- AVERAGEIFS
- VLOOKUP
- Pivot Tables
- Array Formulas
- Statistical Analysis
- Demand Forecasting
- Inventory Calculations

### Microsoft Power BI

- Data Modelling
- DAX Measures
- Interactive Dashboards
- KPI Cards
- Data Visualization
- Interactive Slicers

### Supply Chain Concepts

- Demand Planning
- Inventory Optimization
- Procurement Analytics
- Economic Order Quantity
- Safety Stock
- Reorder Point
- Inventory Coverage
- Bullwhip Effect
- Sales & Operations Planning

## 📂 Repository Files

| File | Description |
|---|---|
| [Excel Model](fmcg-supply-chain-analytics/excel/FMCG_Supply_Chain.xlsx) | Demand forecasting and inventory planning model |
| [Power BI Dashboard](fmcg-supply-chain-analytics/powerbi/fMCG.pbix) | Interactive supply chain analytics dashboard |
| [Screenshots](fmcg-supply-chain-analytics/Sreenshots/) | Dashboard and analytical previews |


## 📋 Assumptions & Limitations

- The project represents a simulated FMCG supply chain environment.
- Monthly forecast demand is derived from the six-month forecast.
- Incoming purchase orders are assumed to arrive within the monthly planning period.
- Monthly inventory balances may conceal shortages occurring before scheduled deliveries.
- Reported results represent simulated planning outcomes.

## 👤 Author

**Rishi Chandran**

B.Tech Industrial Engineering  
College of Engineering Trivandrum (CET)

[LinkedIn](https://www.linkedin.com/in/rishi-chandran-525970262/) | [GitHub](https://github.com/rishichandran1417)

---

Supply Chain Analytics • Demand Forecasting • Inventory Optimization • Procurement • Power BI • Excel • FMCG • S&OP • Operations Research
'@ | Set-Content -Path README.md -Encoding UTF8
