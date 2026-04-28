# HR-Discrepancy-detection-dashboard
This project presents a Power BI dashboard designed to identify, analyze, and monitor discrepancies in employee data across weekly HR reports (PBA dumps).
The dashboard focuses on tracking inconsistencies in:

Date of Joining (DOJ)
Original DOJ
Employee Grade

It enables HR teams to quickly detect data issues, understand their severity, and take action while excluding approved changes.

## 🎯 Problem Statement

HR teams receive weekly employee data dumps, but:

Changes in DOJ, Grade, or Original DOJ are not always tracked systematically
Some changes are intentional (HR-approved), while others are data errors
There is no centralized way to compare and validate changes week-over-week

👉 This leads to:

Data inconsistencies
Manual validation effort
Risk of incorrect reporting
## 💡 Solution

A dynamic discrepancy dashboard that:

🔹 Compares weekly datasets
🔹 Flags inconsistencies automatically
🔹 Quantifies the magnitude of change (in days)
🔹 Categorizes discrepancies into meaningful buckets
🔹 Excludes HR-approved changes using a custom override mechanism
## 🧩 Data Pipeline & Transformation
### 🔹 Data Sources
Weekly PBA raw dumps (Excel)
Fields used:
Employee ID
DOJ
Original DOJ
Grade
Entity (optional)
### 🔹 Data Preparation (Power Query)
Promoted headers and standardized data types
Created dynamic column naming using parameters:
Example: DOJ → DOJ_2June, DOJ_9June
Merged datasets using Employee_ID
Built comparison logic for:
DOJ
Original DOJ
Grade
### 🔹 Discrepancy Logic
Flagged discrepancies:
DOJ mismatch
Original DOJ mismatch
Grade mismatch
Calculated DOJ difference in days:
Duration.Days([DOJ_9June] - [DOJ_2June])
### 🔹 Bucket Classification

Discrepancies are categorized into:

Bucket	Description
No Change	0 days
Minor Change	1–2 days
Moderate Change	3–5 days
Major Change	6+ days

This helps HR prioritize critical issues.

## 📊 Dashboard Features
🔹 1. KPI Summary
Total discrepancies
DOJ discrepancies
Grade discrepancies
🔹 2. Bucket Bar Chart (Core Insight)

Visualizes distribution of discrepancies by severity:

Highlights how many employees fall into each bucket
Enables quick risk assessment
🔹 3. Detailed Discrepancy Table

Includes:

Employee details
DOJ comparison (week-on-week)
Grade comparison
Day difference
Discrepancy flags

👉 Used for deep-dive analysis

🔹 4. Conditional Formatting
Red → Major discrepancies
Yellow → Moderate
Neutral → No change

Improves readability and decision-making.

🔹 5. Interactive Filters
Entity / Department
Discrepancy type
Approval status
🚫 Handling HR Approval Constraint
Problem:

Raw data does not include a remarks column for approved changes.

Solution:
Created a manual HR Approval Override Table
Merged with discrepancy data
Filtered out approved records from final discrepancy view

👉 Ensures only actionable discrepancies are highlighted

🔁 Automation & Scalability
Implemented parameterized column renaming
Designed for weekly refresh workflow:
Upload new PBA dumps
Update parameter (e.g., WeekSuffix)
Refresh dashboard

👉 No need to rebuild logic every week

## 🛠️ Tools & Technologies
Power BI
Power Query (M Language)
DAX
Excel (Data Source)
📈 Business Impact
Reduced manual data validation effort
Improved data accuracy and governance
Enabled HR to:
Identify discrepancies instantly
Focus only on unapproved changes
Prioritize issues based on severity
🧠 Key Learnings
Building scalable ETL pipelines in Power Query
Designing business-driven dashboards
Handling missing data scenarios with practical workarounds
Translating raw discrepancies into actionable insights
📌 Future Improvements
Automate HR approval tracking via integrated data source
Add historical trend analysis across multiple weeks
Implement alerts for high-risk discrepancies
Deploy dashboard to Power BI Service with scheduled refresh
👩‍💻 Author

Khushi Sarpal
Aspiring Data Analyst | Power BI | Data Transformation | Business Insights
