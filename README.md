
# 🛒 E-Commerce Sales Analysis  
**Tools:** Python, Pandas, Matplotlib, Power BI

**Focus:** Sales trends, category analysis, customer delivery preferences

## 🎯 Objective
Analyze e-commerce sales data (Amazon India) to identify top-selling categories, monthly trends, and delivery preferences.

## 🧩 Project Structure
```text
ecommerce-sales-analysis/
├── data/
├── notebooks/
│   ├── Data_Cleaning.ipynb
│   └── EDA_Visualization_and_Insight.ipynb
├── dashboard/
│   ├── Total sales.png
│   ├── Proportion.png
│   └── Most ordered.png
├── requirements.txt
├── LICENSE
├── .gitignore
└── README.md
```
📊 Dashboard Preview

<img width="579" height="326" alt="Most ordered" src="https://github.com/user-attachments/assets/af04fe88-9d71-43d6-ada5-41578936926b" />
<img width="461" height="296" alt="Proportion" src="https://github.com/user-attachments/assets/525ff30a-3609-4e17-b7ee-f0bb2023dc28" />
<img width="555" height="329" alt="Total sales" src="https://github.com/user-attachments/assets/0d01401f-b29b-46c3-9f90-835aaa107da7" />

🔍 Key Insights

-Short-term decline in sales from April to June.

-68.71% of customers choose Expedited shipping.

-"Set" category represents ~40% of orders.

-Kept 7,795 missing Amount rows unimputed and used is_valid_sale to filter valid sales without distorting AOV.

💡 Recommendations

1.Run short-term promotions to recover sales momentum.

2.Maintain/optimize Expedited shipping and consider incentives.

3.Focus marketing & inventory management on the "Set" and "Kurta" categories.


