# Workforce analytics · Employee attrition

The dashboard preview lets readers compare workforce composition and exits. Use the same population and time window for each comparison and include group sizes alongside percentages.

[Portfolio](https://khurraminsights.github.io/Portfolio-/) · [Project index](https://github.com/khurraminsights/Portfolio-)

![HR analytics dashboard](https://github.com/user-attachments/assets/14861ebd-6d7d-496c-a4d6-1d4b2f1869e1)
  
---


> **Role:** Data Analyst | **Tools:** Power BI · DAX · SQL · Excel | **Domain:** Human Resources · People Analytics


##  Business Problem

A manufacturing and research company was facing increasing employee turnover, especially in technical and research-related departments. Management lacked a centralized reporting system to understand why employees were leaving and which workforce segments were most affected.

The HR team wanted to identify:

- Departments with high attrition
- Employee groups at higher churn risk
- Factors affecting job satisfaction
- Potential financial impact of employee turnover

The goal of this project was to transform HR data into actionable insights that could support employee retention and workforce planning.

---

##  Dataset Information

The project used an HR analytics dataset containing **966 employee records**.

### Dataset Included:
- Employee demographics
- Department and job role information
- Education background
- Monthly salary
- Job satisfaction scores
- Performance ratings
- Years at company
- Attrition status

### Data Granularity:
- Employee-level records over a 12-month period

---

##  Tools & Technologies Used

- SQL Server
- Power BI
- Power Query
- DAX
- Excel

---

##  Data Cleaning & Preparation

Several preprocessing steps were performed to improve data quality and reporting consistency.

### Tasks Performed:
- Removed duplicate employee records
- Handled missing values in tenure-related columns
- Standardized department and education category names
- Created age groups and salary brackets for segmentation analysis
- Built calculated DAX measures for attrition rate and estimated attrition cost
- Structured the dataset for efficient Power BI reporting

---

##  Analysis Performed

### SQL & Analytical Techniques Used
- Joins
- Aggregate functions
- CASE statements
- CTEs
- Window functions
- KPI calculations
- Trend and segmentation analysis

---

##  Key Analysis Areas

### Department-Level Attrition Analysis
Compared attrition rates across departments to identify high-risk business units.

### Salary vs Satisfaction Analysis
Analyzed the relationship between employee salary and job satisfaction to determine whether compensation was a primary driver of attrition.

### Age & Tenure Segmentation
Identified employee groups with higher turnover risk based on age and years at company.

### Gender Diversity Analysis
Examined gender distribution across technical and leadership roles to identify representation gaps.

### Attrition Cost Estimation
Estimated potential business impact of employee turnover using benchmark-based replacement cost assumptions.

---

##  Dashboard Features

The Power BI dashboard included:

- Overall attrition KPI
- Department-wise attrition trends
- Salary vs satisfaction visuals
- Gender diversity metrics
- Age-group churn analysis
- Employee tenure distribution
- Interactive filters and slicers

---

##  Key Insights

### High Attrition in Life Sciences
The Life Sciences department showed the highest attrition rate and contributed significantly to overall turnover costs.

### Mid-Career Employees at Higher Risk
Employees aged 26–35 showed lower satisfaction levels and higher turnover tendencies compared to other age groups.

### Salary Was Not the Only Factor
Analysis suggested that compensation alone did not fully explain employee dissatisfaction, indicating that growth opportunities and workplace engagement may also influence attrition.

### Gender Representation Gap
Women were strongly represented in entry-level lab positions but underrepresented in research and management roles.

### Tenure Risk Zone
Many employees who left the company had a tenure of approximately 3 years, highlighting a potential retention gap during mid-career stages.

---

##  Business Impact

The analysis provided HR leadership with a clearer understanding of workforce trends and potential retention risks.

### Potential Business Benefits:
- Improved workforce planning
- Better retention strategy targeting
- Reduced recruitment and replacement costs
- Increased visibility into diversity metrics
- Data-driven HR decision making

The project also demonstrated how HR analytics can support operational efficiency and long-term talent management.

---

## Recommendations

### Improve Career Development Programs
Introduce structured career growth plans for technical employees in high-attrition departments.

### Focus on Mid-Career Retention
Provide mentorship, leadership training, and engagement initiatives for employees in the 26–35 age group.

### Enhance Diversity Initiatives
Develop programs to improve female representation in technical and leadership positions.

### Increase Employee Feedback Frequency
Replace annual-only surveys with more frequent employee pulse checks to monitor engagement trends.

---

## ⚠️ Project Limitations

- Dataset represents a static snapshot of employee records
- External market conditions were not included in the analysis
- Financial impact estimates were based on industry attrition benchmarks
```
