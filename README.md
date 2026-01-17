# 📊 Superstore Sales Analytics Dashboard

[Dashboard Preview](https://ibb.co/m5SYbtjg)

> An interactive Excel dashboard analyzing $2.3M in sales data to uncover profitability drivers and strategic opportunities

## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Key Insights](#-key-insights)
- [Dashboard Features](#-dashboard-features)
- [Technical Details](#-technical-details)
- [Installation & Usage](#-installation--usage)
- [Project Structure](#-project-structure)
- [Skills Demonstrated](#-skills-demonstrated)
- [Business Recommendations](#-business-recommendations)
- [Contact](#-contact)

---

## 🎯 Project Overview

This project involves building a comprehensive sales analytics dashboard using Microsoft Excel to analyze 5,009 transactions totaling $2.3M in revenue. The dashboard provides actionable insights into category performance, geographic distribution, customer segmentation, and profitability drivers.

### Business Context
**Industry:** Retail  
**Dataset:** Superstore Sales (2014-2017)  
**Scope:** Sales, Profit, Customer, and Product Analysis  
**Objective:** Identify growth opportunities and cost-saving measures

### Key Metrics
| Metric | Value |
|--------|-------|
| Total Sales | $2,297,201 |
| Total Profit | $286,398 |
| Profit Margin | 12% |
| Total Orders | 5,009 |
| Total Quantity | 37,873 |

---

## 💡 Key Insights

### 🔴 Critical Finding
- **Tables Sub-Category Loss:** Identified ~$100K operating loss in Tables sub-category
- **Recommendation:** Immediate review of pricing strategy or discontinuation

### 📈 Top Performers
- **Best Category:** Technology with highest profit margins
- **Top State:** California contributing $457K (20% of total sales)
- **Leading Product:** Phones generating $330K+ in revenue
- **Best Segment:** Consumer accounting for 50% of total sales

### 🎯 Opportunities
- Geographic expansion in underperforming states
- VIP program for top 50 customers
- Technology category inventory expansion

---

## 🖥️ Dashboard Features

### Visual Components
1. **KPI Cards (5)**
   - Total Sales, Profits, Orders, Quantity, Profit Margin
   - Sparklines showing trends

2. **Category & Sub-Category Performance**
   - Clustered column chart
   - Breakdown across Furniture, Office Supplies, Technology

3. **Geographic Analysis**
   - Top 10 states by sales and profit
   - Visual comparison of state performance

4. **Customer Segmentation**
   - Sales and profit by Consumer, Corporate, Home Office
   - Clustered bar visualization

5. **Top 10 Customers**
   - High-value customer identification
   - Sales and profit contribution

### Interactive Elements
- Clean, professional design
- Consistent purple branding
- Clear labels and titles
- Executive-ready format

---

## 🛠️ Technical Details

### Tools & Technologies
- **Microsoft Excel** (Desktop Version)
- **Pivot Tables** (6 different analyses)
- **Charts & Visualizations** (4 types)
- **Advanced Formulas** (SUM, AVERAGE, DINSTINCTCOUNT calculations)
- **Data Modeling** (Relationships and calculations)

### Data Processing
```
Raw Data → Cleaning → Transformation → Analysis → Visualization
```

**Steps:**
1. **Data Import:** Loaded CSV with 5,009 records
2. **Data Cleaning:** 
   - Removed duplicates
   - Handled missing values
   - Standardized formats
3. **Data Transformation:**
   - Created calculated fields (Profit Margin, etc.)
   - Built date hierarchies
4. **Analysis:**
   - Built 6 pivot tables
   - Created cross-dimensional analysis
5. **Visualization:**
   - Designed dashboard layout
   - Created 4 chart types
   - Formatted for presentation

---

## 📥 Installation & Usage

### Prerequisites
- Microsoft Excel 2016 or later (Desktop version recommended)
- Basic understanding of Excel and Pivot Tables

### Quick Start
1. **Clone the repository**
   ```bash
   git clone https://github.com/Dannywhilz001/superstore-sales-dashboard.git
   ```

2. **Open the dashboard**
   ```
   Navigate to: /dashboard/Superstore Analysis.xlsx
   ```

3. **Explore the data**
   - View the Dashboard sheet for visualizations
   - Check Pivot_Tables sheet for underlying analysis
   - Review Cleaned_Data sheet for processed data

### File Structure
```
superstore-sales-dashboard/
├── data/
│   ├── raw/
│   │   └── superstore_raw.csv
│   └── cleaned/
│       └── superstore_cleaned.xlsx
├── dashboard/
│   └── Superstore_Dashboard.xlsx
├── screenshots/
│   ├── dashboard_full.png
│   ├── category_performance.png
│   ├── geographic_analysis.png
│   └── customer_segments.png
├── documentation/
│   ├── Analysis_Report.pdf
│   └── Data_Dictionary.md
└── README.md
```

---

## 📂 Project Structure

### Sheets in Workbook
1. **Dashboard** - Main visualization sheet
2. **Pivot_Tables** - 6 analytical pivot tables
3. **Cleaned_Data** - Processed dataset
4. **Raw_Data** - Original unmodified data
5. 
### Pivot Tables Created
| Name | Purpose |
|------|---------|
| PT_Category | Sales and profit by category |
| PT_Region | Geographic performance analysis |
| PT_Segment | Customer segment breakdown |
| PT_SubCategory | Detailed sub-category analysis |
| PT_TopStates | Top 10 state performance |
| PT_TopCustomers | Top 10 customer analysis |

---

## 🎓 Skills Demonstrated

### Data Analysis
✅ Data cleaning and preparation  
✅ Statistical analysis  
✅ Pivot table creation and manipulation  
✅ Multi-dimensional analysis  
✅ Trend identification  

### Visualization
✅ Dashboard design principles  
✅ Chart selection and formatting  
✅ Color theory and branding  
✅ Executive presentation formatting  
✅ KPI definition and display  

### Business Intelligence
✅ Metric selection and KPI development  
✅ Insight generation from data  
✅ Business recommendation formulation  
✅ Stakeholder communication  
✅ Data storytelling  

### Technical Excel
✅ Advanced formulas (SUMIFS, AVERAGEIFS, etc.)  
✅ Pivot tables and pivot charts  
✅ Conditional formatting  
✅ Data validation  
✅ Named ranges and structured references  

---

## 💼 Business Recommendations

### Immediate Actions (0-3 months)
1. **Address Tables Category Loss**
   - Review pricing and cost structure
   - Consider discontinuation or repositioning
   - Potential savings: $100K+

2. **California Strategy Replication**
   - Analyze success factors in California
   - Apply learnings to NY, TX, and other high-potential states

3. **VIP Customer Program**
   - Implement loyalty program for top 50 customers
   - Offer exclusive benefits and personalized service

### Medium-Term Initiatives (3-6 months)
4. **Technology Category Expansion**
   - Increase inventory of high-margin products (Phones, Copiers)
   - Enhance marketing for technology products

5. **Geographic Expansion**
   - Target states currently below top 10
   - Develop market-specific campaigns

### Long-Term Strategy (6-12 months)
6. **Segment-Specific Offerings**
   - Develop tailored products/services for each customer segment
   - Leverage higher Corporate average order values

7. **Data-Driven Inventory Management**
   - Implement predictive analytics for stock optimization
   - Reduce carrying costs on slow-moving items

---

## 🚀 Future Enhancements

- [ ] Add time-series forecasting
- [ ] Implement automated data refresh
- [ ] Create Power BI version for advanced interactivity
- [ ] Add customer lifetime value analysis
- [ ] Include product basket analysis
- [ ] Develop Python script for data processing

---

## 📝 Lessons Learned

1. **Data Quality First:** 30% of project time spent on cleaning paid dividends in analysis accuracy
2. **Visual Design Matters:** Clean, professional design increases stakeholder engagement
3. **Negative Insights are Valuable:** Finding the Tables loss was more impactful than finding top performers
4. **Context is King:** Understanding retail business model improved analysis quality
5. **Iteration Improves Results:** Dashboard went through 3 design iterations based on feedback

---

## 🤝 Contributing

Feedback and suggestions are welcome! Feel free to:
- Open an issue for bugs or suggestions
- Submit a pull request for improvements
- Star the repo if you find it helpful

---

## 👤 Contact

**Oladotun Olawale**  
BI Developer

[LinkedIn](http://www.linkedin.com/in/oladotun-olawale)
[GitHub](https://github.com/Dannywhilz001)
[Email](oladotunolawale29@yahoo.com)

---

## 🙏 Acknowledgments

- Dataset: Sample Superstore dataset (community resource)
- Inspiration: Real-world retail analytics challenges
- Tools: Microsoft Excel for data analysis and visualization

---

## ⭐ Show Your Support

If this project helped you learn something new, please give it a star! ⭐

---

**Last Updated:** January 2026  
**Project Duration:** 2 hours  
**Complexity:** Intermediate  

---

*This project is part of my data analytics portfolio demonstrating proficiency in Excel, business intelligence, and data visualization.*
