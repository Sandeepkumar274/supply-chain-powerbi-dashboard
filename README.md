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
   '''dax
   Total Revenue = SUM('Supply Chain'[Revenue generated])
   Total Operational Cost = SUM('Supply Chain'[Shipping costs]) + SUM('Supply Chain'[Manufacturing costs])
   Average Shipping Time (Days) = AVERAGE('Supply Chain'[Shipping times])
   Average Defect Rate (%) = AVERAGE('Supply Chain'[Defect rates])
   On-Time Fulfillment Rate (%) = DIVIDE(CALCULATE(COUNT('Supply Chain'[SKU]), 'Supply Chain'[Shipping times] <= 5), COUNT('Supply Chain'[SKU]), 0)

Dashboard Walkthrough & Screenshots
Page 1: Supply Chain Operations Summary
KPI Overview: ₹577.60K total revenue, ₹5.28K operational cost, 43.00% 5-day on-time fulfillment rate (vs. 85.00% target), 5.75 days average shipping time, and 2.28% average defect rate.

Category & Quality Breakdown: Skincare leads revenue (₹242K) over Haircare (₹174K) and Cosmetics (₹162K); 41 SKUs remain in Pending inspection and 36 Failed.

<img width="637" height="356" alt="overview" src="https://github.com/user-attachments/assets/8ca86fd7-9bcf-46f5-acb1-205b1d7b7b76" />

Page 2: Shipping, Carrier & Route Performance
Mode Trade-offs: Road is fastest (4.7 days avg.) at higher shipping cost, whereas Sea is lowest cost but slowest (7.1 days avg.). Air and Road deliver ~2.5× higher on-time fulfillment than Rail and Sea.

Carrier & Supplier Audit: Carrier B achieves the fastest transit (5.3 days) and highest volume on Route B (933 orders). Supplier 5 records the highest defect rate, while Supplier 1 maintains the lowest.

<img width="623" height="349" alt="carriers_suppliers" src="https://github.com/user-attachments/assets/b14d63ad-f2df-4c73-8f64-251d1438cccb" />

Page 3: Inventory & Warehouse Health
Stock Distribution: 47 Healthy SKUs, 26 Moderate SKUs, and 27 Critical Low SKUs (< 20 units) flagged for immediate replenishment—particularly across high-demand Skincare and Haircare lines.

<img width="635" height="359" alt="inventory" src="https://github.com/user-attachments/assets/91a173eb-017b-4512-988e-43eeddc3c7d5" />

💡 Key Operational Recommendations
Improve SLA Fulfillment: Prioritize Road/Air for time-sensitive orders and expand allocation to Carrier B on slower routes (such as Route C) after cost-reliability validation.

Strengthen Quality Control: Clear the 41 pending SKU inspections, block failed batches (36 SKUs) from dispatch, and initiate a corrective action review with Supplier 5.

Prevent Stockouts: Establish dynamic safety stock and reorder thresholds for high-velocity Skincare and Haircare SKUs currently in Critical Low inventory.

📂 Repository Files

sandeep_kumar_Supply_Chain_Dashboard.pbix — Interactive Power BI Desktop file

sandeep_kumar_Supply_Chain_Report.pdf — Detailed analytical walkthrough and findings
   
