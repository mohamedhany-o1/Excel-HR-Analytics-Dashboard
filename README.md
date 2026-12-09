# 📊 HR Analytics Dashboard | Excel

An interactive Excel dashboard that analyzes employee data and turns it into clear, actionable workforce insights.

<img width="2878" height="1200" alt="Screenshot 2026-12-09 165702" src="https://github.com/user-attachments/assets/8c9584ad-9821-4a56-a304-d91f307722e7" />
<img width="2840" height="1154" alt="Screenshot 2026-12-09 165750" src="https://github.com/user-attachments/assets/b366be19-d3af-4d08-96dc-50b1ac1e8979" />
<img width="2844" height="1216" alt="Screenshot 2026-12-09 165815" src="https://github.com/user-attachments/assets/2408bbfe-150d-4852-9d6c-b2595e7e3aad" />


## 🎯 Objective
Give HR and management a single view of the workforce: headcount, attrition, overtime, satisfaction and income trends, so they can spot retention risks quickly.

## 📁 Dataset
- **Source:** `HR_Analytics.csv`
- **Records:** 1,480 employees
- **Key fields:** Department, Job Role, Job Level, Age Group, Monthly Income, Salary Slab, Overtime, Satisfaction Score, Attrition

## 🛠️ Tools & Techniques
- **Power Query:** cleaning and transforming raw data (fixing data types, removing duplicates and nulls, standardizing text)
- **Pivot Tables:** summarizing data by department, job role, age group and job level
- **Calculated Measures:** 7 measures including Total Employees, Attrition Rate, Overtime Rate, Satisfaction Score and Average Monthly Income
- **Slicers:** interactive filtering by Salary Slab and Department across all charts
- **Charts & KPIs:** 3 dashboard pages (Overview, Department, Employee) with a clean, branded layout

## 📌 Key KPIs
| KPI | Value |
|---|---|
| Total Employees | 1,480 |
| Attrition Rate | 16% |
| Overtime Rate | 28% |
| Satisfaction Score | 2.73 |
| Avg Monthly Income | 6,505 |

## 🔍 Key Insights
- **Sales Representatives have the highest attrition at 39%**, more than double the company average of 16%. Laboratory Technicians (24%) and Human Resources (23%) follow.
- **Senior roles are the most stable:** Research Directors (3%) and Managers (5%) have the lowest attrition.
- **R&D is the largest department** with 967 employees (65%), followed by Sales (450) and HR (63).
- **73% of employees are aged 26-45**, and 73% sit at Job Levels 1-2, so the workforce is mostly early-to-mid career.
- **Satisfaction is similar across departments** (2.72 to 2.77), so retention risk is concentrated in specific roles rather than whole departments.

## 📂 Repository Structure
```
├── DashBoard.xlsm        # Interactive dashboard (macro-enabled)
├── HR_Analytics.csv      # Raw dataset
└── README.md
```

## 🚀 How to Use
1. Download `DashBoard.xlsm`.
2. Open it in Microsoft Excel and click **Enable Content / Enable Macros**.
3. Use the slicers and the navigation buttons (Overview, Department, Employee) to explore.

## 👤 Author
**Mohamed Hany** | Data Analyst
[LinkedIn](https://linkedin.com/in/mohamed-hany-203a86381) · [GitHub](https://github.com/mohamedhany-o1)
