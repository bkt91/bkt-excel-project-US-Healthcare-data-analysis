# 🏥 Healthcare Data Analysis

> Analyzing the impact of demographics and admission types on healthcare costs and outcomes.


## 📌 Project Overview

This project analyzes **10,000 patient admission records** (Oct 2018 – Oct 2023) to answer three questions:

1. Which medical conditions affect which patient groups (age, gender, blood group)?
2. What drives billing amounts, and how can patients reduce their costs?
3. How can hospitals manage beds and staff more efficiently?

The analysis was done in **Excel** using PivotTables and PivotCharts, and the findings are presented in a **15-slide PowerPoint deck**.

---

## 📂 Repository Contents

| File | Description |
|---|---|
| `Hospital_data_analysis.xlsx` | Raw data plus PivotTable/PivotChart analysis sheets |
| `Healthcare_Data_Analysis.pptx` | Presentation with insights and recommendations |
| `README.md` | Project documentation |

---

## 🗃️ Dataset

**Records:** 10,000 admissions · **Columns:** 18

| Column | Description |
|---|---|
| Name, Age, Age groups, Gender, Blood Type | Patient demographics |
| Medical Condition | Arthritis, Asthma, Cancer, Diabetes, Hypertension, Obesity |
| Date of Admission, Discharge Date, Hospitalization Days | Stay details |
| Doctor, Hospital, Room Number, Room Type | Care and facility details |
| Insurance Provider | Aetna, Blue Cross, Cigna, Medicare, UnitedHealthcare |
| Billing Amount | Cost of admission |
| Admission Type | Elective, Emergency, Urgent |
| Medication, Test Results | Treatment and outcome |

**Workbook sheets:** `Healthcare_Data` (raw data), `medical condition age wise`, `avg billing amount`, `hospitalization days`, `medical condition wise hospital`

---

## 🔍 Analysis Sections

### 1. Patient Demographics
- Medical condition distribution
- Condition by age group, gender and blood group
- Hospitalization days by condition

### 2. Patient Price Optimization
- Average billing amount per medical condition
- Billing by admission type
- Billing by insurance provider and medication

### 3. Hospital Resource Management
- Hospitalization days by admission type
- Month-wise hospitalization cases
- Hospitalization by medical condition and admission type

---

## 💡 Key Insights

**Patients and conditions**
- Hypertension is the most common condition (~22% of cases) and accounts for the most hospitalization days (~23%).
- Youth (15–25) are the least affected age group across conditions; most conditions peak in the middle-aged group (40–60), while asthma is highest in adults (25–40).
- Hypertension is more common in men (~27% vs ~16% in women); obesity and diabetes are higher in women.

**Costs**
- Cancer has the highest average billing (~$39.6K), followed by diabetes (~$30K) and asthma (~$22.6K).
- Emergency admissions cost about 7% more than elective ones.
- The gap between insurers is only about 5% (Cigna and Aetna ≈ $24.1K–$24.2K vs ≈ $22.8K–$22.9K for the others).
- Billing is nearly identical across medication types.

**Hospital operations**
- Emergency (36%) and urgent (33%) admissions use most of the beds; non-elective stays average ~15.5 days vs ~10 for elective.
- About 88% of hypertension, 91% of diabetes and 86% of asthma admissions are emergency or urgent.
- Admissions surge in April, May, August and October.

---

## ✅ Recommendations

**For patients**
- Control weight and blood pressure early, since these are risk factors for costlier conditions like diabetes and cancer.
- Keep up outpatient care for asthma, diabetes and hypertension to avoid emergency admissions.
- Ask whether a generic medication is available, and compare plan premiums, deductibles and out-of-pocket limits rather than average billing.

**For hospitals**
- Run same-day discharge reviews during surges and prioritize early-day discharges to free beds.
- Move stable patients to step-down or home care.
- Set up chronic-disease clinics, medication reviews and patient education for diabetes, hypertension and asthma.
- Plan staffing ahead of the peak months.

---

## 🛠️ Tools & Techniques

- **Microsoft Excel:** data cleaning, PivotTables, PivotCharts, calculated percentages
- **Exploratory Data Analysis (EDA)**
- **Microsoft PowerPoint:** data storytelling

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open `Hospital_data_analysis.xlsx` to explore the data and pivot analysis.
3. Open `Healthcare_Data_Analysis.pptx` for the full walkthrough of insights.

---

## 👤 Author

**Balkrishna Tripathi**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/balkrishna-tripathi91)
[![GitHub](https://img.shields.io/badge/GitHub-bkt91-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/bkt91)

⭐ If you found this project useful, consider giving it a star!# bkt-excel-project-US-Healthcare-data-analysis
