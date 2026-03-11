# 📊 Loan Default Risk Analysis Dashboard

#Dashboard Link: https://app.powerbi.com/groups/me/reports/3f529923-2505-4d2c-908a-31c117944e35/bbd49dc9c634eb0d031e?experience=power-bi
---
A **Business Intelligence project built using SQL Server and Power BI** to analyze borrower financial data and identify patterns that contribute to **loan defaults**.

This project demonstrates a **complete end-to-end data analytics workflow**:

* SQL data extraction
* Data transformation and modeling in Power BI
* Feature engineering using **DAX**
* Building a **semantic data model**
* Designing interactive dashboards for **risk analysis**

---

# 🚀 Project Overview

Financial institutions must evaluate borrower profiles carefully to **reduce loan default risk**. This project analyzes financial, demographic, and behavioral attributes of borrowers to Understand patterns in loan distribution and chances of default.

---

#  📊 Dashboard Overview

# 📷 Dashboard snapshot

https://github.com/user-attachments/assets/aad86636-9480-4871-9257-65cf48f11760
https://github.com/user-attachments/assets/50fbf9fa-51ca-479c-bb29-186d04c45f72
https://github.com/user-attachments/assets/f49f1987-bf91-4767-bca2-a39d62175cef

Shows:

* Total loan distribution
* Borrower segmentation
* Default indicators
* Loan trends over time

---

## Credit Risk Analysis

Insights include:

* Loan amount by **credit score categories**
* Median loan values
* High vs low credit borrower comparison

---

## Borrower Demographics

Displays:

* Loan distribution by **age groups**
* Education level analysis
* Employment category trends

---

## Loan Distribution Analysis

Shows:

* Loan amount by **income bracket**
* Loan purposes
* Financial characteristics of borrowers

---

# 🏗 Project Architecture

```
SQL Server Database
        │
        │
        ▼
Power BI Data Import
        │
        │
        ▼
Data Cleaning & Transformation
        │
        │
        ▼
Feature Engineering (DAX)
        │
        │
        ▼
Semantic Data Model
        │
        │
        ▼
Interactive Power BI Dashboards
```

---

# 🗄 Dataset Description

The dataset contains borrower information used to analyze **loan risk and borrower characteristics**.

| Column               | Description            |
| -------------------- | ---------------------- |
| LoanID               | Unique loan identifier |
| Age                  | Borrower age           |
| Income               | Annual borrower income |
| LoanAmount           | Loan amount issued     |
| CreditScore          | Borrower credit score  |
| MonthsEmployed       | Employment duration    |
| NumCreditLines       | Number of credit lines |
| InterestRate         | Loan interest rate     |
| LoanTerm             | Loan duration          |
| DTIRatio             | Debt-to-income ratio   |
| Education            | Education level        |
| EmploymentType       | Employment type        |
| MaritalStatus        | Marital status         |
| HasMortgage          | Mortgage status        |
| HasDependents        | Dependents indicator   |
| LoanPurpose          | Purpose of the loan    |
| HasCoSigner          | Co-signer indicator    |
| Default              | Loan default indicator |
| Loan_Date_DD_MM_YYYY | Loan issue date        |

---

# ⚙ Data Source Connection

The dataset was imported from **SQL Server** into Power BI.

```sql
Sql.Database("localhost", "loan")
```

Table used:

```sql
dbo.Loan_default
```

Power BI **Import Mode** was used for better analytical performance.

---

# 🧹 Data Preparation

After importing the dataset into Power BI, column data types were standardized.

| Column               | Data Type |
| -------------------- | --------- |
| Age                  | Integer   |
| Income               | Integer   |
| LoanAmount           | Integer   |
| CreditScore          | Integer   |
| InterestRate         | Decimal   |
| DTIRatio             | Decimal   |
| Loan_Date_DD_MM_YYYY | Date      |

This ensures accurate aggregations in Power BI visuals.

---

# 🧠 DAX

Several calculated columns were created to enable deeper analysis.

---

## Age Segmentation

```DAX
Age groups =
IF(Loan_default[Age] <= 19, "Teen",
IF(Loan_default[Age] <= 39, "Adults",
IF(Loan_default[Age] <= 59, "Middle Age Adults",
"Senior Citizen")))
```

Purpose: categorize borrowers into demographic groups.

---

## Credit Score Categories

```DAX
Credit Score Bins =
IF(Loan_default[CreditScore] <= 400, "Very Low",
IF(Loan_default[CreditScore] <= 450, "Low",
IF(Loan_default[CreditScore] <= 650, "Medium",
"High")))
```

Purpose: segment borrowers based on risk level.

---

## Income Brackets

```DAX
Income Bracket =
SWITCH(
TRUE(),
Loan_default[Income] < 30000, "Low Income",
Loan_default[Income] < 60000, "Medium Income",
Loan_default[Income] >= 60000, "High Income"
)
```

Purpose: analyze loan behavior across income groups.

---

# 📅 Time Intelligence

A date hierarchy was created from the loan issue date.

Custom column:

```DAX
Year = YEAR('Loan_default'[Loan_Date_DD_MM_YYYY])
```

Allows:

* yearly loan trend analysis
* seasonal lending behavior analysis

---

# 📐 Key DAX Measures

### Median Loan Amount

```DAX
Median by credit score bins =
MEDIANX('Loan_default', Loan_default[LoanAmount])
```

---

### Average Loan Amount for High Credit Borrowers

```DAX
Avg Loan amount (High Credit score) =
AVERAGEX(
FILTER('Loan_default',
'Loan_default'[Credit Score Bins] = "High"),
'Loan_default'[LoanAmount]
)
```

---

### Total Loans by Credit Category

```DAX
Total Loan (credit Bins) =
CALCULATE(
SUM('Loan_default'[LoanAmount]),
Loan_default[Age groups] = "Adults",
ALLEXCEPT(
Loan_default,
Loan_default[Age],
Loan_default[Age groups],
Loan_default[CreditScore],
Loan_default[Credit Score Bins]
)
)
```

---

### Total Loan Amount for Middle Age Adults

```DAX
total Loan (Middle Age Adults) =
SUMX(
FILTER('Loan_default',
'Loan_default'[Age groups] = "Middle Age Adults"),
'Loan_default'[LoanAmount]
)
```

---

### Loans by Education Type

```DAX
Loans by education type =
COUNTROWS(
FILTER(
'Loan_default',
NOT(ISBLANK('Loan_default'[LoanID]))
)
)
```

---

# 📊 Key Insights from the Analysis

Some patterns observed from the dashboards:

* Borrowers with **higher credit scores receive larger loans**
* **Middle-aged borrowers** receive the highest total loan amounts
* Income level strongly impacts **loan size distribution**
* Borrowers with lower credit scores show **higher risk profiles**
* Loan amounts vary significantly across **education levels and employment types**

These insights can help lenders improve **risk-aware lending decisions**.

---

# 🛠 Tools Used

| Tool           | Purpose                 |
| -------------- | ----------------------- |
| SQL Server     | Data storage            |
| Power BI       | Data visualization      |
| Power Query    | Data transformation     |
| DAX            | Analytical calculations |
| Semantic Model | Analytical data layer   |

---

# 💡 Skills Demonstrated

This project showcases practical skills in:

* Data modeling
* Business intelligence development
* Data transformation
* Financial analytics
* DAX calculations
* Dashboard design
* Risk analysis

---
