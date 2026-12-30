# 📊 Job Market Analysis Using Web-Scraped Data

**A Data Science Capstone Project | Python | Pandas | Scikit-learn | Power BI**

## 📌 Project Overview

The job market generates a huge amount of information through online job postings. However, analyzing individual job listings makes it difficult to identify hiring trends, employment patterns, salary distributions, and geographic opportunities.

This project transforms publicly available job listings into meaningful business insights using **Python, Data Analysis, Machine Learning, and Power BI**.

The project analyzes **2,000 real-world job listings** collected from [Himalayas.app](https://himalayas.app/) to understand the job market and estimate maximum annual salaries using machine learning.

## 🎯 Business Objectives

- Identify high-demand job categories and hiring trends.
- Analyze employment types and workforce seniority.
- Understand geographic distribution of job opportunities.
- Explore salary distributions and salary transparency.
- Build a machine learning model to estimate maximum annual salaries.
- Develop an interactive Power BI dashboard for decision-making.

## 📂 Dataset Overview

**Data Source:** [Himalayas.app](https://himalayas.app/)

The dataset contains 2,000 job listings with information such as:

- Job Title
- Company
- Employment Type
- Salary
- Seniority Level
- Location
- Job Category
- Publication Date

### Dataset Statistics

| Metric | Value |
|---|---:|
| Total Job Listings | 2,000 |
| Unique Companies | 1,200 |
| Unique Job Titles | 1,844 |
| Job Categories | 19 |
| Locations | 231 |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data collection and analysis |
| Pandas | Data cleaning and manipulation |
| Scikit-learn | Machine learning and model evaluation |
| Power BI | Interactive dashboard and visualization |

## 🔍 Project Workflow

1. **Web Scraping:** Collected 2,000 job listings from Himalayas.app using Python.
2. **Data Cleaning:** Processed and structured the collected data.
3. **Feature Engineering:** Prepared relevant features for analysis and predictive modeling.
4. **Exploratory Data Analysis (EDA):** Identified hiring, employment, geographic, and salary patterns.
5. **Predictive Modeling:** Developed a Random Forest Regression model to estimate maximum annual salaries.
6. **Dashboard Development:** Built an interactive Power BI dashboard to present business insights.

## 📈 Key Business Insights

### 1. Hiring Demand
- Developer jobs: 331 listings.
- Sales jobs: 294 listings.

These were the largest categorized job groups in the analyzed dataset.

### 2. Employment Structure
- Full-time jobs: 1,611 (80.55%).
- Contractor jobs: 259.

The dataset shows a strong dominance of full-time employment.

### 3. Workforce Seniority

| Seniority Level | Job Listings |
|---|---:|
| Senior | 812 |
| Mid-level | 618 |
| Manager | 274 |
| Entry-level | 251 |

Senior and mid-level positions represent the majority of analyzed listings.

### 4. Geographic Distribution

| Country | Job Listings |
|---|---:|
| United States | 1,242 |
| Canada | 143 |
| United Kingdom | 116 |
| Germany | 106 |
| India | 86 |

The United States accounts for the largest share of job listings in the dataset.

### 5. Salary Analysis

Salary analysis was restricted to USD annual salaries to maintain consistency.

- 481 jobs had both minimum and maximum annual USD salary information available for modeling.
- Median minimum salary: $110K.
- Median maximum salary: $150K.
- Only 37.74% of full-time jobs disclosed salary information.

## 🤖 Machine Learning: Salary Prediction

**Business Question:** Can we estimate the maximum annual salary of a job using its available characteristics?

### Model Used
Random Forest Regression (Scikit-learn)

### Features
- Minimum Salary
- Job Category
- Employment Type
- Seniority

### Target Variable
Maximum Annual Salary

### Model Performance

| Evaluation Metric | Result |
|---|---:|
| RMSE | $39,503 |
| R² Score | 0.602 |

**Interpretation:**

The model explains approximately 60.2% of the variation in maximum annual salary in the test dataset.

The results indicate that job characteristics and minimum salary contain meaningful information for salary estimation. However, the model should be treated as a baseline prediction model rather than an exact salary estimator.

## 📊 Power BI Dashboard

The analysis was transformed into an interactive Power BI Desktop dashboard.

### Dashboard Features

- Total Jobs KPI
- Unique Companies KPI
- Job Category Analysis
- Employment Type Distribution
- Salary Comparison by Category
- Job Publication Trends
- AI Key Influencers
- Job Category Filtering
- Employment Type Filtering
- Drill-through Analysis
- Reset Filters Bookmark
- Synchronized Slicers

### Dashboard Preview

![Power BI Dashboard](dashboard.png)

## 💡 Business Recommendations

1. **Monitor High-Demand Roles:** Focus on categories such as Developer and Sales.
2. **Improve Salary Transparency:** Encourage organizations to disclose salary ranges.
3. **Focus on Experienced Talent:** Senior and mid-level positions represent a significant portion of hiring demand.
4. **Use Geographic Insights:** Understand hiring concentration across major markets to improve recruitment strategies.

## 📁 Project Deliverables

The project includes:

- Python Web Scraping Script
- Data Cleaning & Machine Learning Script
- Cleaned CSV Dataset
- Model Metrics
- Model Predictions
- Power BI Dashboard
- Final Project Report (PDF)
- Video Presentation

## 🎥 Project Presentation

[Watch the Project Presentation](https://drive.google.com/file/d/1WYIAlo6K2NhA56RM4J6LXNh5BuGQ_S1r/view?usp=sharing)

## 🏁 Conclusion

This project demonstrates how publicly available job market data can be transformed into decision-ready business intelligence.

Starting with 2,000 raw job listings, the analysis identified patterns in hiring demand, employment structure, workforce seniority, geographic opportunities, and salary trends.

By combining Python-based data analysis, machine learning, and Power BI visualization, the project provides an interactive approach to understanding job market dynamics.

---

**Project Type:** Data Science Capstone Project  
**Domain:** Data Science | Exploratory Data Analysis | Machine Learning | Business Intelligence

**Author:** Suraj Singhal