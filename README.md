# FUTURE_DS_01 – Online Retail Sales Analysis

## 📌 Project Overview
This project analyzes sales data from a UK-based online retailer (December 2010 – December 2011) to uncover business insights and provide data-driven recommendations.  
The work includes data cleaning, exploratory analysis, customer segmentation (RFM), cohort retention, market basket analysis, and an interactive Power BI dashboard.

**Total revenue analyzed:** £10.67 million  
**Total orders:** 20,000  
**Unique customers:** 4,339  
**Average Order Value:** £534.40  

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
- **Monthly peak:** November 2011 (over £200K in that month – visible in your line chart).
- **Weekday pattern:** Tuesday, Wednesday, Thursday are the strongest days; Sunday is lowest.
- **Hourly pattern:** Best sales hours are **10:00 – 14:00**, with a peak around 12:00–13:00.

### Top Products (from your dashboard)
1. **DOTCOM POSTAGE** – highest revenue  
2. **REGENCY CAKESTAND 3 TIER**  
3. **PAPER CRAFT, LITTLE BIRDIE**  
4. **WHITE HANGING HEART T-LIGHT HOLDER**  
5. **PARTY BUNTING**  
6. **JUMBO BAG RED RETROSPOT**  
7. **MEDIUM CERAMIC TOP STORAGE JAR**  
8. **Manual**  
9. **POSTAGE**  
10. **RABBIT NIGHT LIGHT**

### Geography
- **United Kingdom** is the dominant market (largest bar in country chart).
- Other significant countries: Netherlands, EIRE (Ireland), Germany, France, Austria, Spain, Sweden, Norway.
- Your map visual confirms global reach but concentrated revenue in Europe.

### Customer Segmentation (RFM) – from your dashboard
- **Lost customers** (high past spend, no recent purchase) account for the largest revenue: **£4.43M**.
- **At Risk customers** contribute **£1.76M** – a major reactivation opportunity.
- **Champions (best customers)** generate **£1.38M**.
- **Loyal Customers** contribute **£0.25M**.
- **Potential Loyalists** and **New Customers** represent smaller but growing segments.

### Cohort Retention (from your dashboard)
- **2010 cohort** shows excellent retention: 50% still buying in month 11 (November 2011).
- **2011 cohort** (larger) has steady retention over 11 months.
- **Total retention sum** across cohorts is 31.67 – indicating many customers continue purchasing over time.

### Market Basket (Product Affinity)
- Association rules were generated; top rules have high **lift** (e.g., heart decorations with cream coat hangers).
- These pairs can be used for cross‑selling and bundled offers.

---

## 💡 Actionable Recommendations

1. **Re‑engage Lost customers** – they represent the largest revenue pool (£4.43M). Send win‑back offers (discount codes, free shipping).
2. **Nurture Champions** – launch a loyalty programme with early access and exclusive deals.
3. **Focus on top 10 products** – ensure stock availability, especially DOTCOM POSTAGE and REGENCY CAKESTAND.
4. **Expand internationally** – run targeted ads in Netherlands, Germany, and France.
5. **Optimise sales timing** – schedule email campaigns and flash sales on **Tuesday–Thursday, 10:00–14:00**.
6. **Use product affinity** – create bundled offers (e.g., “Heart Gift Set”) to increase average order value.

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
   - **Market Basket** – Association rules (lift, support, confidence).

---

## 📫 Author & Acknowledgments

**Author:** Sifiso Sibiya  
**Role:** Data Science Intern – Future Interns  
**Email:** sifisoslyza@gmail.com  
**LinkedIn:** [www.linkedin.com/in/sifiso-sibiya-8b2756334](https://www.linkedin.com/in/sifiso-sibiya-8b2756334)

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
