# Supply Chain, Logistics & Fulfillment Control Center (Power BI)

## 📌 Business Problem
Supply chain and logistics teams often lack centralized visibility across shipping transit times, carrier reliability, supplier defect rates, and warehouse inventory levels. Without integrated KPI tracking, delivery SLA misses, supplier quality issues, and SKU stockouts go undetected until they erode customer satisfaction and margins.

## 🎯 Project Objective
Build a three-page interactive Power BI Control Center to:
- Monitor overall supply chain revenue (**₹577.60K**) and operational costs (**₹5.28K**).
- Track 5-day delivery SLA performance against an **85.00%** target.
- Benchmark shipping carriers, transportation modes, and routes to eliminate transit bottlenecks.
- Evaluate supplier manufacturing lead times, defect rates, and quality inspection outcomes.
- Identify critically low-stock SKUs to prevent stockouts.

---

## 🛠️ Data Modeling, Feature Engineering & DAX
1. **Power Query Custom Columns:**
   - `Stock Status Category`: Segmented SKUs into **Critical Low** (`≤ 20` units), **Moderate** (`21–50` units), and **Healthy** (`> 50` units).
   - `Total End-to-End Lead Time`: Combined `Manufacturing lead time` + `Shipping times` to measure total fulfillment cycle duration.
2. **Core DAX Measures:**
   ```dax
   Total Revenue = SUM('Supply Chain'[Revenue generated])
   Total Operational Cost = SUM('Supply Chain'[Shipping costs]) + SUM('Supply Chain'[Manufacturing costs])
   Average Shipping Time (Days) = AVERAGE('Supply Chain'[Shipping times])
   Average Defect Rate (%) = AVERAGE('Supply Chain'[Defect rates])
   On-Time Fulfillment Rate (%) = DIVIDE(CALCULATE(COUNT('Supply Chain'[SKU]), 'Supply Chain'[Shipping times] <= 5), COUNT('Supply Chain'[SKU]), 0)
