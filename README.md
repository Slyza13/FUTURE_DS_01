# FUTURE_DS_01 – Online Retail Sales Analysis

## 📌 Project Overview
This project analyzes sales data from a UK-based online retailer (December 2010 – December 2011) to uncover business insights and provide data-driven recommendations.  
The work includes data cleaning, exploratory analysis, customer segmentation (RFM), cohort retention, market basket analysis, and an interactive Power BI dashboard.

**Total revenue analyzed:** £8.5 million  
**Total orders:** 14,536  
**Unique customers:** 4,372  

---

## 🛠️ Tools Used
- **Python (Pandas, Matplotlib, Seaborn)** – Data cleaning, analysis, RFM, cohort, association rules  
- **Power BI Desktop** – Interactive dashboard  
- **Git & GitHub** – Version control and submission  

---

## 📁 Repository Contents
| File | Description |
|------|-------------|
| `cleaned_retail_data.csv` | Cleaned transaction data (after removing cancellations & negative values) |
| `customer_segments.csv` | RFM segmentation (Recency, Frequency, Monetary scores + segment names) |
| `cohort_retention.csv` | Monthly cohort retention matrix |
| `association_rules.csv` | Product affinity rules (lift, confidence, support) |
| `Retail_Dashboard.pbix` | Power BI dashboard file |
| `dashboard_overview.png` | Screenshot – Overview page (KPIs, revenue trend, country map) |
| `dashboard_products.png` | Screenshot – Top products & time analysis |
| `dashboard_customers.png` | Screenshot – Customer segments & geography |
| `dashboard_cohort.png` | Screenshot – Cohort retention heatmap |
| `Data_Clean.ipynb` | Jupyter notebook with full Python analysis |
| `README.md` | This file |

---

## 📊 Key Insights

### Revenue & Trends
- **Monthly peak:** November 2011 (£1.03M) – driven by Christmas shopping.
- **Weekday pattern:** Tuesday, Wednesday, Thursday each contribute ~15% of weekly revenue; Sunday is lowest.
- **Hourly pattern:** Best sales hours are **10:00 – 14:00**, with the highest at 12:00–13:00.

### Products
- **Top product:** `WHITE HANGING HEART T-LIGHT HOLDER` (£106K)
- **Top 5 products** generate ~15% of total revenue.
- Many top sellers are **heart‑themed decorations** and **retro‑spot bags**.

### Geography
- **United Kingdom** dominates: 82% of total revenue.
- Other significant markets: Netherlands (3.0%), Ireland (2.8%), Germany (2.4%), France (2.1%).

### Customer Segmentation (RFM)
- **Champions (top 10% of customers)** account for ~40% of revenue.
- **At‑risk customers** (high past spend but no recent purchase) represent a large reactivation opportunity.
- **New customers** need nurturing to increase frequency.

### Cohort Retention
- Retention drops sharply after **month 2** – customers who buy again within the first two months are more likely to become loyal.

### Market Basket (Product Affinity)
- Example rule: `{WHITE HANGING HEART T-LIGHT HOLDER}` → `{CREAM CUPID HEARTS COAT HANGER}` with **lift > 5**.
- These pairs can be used for cross‑selling and bundled offers.

---

## 💡 Actionable Recommendations

1. **Inventory & Marketing** – Prioritise top 10 products from October to December. Bundle heart decorations with red retro bags.
2. **International Expansion** – Run targeted ads in Netherlands, Germany, and France. Offer free shipping thresholds (£50+).
3. **Sales Timing** – Schedule email campaigns and flash sales on **Tuesday–Thursday, 10:00–14:00**.
4. **Customer Retention** – Launch a loyalty programme for Champions. Send “we miss you” coupons to At‑risk customers.
5. **Product Affinity** – Use association rules to create cross‑sell bundles (e.g., “Heart Gift Set”).

---

## 🖥️ How to View the Dashboard

1. **Download Power BI Desktop** (free) from [Microsoft](https://powerbi.microsoft.com/desktop/).
2. Clone this repository or download the `Retail_Dashboard.pbix` file.
3. Open the file in Power BI Desktop.
4. Use the slicers to filter by **date range** and **country**.
5. Explore the pages:
   - **Overview** – KPIs, monthly revenue, country map.
   - **Products & Time** – Top products, weekday/hour revenue.
   - **Customers & Geo** – RFM segments, top countries.
   - **Cohort Retention** – Monthly retention heatmap.
   - **Market Basket** - Sum of lift
---

## 📫 Author & Acknowledgments

**Author:** Sifiso Sibiya
**Role:** Data Science Intern – Future Interns  
**Email:** sifisoslyza@gmail.com 
**LinkedIn:** www.linkedin.com/in/sifiso-sibiya-8b2756334

**Dataset:** [Online Retail Dataset](https://www.kaggle.com/datasets/ulrikthygepedersen/online-retail-dataset) (UCI / Kaggle)

**Task:** Data Science & Analytics – Task 1 (Future Interns)

---

## 🚀 Submission Status
- GitHub repository: `FUTURE_DS_01`
- All files uploaded ✅
- Power BI dashboard ✅
- LinkedIn post shared (offer letter + project update) ✅

---

*Last updated: April 2026*
