## 📌 Project Overview
This project analyzes **employee attrition and HR metrics** for a company using Power BI.
The goal is to help the HR team understand why employees are leaving and identify
key patterns across age, salary, education, job role and years at company
to improve employee retention strategies.

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard building and data visualization |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and KPIs |
| CSV (HR_Analytics.csv) | Source dataset |

---

## 📊 Dataset Information

| Column | Description |
|---|---|
| EmpID | Unique Employee ID |
| Age | Employee age |
| AgeGroup | Age group category (18-25, 26-35, 36-45, 46-55, 55+) |
| Attrition | Whether employee left (Yes/No) |
| Department | Department of employee |
| Education | Education level (1-5) |
| EducationField | Field of education |
| Gender | Male / Female |
| JobRole | Role of the employee |
| JobSatisfaction | Satisfaction rating (1-4) |
| MonthlyIncome | Monthly salary |
| SalarySlab | Salary range category |
| YearsAtCompany | Total years at company |
| YearsInCurrentRole | Years in current role |
| OverTime | Whether employee works overtime |
| MaritalStatus | Single / Married / Divorced |
| PerformanceRating | Performance score |
| WorkLifeBalance | Work life balance rating |

**Total Records: 1,470 employees**

---

## 🔄 Project Workflow

### 1️⃣ Data Loading
- Loaded `HR_Analytics.csv` into Power BI Desktop
- Previewed data structure, columns and data types

### 2️⃣ Data Cleaning (Power Query)
- Removed duplicate rows and null values
- Corrected data types for all columns
- Standardized column names for consistency
- Removed irrelevant columns (EmployeeCount, StandardHours, Over18)
- Validated salary slab categories

### 3️⃣ DAX Measures Created
```
Attrition Count = COUNTIF(Attrition = "Yes")

Attrition Rate = (Attrition Count / Total Employees) * 100

Avg Salary = AVERAGE(MonthlyIncome)

Avg Age = AVERAGE(Age)

Avg Years = AVERAGE(YearsAtCompany)
```

### 4️⃣ Dashboard Building
Built an interactive dark-themed HR Analytics Dashboard with:
- KPI Cards for key metrics
- Charts for attrition analysis across multiple dimensions
- Satisfaction rating matrix by job role
- Gender ratio visualization

---

## 📊 Dashboard Overview

### 🔢 KPI Cards (Top Row)
| Metric | Value |
|---|---|
| Attrition Count | 237 |
| Attrition Rate | 16.12% |
| Avg Salary | 6.50K |
| Count of Employees | 1.47K |
| Avg Age | 37 |
| Avg Years at Company | 7 |

### 📈 Visuals Included

| Visual | Insight |
|---|---|
| 🍩 Attrition by Education | Life Sciences 37.55% highest attrition |
| 📊 Attrition by Salary Slab | Upto 5K salary has highest attrition (163) |
| 📊 Attrition by Age Group | 26-35 age group has highest attrition (116) |
| 📈 Attrition by Years At Company | Peak attrition at year 1 (59 employees) |
| 📊 Attrition by Job Role | Laboratory Technician highest (62) |
| 🥧 Gender Ratio | Male 63.29% vs Female 36.71% |
| 📋 Satisfaction Rating Table | Ratings by job role across 1-4 scale |
<img width="1165" height="653" alt="Screenshot 2026-05-31 120343" src="https://github.com/user-attachments/assets/34c859e7-ceee-4c23-9220-ec88eba2f50a" />


---

## 💡 Key Business Insights

- 👶 **Age Group 26-35** has the highest attrition at 116 employees — early career employees are most likely to leave
- 💰 **Low salary (Upto 5K)** drives the most attrition with 163 employees — compensation is a major factor
- 🎓 **Life Sciences graduates** account for 37.55% of attrition — highest among all education fields
- 🔬 **Laboratory Technicians** have the highest attrition by job role with 62 employees leaving
- 📅 **Year 1 at company** sees the highest attrition spike (59 employees) — onboarding and early engagement needs improvement
- 👨 **Male employees** make up 63.29% of the workforce
- ⚠️ **16.12% attrition rate** indicates a significant retention challenge for the company

---
