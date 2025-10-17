# NFL Red Zone Efficiency Analysis
Exploratory data analysis using Python and SQL to evaluate red zone performance and team wins.


**Project Type:** Exploratory Data Analysis (EDA)  
**Technologies Used:** Python, SQL, Pandas, NumPy, Matplotlib/Seaborn  

---

## Project Overview
This project analyzes NFL passing play data to explore the relationship between red zone efficiency and team wins. Red zone efficiency is defined as the number of red zone touchdowns divided by the number of red zone drives. The goal is to validate football intuition with data-driven insights.

---

## Data Cleaning & Preprocessing
- Examined dataset structure, column names, and missing values.  
- Converted "NA" strings and blank spaces into NULL values for proper SQL filtering and aggregation.  
- Standardized binary columns with inconsistent representations (0/1 vs TRUE/FALSE).  
- Cleaned and transformed 10,000+ records to ensure accuracy in analysis.

---

## Analysis & Approach
- Calculated each team’s season-long red zone efficiency.  
- Compared red zone efficiency to total wins per season.  
- Visualized results using scatterplots, grouped averages, and regression models.  
- Addressed outliers to understand exceptions in performance.

---

## Key Findings
- Winning teams averaged a **0.466 red zone efficiency** vs **0.399 for losing teams**, demonstrating a strong positive correlation between red zone efficiency and wins.  
- Some outliers highlighted the multifaceted nature of football outcomes, suggesting additional factors like turnovers or defensive performance impact overall success.

| Won Game | Avg Red Zone Efficiency | Games Count |
|----------|----------------------|------------|
| 0        | 0.399                | 251        |
| 1        | 0.466                | 267        |

---

## Next Steps
- Conduct deeper analysis of red zone play design.  
- Rank players by impact in red zone plays.  
- Explore which formations and personnel groupings maximize scoring probability.

---

## Skills Demonstrated
- SQL for data extraction and aggregation  
- Python (Pandas, NumPy) for data cleaning and transformation  
- Data visualization using Matplotlib/Seaborn  
- Exploratory Data Analysis and statistical interpretation  
- Problem-solving and critical thinking applied to sports analytics
