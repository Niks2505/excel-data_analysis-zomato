## Zomato Sales Analysis Dashboard 2025 🍕🚀
## ​📌 Project Overview
​This project features a fully dynamic and interactive Excel dashboard designed to analyze real-world data from the Zomato food delivery platform. The primary objective is to bridge the gap between raw transactional data and strategic decision-making, allowing stakeholders to evaluate pan-India performance at a glance while providing the ability to slice data for granular insights.
​The dataset consists of approximately 197,000 rows, capturing essential data points including order dates, city-level logistics, restaurant metadata, dish categories, pricing, and customer feedback.
## ​🎯 Business Requirement Document (BRD) & KPIs
​The dashboard was engineered to track five critical Key Performance Indicators (KPIs) essential for monitoring platform health and growth:
*  **​Total Sales:** Total revenue generated (₹) across all regions.
*  **​Average Rating:** A benchmark for customer satisfaction and service quality.
*  **​Average Order Value (AOV):** Revenue generated per transaction, used to assess upselling success and profitability.
*  **​Rating Count:** Total volume of customer feedback, indicating engagement levels.
*  **​Total Orders:** The absolute volume of processed transactions.
## ​📊 Dashboard Visualizations & Insights 
​To provide a 360-degree view of Zomato’s performance, the dashboard includes:
*  **​Temporal Sales Trends:** Line and bar charts tracking revenue across Monthly, Weekly, and Daily scales.
*  **​Insight:** Data reveals a significant spike in order volume during weekends and late-night hours. Non-Veg orders often command a higher AOV despite Veg orders having higher frequency.
*  **​Category Breakdown (Veg vs. Non-Veg):** A donut chart visualizing the dietary preferences of the Zomato user base.
*  **​Geographical Performance:** A dynamic map chart highlighting top-performing states (e.g., Maharashtra, Karnataka, Delhi NCR).
*  **Top 5 Cities by Revenue:** A horizontal bar chart identifying high-growth metropolitan hubs.
*  **Quarterly Performance Summary:** A dynamic grid for a high-level "Executive View" of quarterly growth (Q1 vs. Q2 vs. Q3).
## ​🛠️ Advanced Excel Techniques Utilized
​This project moves beyond simple charts, employing professional-grade data engineering within Excel:
​Logic-Based Data Categorization: Used nested IF, OR, SEARCH, and ISNUMBER formulas to scan thousands of dish names and automatically categorize them into "Veg" or "Non-Veg."
**​Time Intelligence Modeling:** Extracted Days, Week Numbers, and Months using TEXT and WEEKNUM functions.
​Custom Quarter Logic: Developed a custom formula using INT and MONTH to map order dates into a standard fiscal quarterly format.
​Advanced Pivot Architecture: Utilized multiple Pivot Tables connected via Report Connections to ensure seamless filtering.
**​UI/UX & Interactive Design:  Slicers:** Integrated interactive filters for Month, City, and Restaurant Category.
​Custom Formatting: Implemented custom number formats (₹, M, K) for a clean, professional look.
​Navigation System: Built a custom navigation bar using hyperlinked shapes for an "app-like" user experience between the Data, Analysis, and Dashboard sheets.
