# Multi-SKU Demand Planning & Inventory Optimization

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)
![Supply Chain](https://img.shields.io/badge/Supply_Chain-Analytics-orange?style=for-the-badge)

An FMCG supply chain analytics project integrating demand forecasting, inventory optimization, procurement analysis, bullwhip effect analysis and Sales & Operations Planning (S&OP) using Microsoft Excel and Power BI.

## Dashboard Overview

![Power BI Dashboard](fmcg-supply-chain-analytics/Sreenshots/1.png)

## Project Overview

This project simulates a multi-product FMCG supply chain operating across three regions and warehouses. It applies statistical forecasting, operations research and inventory management techniques to evaluate replenishment requirements, inventory availability and potential supply shortages.

| Parameter | Details |
|---|---|
| Industry | FMCG |
| Products | 15 SKUs |
| Regions | North, South, West |
| Warehouses | Delhi, Mumbai, Bangalore |
| Suppliers | 10 |
| Historical Demand | 24 Months |
| Historical Demand Records | 1,080 |
| Purchase Orders Analyzed | 90 |
| Forecast Horizon | January–June 2025 |
| Inventory Snapshot | 31 December 2024 |
| Target Cycle Service Level | 95% |
| Tools | Microsoft Excel, Power BI, DAX |

## Business Objectives

- Forecast six-month product demand across multiple regions.
- Determine economic order quantities and replenishment thresholds.
- Evaluate inventory availability and stock coverage.
- Analyze procurement expenditure and purchasing volume.
- Identify potential supply shortages at the SKU level.
- Evaluate demand amplification across the supply chain.
- Support inventory and procurement decisions through interactive dashboards.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Six-Month Forecast Demand | 1,400,410 units |
| Average Monthly Forecast Demand | 233,402 units |
| Total Closing Inventory | 196,500 units |
| Average Days of Cover | 28.36 days |
| SKUs in Shortage | 5 |
| SKUs in Surplus | 10 |
| Projected Monthly Shortage | 23,385 units |
| Overall Monthly Shortage | 10.02% |

All results are based on a simulated FMCG dataset and represent analytical projections.

---

## 1. Demand Forecasting

Historical demand data from January 2023 to December 2024 was analyzed across 15 products and three geographical regions to generate six-month demand projections.

### Techniques Applied

- Three-Month Moving Average
- Simple Exponential Smoothing
- Mean Absolute Percentage Error (MAPE)
- Product-Level Demand Analysis
- Regional Demand Aggregation

### Moving Average

$$
MA_t = \frac{D_{t-1}+D_{t-2}+D_{t-3}}{3}
$$

### Simple Exponential Smoothing

$$
F_{t+1} = \alpha D_t + (1-\alpha)F_t
$$

Where:

- D = Actual demand
- F = Forecast demand
- α = Smoothing constant (0.3)

### Mean Absolute Percentage Error

$$
MAPE = \frac{100}{n}\sum_{t=1}^{n}\left|\frac{A_t-F_t}{A_t}\right|
$$

The six-month forecast uses a level-based forecasting approach, assuming stable future demand without explicit trend or seasonality.

![Demand Forecasting](fmcg-supply-chain-analytics/Sreenshots/2.Forecst.png)

![Forecast Analysis](fmcg-supply-chain-analytics/Sreenshots/2.1%20Forecst.png)

---

## 2. Inventory Optimization

Inventory management techniques were applied to determine ordering quantities, safety stock requirements and replenishment thresholds at the aggregated SKU level.

| Metric | Business Application |
|---|---|
| Economic Order Quantity | Balance ordering and holding costs |
| Safety Stock | Protect against demand uncertainty |
| Reorder Point | Determine replenishment timing |
| Days of Cover | Evaluate inventory availability |
| Stock Status | Identify inventory risks |

### Economic Order Quantity (EOQ)

$$
EOQ = \sqrt{\frac{2DS}{H}}
$$

Where:

- D = Annual demand
- S = Ordering cost per order
- H = Annual holding cost per unit

### Safety Stock

Monthly demand is aggregated across all three regions before calculating demand variability.

$$
SS = Z \times \sigma_m \times \sqrt{\frac{LT}{365/12}}
$$

Where:

- Z = 1.645 for a 95% cycle service level
- σₘ = Standard deviation of aggregated monthly demand
- LT = Lead time in days

### Reorder Point (ROP)

$$
ROP = \frac{D}{365} \times LT + SS
$$

### Days of Cover

$$
DOC = \frac{Closing\ Inventory}{Annual\ Demand/365}
$$

### Sample Inventory Calculation

**SKU001 – Surf Excel 1kg**

| Parameter | Value |
|---|---:|
| Annual Demand | 145,273 units |
| Lead Time | 14 days |
| Unit Cost | ₹85 |
| Annual Holding Cost per Unit | ₹17 |
| Ordering Cost | ₹500 |
| Monthly Demand Standard Deviation | 1,696.97 |
| Economic Order Quantity | 2,924 units |
| Safety Stock | 1,894 units |
| Reorder Point | 7,467 units |
| Closing Inventory | 9,728 units |
| Days of Cover | 24.44 days |

![Product Planning](fmcg-supply-chain-analytics/Sreenshots/Product.png)

![Inventory Analysis](fmcg-supply-chain-analytics/Sreenshots/Inventory.png)

---

## 3. Procurement Analysis

Procurement transactions from July to December 2024 were analyzed to evaluate purchasing patterns, order fulfillment and supplier delivery performance.

### Key Metrics

- Monthly Procurement Spend
- Monthly Order Volume
- Purchase Order Value
- Quantity Ordered and Received
- Expected and Actual Delivery Dates
- Purchase Order Status
- Partial and Delayed Deliveries

### Purchase Order Value

$$
PO\ Value = Quantity\ Ordered \times Unit\ Cost
$$

### Purchase Order Distribution

| Status | Purchase Orders |
|---|---:|
| Delivered | 72 |
| In Transit | 10 |
| Partially Received | 7 |
| Overdue | 1 |
| **Total** | **90** |

The analysis provides visibility into procurement activity and outstanding supply commitments.

---

## 4. Bullwhip Effect Analysis

The bullwhip effect was evaluated by comparing the relative variability of procurement orders against customer demand over a common six-month period.

### Coefficient of Variation

$$
CV = \frac{\sigma}{\mu}
$$

### CV-Based Bullwhip Ratio

$$
Bullwhip\ Ratio = \frac{CV_{Orders}}{CV_{Demand}}
$$

| Ratio | Interpretation |
|---|---|
| Less than 1 | Dampened variability |
| Equal to 1 | Equal relative variability |
| Greater than 1 | Demand amplification |

### Key Finding

All 15 SKUs exhibited lower relative ordering variability than demand variability during the analyzed period, indicating a dampening effect within the simulated procurement model.

The results are exploratory due to the six-month observation period and the moving-average-based ordering policy.

![Bullwhip Analysis](fmcg-supply-chain-analytics/Sreenshots/Bullwhip.png)

---

## 5. Sales & Operations Planning (S&OP)

The S&OP analysis combines closing inventory, in-transit purchase orders and forecast demand to evaluate near-term supply availability.

### Supply Planning Calculations

| Metric | Calculation |
|---|---|
| Total Supply | Current Stock + Incoming PO |
| Monthly Forecast | Six-Month Forecast ÷ 6 |
| Monthly Supply Gap | Total Supply − Monthly Forecast |
| Shortage Units | MAX(0, −Monthly Supply Gap) |
| Shortage Percentage | Shortage Units ÷ Monthly Forecast |

### Overall Monthly Shortage

$$
Shortage\ Rate = \frac{\sum Shortage\ Units}{\sum Monthly\ Forecast}\times100
$$

### Products Facing Potential Shortages

| SKU | Product | Shortage Units | Shortage % |
|---|---|---:|---:|
| SKU006 | Lifebuoy 125g | 10,880 | 29.63% |
| SKU003 | Vim Bar 200g | 5,961 | 18.88% |
| SKU004 | Vim Liquid 500ml | 3,403 | 32.95% |
| SKU013 | Pepsodent 150g | 1,891 | 14.29% |
| SKU014 | Close Up 80g | 1,250 | 9.68% |
| **Total** | | **23,385** | **10.02%** |

The assessment identifies potential shortages against one average month of forecast demand. It assumes in-transit orders arrive within the assessment period.

![S&OP Analysis](fmcg-supply-chain-analytics/Sreenshots/S%26OP.png)

---

## Key Business Insights

- Five of the 15 SKUs face potential supply shortages.
- Approximately 10.02% of average monthly forecast demand is exposed to supply shortfalls.
- Lifebuoy 125g accounts for approximately 46.5% of total projected shortage units.
- Vim Liquid 500ml has the highest relative shortage at 32.95%.
- The inventory portfolio maintains an average coverage of 28.36 days.
- Regional demand is relatively balanced across North, South and West.
- Procurement order variability is lower than demand variability across the analyzed SKUs.

## Business Recommendations

| Finding | Recommended Action |
|---|---|
| High shortage volume for Lifebuoy | Prioritize replenishment and supplier follow-up |
| High relative shortage for Vim Liquid | Review replenishment frequency and inventory buffers |
| Supply gaps across five SKUs | Evaluate expedited procurement requirements |
| Surplus inventory across ten SKUs | Review future ordering schedules against forecast demand |
| Partial and overdue deliveries | Monitor outstanding supplier commitments |
| Demand variability | Periodically review safety stock and reorder points |

---

## Power BI Dashboard Features

- Interactive region and product filters
- Six-month demand forecast by product
- Regional demand distribution
- Monthly procurement spend and order volume
- Inventory coverage by product
- Bullwhip ratio by SKU
- Monthly supply shortfall analysis
- DAX-based shortage KPI

