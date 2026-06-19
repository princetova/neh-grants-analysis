<div align="center">

# NEH Grants Analysis

### Exploratory analysis of NEH grant awards, geographic concentration, and funding patterns using Python

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)

</div>

---

# 📖 Project Overview

This project presents a complete exploratory analysis of the NEH grants dataset.

The goal was to study how grant funding is distributed across years, states, programs, disciplines, and organization types, then identify the major concentration pattern and provide practical recommendations.

---

# 🎯 Business Problem

**Why is grant funding concentrated in a relatively small number of states, programs, disciplines, and institution types, and what can be done to broaden participation?**

---

📄 Records Analyzed: 20,154

💰 Total Award: $1.19 Billion

📅 Years Covered: 1971–1989

🗺 States/Territories: 55

📚 Programs: 76

🎓 Primary Disciplines: 118

🏛 Organization Types: 39

📈 Top 5 States Share: 43.95%

📊 Top 10 Programs Share: 58.38%

---

# 🔄 Analysis Workflow

1. Data Collection
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Funding Concentration Analysis
6. Problem Identification
7. Root Cause Analysis
8. Recommendations
9. Report Generation

---

# 📂 Dataset

This project uses the NEH grant records dataset from the 1970s–1980s. It includes:

- AppNumber
- ApplicantType
- Institution
- OrganizationType
- InstCity
- InstState
- CouncilDate
- YearAwarded
- Program
- Division
- AwardOutright
- AwardMatching
- PrimaryDiscipline
- Participants
- Disciplines

The CSV is included in the **data/** folder so the analysis is fully reproducible.

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- HTML
- Microsoft Word
- Git
- GitHub

---

# 📁 Project Structure

```text
NEH-Grants-Analysis
│
├── data
├── images
├── notebooks
├── reports
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 📓 Analysis Notebook

➡️ **[Open the Jupyter Notebook](notebooks/NEH_Grants_Analysis.ipynb)**

---

# 📊 Visualizations

## Yearly Grants and Award Trend

![Yearly Grants and Award Trend](images/yearly_grants_award.png)

## Top States by Total Award

![Top States by Total Award](images/top_states_by_award.png)

## Top Programs by Total Award

![Top Programs by Total Award](images/top_programs_by_award.png)

## Top Disciplines by Total Award

![Top Disciplines by Total Award](images/top_disciplines_by_award.png)

## Top Organization Types by Total Award

![Top Organization Types by Total Award](images/top_organization_types_by_award.png)

---

# 🔍 Key Findings

- The top 5 states account for **43.95%** of total award dollars.
- The top 10 programs account for **58.38%** of total award dollars.
- The top 10 disciplines account for **65.21%** of total award dollars.
- **NY** is the top state by award dollars.
- **State Humanities Councils General Operating Support Grants** is the top program by award dollars.
- **Interdisciplinary Studies, General** is the top discipline by award dollars.

---

# 🚨 Problem Identified

The analysis revealed that NEH grant funding is highly concentrated among a relatively small number of states, programs, disciplines, and organization types.

This concentration suggests that many eligible institutions and regions receive comparatively fewer funding opportunities, potentially limiting nationwide participation in humanities research and cultural preservation initiatives.

---

# 🔎 Root Cause Analysis

The concentration of funding appears to result from several contributing factors:

- Established institutions have greater experience preparing competitive grant applications.
- Larger organizations often possess stronger administrative and grant management capacity.
- Certain programs and disciplines have historically received greater funding priority.
- Institutions in underrepresented regions may lack sufficient grant-writing support and awareness of available funding opportunities.

These factors collectively contribute to an uneven distribution of grant awards across the country.

---

# 💡 Recommendations

- Expand outreach and technical assistance to underrepresented states and territories.
- Host regional grant-writing workshops to support smaller institutions.
- Track award concentration metrics annually.
- Encourage broader participation from community organizations and smaller applicants.
- Review program structures to improve access and geographic balance.

---

# 📄 Reports

- 📓 Jupyter Notebook
- 🌐 HTML Report
- 📄 Microsoft Word Report
- 📈 Charts and visualizations

---

# ✅ Conclusion

This project demonstrated how exploratory data analysis can be used to evaluate historical grant funding patterns within the National Endowment for the Humanities.

The findings revealed a significant concentration of funding among specific states, programs, disciplines, and organization types. By improving outreach, strengthening grant-writing support, and encouraging broader participation, NEH can help create a more balanced distribution of future funding opportunities.

The project highlights the value of data analytics in supporting evidence-based policy and funding decisions.

---

# 👨‍💻 Author

**Princetova Toby-Diala**

If you found this project useful, feel free to ⭐ the repository.
