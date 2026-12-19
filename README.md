# Multi-SKU Demand Planning & Inventory Optimization

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge)
![Supply Chain](https://img.shields.io/badge/Supply_Chain-Analytics-orange?style=for-the-badge)

An FMCG supply chain analytics project integrating demand forecasting, inventory optimization, procurement analytics, bullwhip effect analysis and Sales & Operations Planning (S&OP) using Microsoft Excel and Power BI.

## Dashboard Overview

![Power BI Dashboard](fmcg-supply-chain-analytics/Sreenshots/1.png)

## Project Overview

This project simulates a multi-product FMCG supply chain across three geographical regions and warehouses. It applies statistical forecasting, operations research and inventory management techniques to evaluate replenishment requirements, forecast accuracy and supply-demand imbalances.

| Parameter | Details |
|---|---|
| Industry | FMCG |
| Products | 15 SKUs |
| Regions | North, South, West |
| Warehouses | Delhi, Mumbai, Bangalore |
| Suppliers | 10 |
| Historical Demand | 24 Months |
| Historical Demand Records | 1,080 |
| Forecasting Approaches Evaluated | 3 |
| Purchase Orders Analyzed | 90 |
| Forecast Horizon | January–June 2025 |
| Inventory Snapshot | 31 December 2024 |
| Target Cycle Service Level | 95% |
| Tools | Microsoft Excel, Power BI, DAX |

## Business Objectives

- Compare the accuracy of three demand forecasting approaches.
- Generate six-month demand projections across multiple products and regions.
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
| Forecasting Approaches Evaluated | 3 |
| Lowest Historical MAPE | 5.04% |
| SKUs in Shortage | 5 |
| SKUs in Surplus | 10 |
| Projected Monthly Shortage | 23,385 units |
| Overall Monthly Shortage | 10.02% |

All results are based on a simulated FMCG dataset and represent analytical projections.

---

## 1. Demand Forecasting

Historical demand data from January 2023 to December 2024 was analyzed across 15 products and three geographical regions.

Three forecasting approaches were evaluated using Mean Absolute Percentage Error (MAPE) to compare historical forecasting performance.

### Forecasting Models

| Model | Description |
|---|---|
| System Forecast | Existing forecast values provided in the simulated dataset, used as a baseline |
| Three-Month Moving Average | Forecast based on the average demand of the preceding three months |
| Simple Exponential Smoothing | Weighted forecasting technique assigning greater importance to recent demand observations |

### 1.1 System Forecast

The existing system-generated forecast was used as a benchmark to evaluate the relative performance of the statistical forecasting methods.

Forecast errors were calculated by comparing historical system forecasts against actual demand.

### 1.2 Three-Month Moving Average

$$
MA_t = \frac{D_{t-1}+D_{t-2}+D_{t-3}}{3}
$$

Where:

- D = Actual demand
- t = Forecast period
- Moving average window = 3 months

### 1.3 Simple Exponential Smoothing

$$
F_{t+1} = \alpha D_t + (1-\alpha)F_t
$$

Where:

- D = Actual demand
- F = Forecast demand
- α = Smoothing constant (0.3)

### 1.4 Forecast Accuracy Evaluation

Mean Absolute Percentage Error (MAPE) was used to evaluate forecasting performance.

$$
MAPE = \frac{100}{n}\sum_{t=1}^{n}\left|\frac{A_t-F_t}{A_t}\right|
$$

Where:

- A = Actual demand
- F = Forecast demand
- n = Number of observations

### Forecast Model Comparison

Historical forecast errors were evaluated using 540 observations from January to December 2024.

| Rank | Forecasting Approach | MAPE |
|---:|---|---:|
| 1 | System Forecast (Baseline) | 5.04% |
| 2 | Simple Exponential Smoothing | 12.82% |
| 3 | Three-Month Moving Average | 15.15% |

### Key Findings

- The system forecast recorded the lowest historical MAPE of 5.04%.
- Simple exponential smoothing outperformed the three-month moving average by 2.33 percentage points.
- Exponential smoothing was used to generate the forward demand projections.
- The existing system forecast was retained as a historical benchmark because its underlying forecasting algorithm was unavailable.
- The six-month forecast assumes stable future demand without explicit trend or seasonality.

### Six-Month Demand Forecast

| Parameter | Result |
|---|---:|
| Forecast Horizon | 6 months |
| Product-Region Combinations | 45 |
| Monthly Forecast Records | 270 |
| Total Forecast Demand | 1,400,410 units |
| Average Monthly Demand | 233,402 units |

![Demand Forecasting](fmcg-supply-chain-analytics/Sreenshots/2.Forecst.png)

![Forecast Analysis](fmcg-supply-chain-analytics/Sreenshots/2.1%20Forecst.png)

---

## 2. Inventory Optimization

Inventory management techniques were applied to determine economic ordering quantities, safety stock requirements and replenishment thresholds at the aggregated SKU level.

| Metric | Business Application |
|---|---|
| Economic Order Quantity | Balance ordering and holding costs |
| Safety Stock | Protect against demand uncertainty |
| Reorder Point | Determine replenishment timing |
| Days of Cover | Evaluate inventory availability |
| Stock Status | Identify inventory risks |

### 2.1 Economic Order Quantity (EOQ)

$$
EOQ = \sqrt{\frac{2DS}{H}}
$$

Where:

- D = Annual demand
- S = Ordering cost per order
- H = Annual holding cost per unit

### 2.2 Safety Stock

Monthly demand is aggregated across all three regions before calculating demand variability.

$$
SS = Z \times \sigma_m \times \sqrt{\frac{LT}{365/12}}
$$

Where:

- Z = 1.645 for a 95% cycle service level
- σₘ = Standard deviation of aggregated monthly demand
- LT = Lead time in days

### 2.3 Reorder Point (ROP)

$$
ROP = \frac{D}{365} \times LT + SS
$$

### 2.4 Days of Cover

$$
DOC = \frac{Closing\ Inventory}{Annual\ Demand/365}
$$

### 2.5 Inventory Balance

$$
Closing\ Stock = Opening\ Stock + Receipts - Dispatches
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

Procurement transactions from July to December 2024 were analyzed to evaluate purchasing patterns, ordering volume, supply commitments and supplier delivery performance.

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

The analysis provides visibility into procurement expenditure, delivery exceptions and outstanding supply commitments.

---

## 4. Bullwhip Effect Analysis

The bullwhip effect was evaluated by comparing the relative variability of procurement orders against customer demand over a common six-month period from July to December 2024.

### Coefficient of Variation

$$
CV = \frac{\sigma}{\mu}
$$

Where:

- σ = Standard deviation
- μ = Mean

### CV-Based Bullwhip Ratio

$$
Bullwhip\ Ratio = \frac{CV_{Orders}}{CV_{Demand}}
$$

| Ratio | Interpretation |
|---|---|
| Less than 1 | Dampened variability |
| Equal to 1 | Equal relative variability |
| Greater than 1 | Demand amplification |

### Key Findings

- All 15 SKUs exhibited lower relative ordering variability than demand variability during the analyzed period.
- The simulated moving-average-based ordering policy produced smoother procurement quantities.
- The results indicate demand dampening within the simulated purchasing model.

The findings are exploratory due to the limited six-month observation period and the simulated ordering policy.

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

- The system forecast recorded the lowest historical MAPE of 5.04% among the three evaluated forecasting approaches.
- Simple exponential smoothing achieved a 12.82% MAPE compared with 15.15% for the three-month moving average.
- Six-month forecast demand reached approximately 1.4 million units.
- Five of the 15 SKUs face potential supply shortages.
- Approximately 10.02% of average monthly forecast demand is exposed to supply shortfalls.
- Lifebuoy 125g accounts for approximately 46.5% of total projected shortage units.
- Vim Liquid 500ml has the highest relative shortage at 32.95%.
- The inventory portfolio maintains an average coverage of 28.36 days.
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
| Differences in forecasting performance | Evaluate forecasting methods at individual SKU and regional levels |
| Lower ordering variability | Monitor inventory availability alongside ordering stability |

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


---

## Technical Skills Demonstrated

### Microsoft Excel

- SUMIFS and COUNTIFS
- VLOOKUP and INDEX
- FILTER and SEQUENCE
- Dynamic array functions
- Statistical analysis
- PivotTables and slicers
- Conditional formatting
- Structured tables
- Forecast accuracy evaluation
- Inventory modeling

### Power BI

- Data visualization
- Power Query
- Data modeling
- DAX measures
- Interactive dashboards
- KPI reporting
- Slicers and filters

### Supply Chain Management

- Demand Planning
- Statistical Forecasting
- Forecast Accuracy Analysis
- Inventory Optimization
- Procurement Analytics
- Economic Order Quantity
- Safety Stock Planning
- Reorder Point Analysis
- Sales & Operations Planning
- Bullwhip Effect Analysis
- Supplier Performance Analysis

---

## Dataset and Workbook Structure

| Worksheet | Description |
|---|---|
| Product_Master | Product attributes, costs and inventory parameters |
| Demand-Pivot | Aggregated historical demand |
| Demand_Data | Historical demand, forecasting models and MAPE comparison |
| Inventory_Snapshot | Warehouse-level inventory balances |
| Supplier_Master | Supplier information and performance parameters |
| Purchase_Orders | Reference procurement dataset |
| Purchase_Orders (2) | Six-month procurement analysis |
| Bull whip | Demand and order variability analysis |
| S&OP summary | Supply-demand gap assessment |

## Model Assumptions and Limitations

- The project uses simulated FMCG data for academic and portfolio purposes.
- Historical demand covers January 2023 to December 2024.
- Forecasting approaches are evaluated using historical observations from 2024.
- The system forecast is a predefined benchmark supplied within the dataset.
- Simple exponential smoothing uses a smoothing constant of 0.3.
- The moving average uses a three-month window.
- Historical MAPE does not guarantee future forecasting accuracy.
- Annual inventory holding cost is assumed to be 20% of unit cost.
- Ordering cost is assumed to be ₹500 per order.
- The target cycle service level is 95%.
- Lead times are treated as constant for safety stock calculations.
- Monthly demand variability is scaled to lead-time demand variability under an independent demand assumption.
- EOQ calculations assume stable demand and exclude quantity discounts.
- Forecasting does not explicitly model seasonality or promotional demand.
- The S&OP model evaluates one average month of demand using an inventory snapshot.
- Unconfirmed outstanding partial deliveries and overdue orders are excluded from incoming supply.
- Business recommendations represent potential improvements and have not been implemented in a live supply chain.

---


## Author

**Rishi Chandran**

B.Tech Industrial Engineering  
College of Engineering Trivandrum

Interested in Supply Chain Analytics, Demand Planning, Procurement, Inventory Management and Operations Research.

[LinkedIn](https://www.linkedin.com/in/rishi-chandran-525970262/) | [GitHub](https://github.com/rishichandran1417)

---

*This project was developed for academic learning and portfolio demonstration. All business data and analytical findings are simulated.*