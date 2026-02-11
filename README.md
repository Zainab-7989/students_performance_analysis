# 📊 Student Marks Data Cleaning & Analysis

## 📌 Project Overview
This project focuses on cleaning, analyzing, and visualizing student performance data to extract meaningful academic insights. The goal was to understand performance trends across subjects and identify factors that influence student scores.

## 📂 Dataset
- **Source:** Kaggle  
- **Dataset Name:** Students Performance in Exams  
- The dataset contains student scores in:
  - Math
  - Reading
  - Writing
- It also includes demographic and preparation-related features such as:
  - Gender
  - Parental level of education
  - Lunch type
  - Test preparation course

## 🛠 Tools & Technologies Used
- Python 3
- Jupyter Notebook
- Pandas (Data Cleaning & Analysis)
- Matplotlib (Data Visualization)

## 🔎 Project Workflow

### 1️⃣ Data Loading
- Imported dataset using Pandas
- Checked structure using `.head()`, `.info()`, `.describe()`

### 2️⃣ Data Cleaning
- Checked for missing values
- Verified data types
- Ensured dataset consistency

### 3️⃣ Exploratory Data Analysis (EDA)
- Compared average scores by gender
- Analyzed impact of test preparation course
- Examined subject-wise performance distribution
- Studied correlation between math, reading, and writing scores

### 📈 Key Insights
- Students who completed the test preparation course scored significantly higher across all subjects.
- Female students performed better in reading and writing on average.
- Male students showed slightly higher average math scores.
- Reading and writing scores are strongly correlated.
- Math scores show moderate correlation with reading and writing.

## 🎯 Conclusion
The analysis highlights the strong impact of preparation courses on student performance and reveals subject-specific gender trends. These findings can help educators design targeted academic support strategies.

## 🚀 Future Improvements
- Add advanced visualizations (heatmaps, boxplots)
- Perform statistical testing
- Build predictive models for score forecasting