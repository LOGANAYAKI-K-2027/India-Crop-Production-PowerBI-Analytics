🌾 India Crop Production & Yield Analytics (Power BI)

Author: Loganayaki K | Agriculture Graduate & Aspiring Data Analyst
Tools Used: Power BI Desktop, Power Query (ETL), DAX, Custom JSON Theming

📌 Project Overview

An end-to-end, 7-page interactive Business Intelligence solution analyzing 240,000+ historical agricultural records across Indian states, districts, and cropping seasons (1997–2015). Designed to help AgriTech leaders and policymakers track crop output, cultivated land efficiency, and regional yield benchmarks.

🧮 Key DAX Measures Engineered

dax
Total Production = SUM(crop_production[Production])

Total Area = SUM(crop_production[Area])

Average Yield = DIVIDE([Total Production], [Total Area], 0)

Target Yield = 55
Use code with caution.

📊 Dashboard Architecture (7 Interactive Pages)

1. Executive KPIs: Snipped KPI cards, seasonal multi-row summary, national yield benchmark gauge (47.87 T/Ha), and trend-to-target KPI tracking.
2. State & Crop Comparison: Top 10 producing states, seasonal crop breakdowns, 100% crop share comparisons, and 1997–2015 rank-shift ribbon analysis.
3. Historical Trends: Multi-season production trajectories, cultivated area growth, and dual-axis Production vs. Yield combo analysis.
4. Share & Breakdown: Land allocation donut chart, conditional green gradient state treemap, seasonal waterfall build-up, and AI Decomposition Tree for root-cause exploration.
5. Yield Correlations: Crop area-vs-production scatter plot (filtering out coconut outliers) and time-animated state yield bubble chart.
6. Regional Hotspots: District-level geospatial bubble map paired with an expandable State & District seasonal heatmap matrix.
7. District Summary: State intensity choropleth map alongside a Top 15 agricultural districts performance table.

💡 Key Agricultural Insights Discovered

• Outlier Impact on Raw Tonnage: Coconut production (recorded in nuts rather than metric tonnes) heavily skews aggregate yield metrics; isolating staple crops like Sugarcane, Rice, and Wheat reveals true cultivated land vs. output efficiency.
• Regional Benchmarking: Using custom visual interaction locks, regional states such as Tamil Nadu (126.6 T/Ha) can be dynamically compared directly against the fixed All-India national average (47.87 T/Ha).
• Seasonal Dominance: Kharif and Whole Year crops drive the vast majority of aggregate tonnage, while Rabi provides crucial seasonal stability across northern states.

📂 Repository Files

• INDIA_CROP_PRODUCTION_DASHBOARD.pbix — Complete 7-page interactive Power BI Desktop report file.
• INDIA_CROP_PRODUCTION_DASHBOARD.pdf — Watermarked 7-page visual export of the dashboard.
• AgriTech_Green_Theme.json — Custom Power BI theme file engineered for cohesive visual branding.
