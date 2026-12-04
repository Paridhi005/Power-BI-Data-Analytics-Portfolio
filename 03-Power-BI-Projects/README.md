# Power BI Project - Data Professional Survey Breakdown
![Dashboard Preview](./dashboard.png)

An interactive Microsoft Power BI dashboard analyzing survey responses from **630 global data professionals** to uncover trends in compensation, career entry barriers, programming language preferences, and workplace satisfaction[cite: 3].

## Files in This Folder
- **Report:** `Power_BI_Final_Project.pbix`
- **Dataset:** `Power BI - Final Project.xlsx` (Sheet: `Data Professional Survey` — 630 records across 27 survey fields)[cite: 1, 2, 3]

---

## Business Problem & Objectives
Aspiring and current data professionals often face uncertainty around realistic compensation benchmarks, the most in-demand programming languages, and the difficulty of breaking into the industry. This project transforms raw survey responses into an executive dashboard designed to answer:
1. How does average salary vary across different data roles?
2. Which programming languages dominate across job titles?
3. How difficult is it to break into the data field, and what drives job satisfaction?
4. What is the demographic breakdown (age and country) of survey respondents?

---

## Data Preparation & Transformation (Power Query)
Before building visuals, the raw Excel survey export was cleaned and standardized in Power Query:
- **Cleaned "Other (Please Specify)" Entries:** Standardized inconsistent free-text responses in **Job Title**, **Country**, and **Favorite Programming Language** by splitting on colons (`:`) and grouping low-frequency entries into an `"Other"` category so charts remain readable[cite: 1, 2, 3].
- **Parsed Salary Ranges:** Converted text-based salary brackets (e.g., `41k-65k`, `106k-125k`) into numeric values by splitting ranges and calculating the midpoint average salary for accurate role-by-role comparison[cite: 1, 3].
- **Removed Metadata Noise:** Filtered out irrelevant survey metadata columns (Browser, OS, Referrer, IP/location noise) to keep the data model lean[cite: 1].

---

## Key Findings & Insights
- **Respondent Profile:** **630 total participants** with an **average age of 29.87 years**, concentrated primarily across the **United States, India, the United Kingdom, and Canada**[cite: 3].
- **Compensation by Role:** **Data Scientists** command the highest average salary (~$94K), followed by **Data Engineers** (~$65K) and **Data Architects** (~$64K), while **Data Analysts** average ~$55K[cite: 3].
- **Tech Stack Dominance:** **Python** is overwhelmingly the #1 favorite programming language across every job title (400+ votes), followed distantly by **R** and **Other** (such as SQL)[cite: 1, 3].
- **Career Entry Difficulty:** **42.7% (269 respondents)** rated breaking into data as *"Neither easy nor difficult,"* while **31.74% combined** found it *"Difficult"* (24.76%) or *"Very Difficult"* (6.98%)[cite: 3].
- **Satisfaction Gap:** Respondents reported higher satisfaction with **Work/Life Balance (5.74 / 10)** than with **Salary (4.27 / 10)**, aligning with survey responses citing *"Better Salary"* and *"Remote Work"* as top priorities when seeking a new role[cite: 2, 3].

---

## Dashboard Visuals Included
- **KPI Cards:** Total Survey Takers (`630`) and Average Age (`29.87`)[cite: 3]
- **Treemap:** Country of Survey Takers[cite: 3]
- **Donut Chart:** Difficulty to Break into Data[cite: 3]
- **Gauge Charts:** Happiness with Work/Life Balance (`5.74`) and Happiness with Salary (`4.27`)[cite: 3]
- **Stacked Column Chart:** Favorite Programming Language segmented by Job Title[cite: 3]
- **Clustered Bar Chart:** Average Salary by Job Title[cite: 3]
