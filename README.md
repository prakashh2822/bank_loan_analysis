# Bank loan Analysis

_The Bank Loan Analysis is designed to monitor and evaluate the bank’s lending activities by tracking key loan metrics and their changes over time. It provides insights into loan approvals, rejections, and defaults, helping assess the overall health of the loan portfolio. By identifying trends and patterns, the report enables data-driven decision-making and supports the development of effective lending strategies._

---

## Table of contents

- <a href = "#overview>">Overview</a>
- <a href = "#requirements>">requirements</a>
- <a href = "#dataset>">Dataset</a>
- <a href = "#tools-technologies>">Tools & technologies</a>
- <a href = "# project-structure>">Project Structure</a>
- <a href = "#data-cleaning-preparation>">Data cleaning &preparation</a>
- <a href = "#exploratory-data-analysis-eda>">Exploratory data analysis (EDA)</a>
- <a href = "#dashboard">Dashboard</a>
- <a href = "#how-to-run-this-project>">How to run this Project</a>
- <a href = "#author-contact>">Author contact</a>

---

<h2><a class="anchor" id= "overview"></a>Overview </h2>

This project focuses on analyzing bank loan data to identify key trends, patterns, and insights.  
The analysis has been carried out using **SQL** for database queries, **Python** for data exploration & statistical analysis, and **Power BI** for interactive dashboards and visualization.

---

<h2><a class="anchor" id= "requirements"></a>requirements </h2>

The project requires developing a comprehensive Bank Loan Report with KPIs to track lending performance and portfolio health.

- Key metrics include total applications, funded amounts, received amounts, average interest rates, and average DTI, with Month-to-Date (MTD) and Month-over-Month (MoM) comparisons.

- The report must distinguish between Good Loans (Fully Paid & Current) and Bad Loans (Charged Off) for clearer portfolio evaluation.

- KPIs for each category include application counts, percentages, funded amounts, and amounts received.

---

<h2><a class="anchor" id= "dataset"></a>Dataset </h2>

- **data/Financial_Loan.csv** → Contains detailed information about loan applications, including borrower demographics, loan amount, interest rate, loan status, funded amount, amount received, and other financial indicators.

---

<h2><a class="anchor" id= "tools-technologies"></a>Tools & Technologies </h2>

- SQL (common table expressions, joins,filtering)
- Python( pandas,numpy,matplotlib,seaborn,sqlite3)
- Power BI ( interactive visuals)
- github

---

<h2><a class="anchor" id= "project-structure"></a>Project Structure </h2>

```text
C:.
│   .gitignore
│   bank loan report query.docx
│   bank loan report.docx
│   Problem Statement.docx
│   README.md
│
├───dashboard
│       bankloan.pbix

│
├───images
│       details.png
│       overview.png
│       summary.png
│
└───notebook
        bank_loan_analysis.ipynb
```

---

<h2><a class="anchor" id= "data-cleaning-preparation"></a>Data-cleaning-preparation</h2>

- the data is very much clean from the raw source itself
- changing data types for some columns is needed

---

<h2><a class="anchor" id= "exploratory-data-analysis-eda"></a>Exploratory data analysis (EDA)</h2>

### 1. Monthly Trends

- Total funded amount peaks in **December (53.98M)** and is lowest in **February (24.65M)**.
- Total amount received and loan applications also peak in December, with gradual growth throughout the year.

### 2. Regional Analysis

- **California (CA)** has the highest funded amount (**78.48M**).
- **Maine (ME)** has the lowest funded amount (**0.009M**).

### 3. Loan Term Analysis

- **36-month loans** contribute the majority of funding (**62.7% / 273M**).
- **60-month loans** account for **37.3% (162.7M)**, indicating preference for shorter-term loans.

### 4. Employee Length Analysis

- Employees with **10+ years** receive the highest loans (**116.1M**).
- Employees below 10 years show no clear trend in funded amounts.

### 5. Loan Purpose & Home Ownership

- Most funding goes to **Debt Consolidation (232.46M)**; least to **Renewable Energy (0.846M)**.
- Loans are mainly funded to **mortgage holders (219.32M)**; lowest for borrowers who own homes outright (**29.59M**).

---

<h2><a class="anchor" id= "dashboard"></a>Dashboard</h2>

- power bi dashboard show
  - Summary of bank loan report
  - Overview of bank loan report
  - Details of bank loan report

![player stats ](images/overview.png)

---

<h2><a class="anchor" id= "how-to-run-this-project"></a>How to run this Project</h2>

1. clone the repository

```bash
git clone = https://github.com/prakashh2822/bank_loan_analysis.git
```

2. open query doc for sql queries

```bash
- bank_loan_report_query.docx
```

5. open notebook for EDA:

```bash
 - notebook/bank_loan_analysis.ipynb
```

6. open the dashboard:

```bash
 - dashboard/bankloan.pbix
```

---

<h2><a class="anchor" id= "author-contact"></a>Author contact</h2

**Vallepu Omprakash**

Data Analyst

email = vallepuomprakash@gmail.com

![linkedin](https://www.linkedin.com/in/vallepu-omprakash-b64aab2bb/)
