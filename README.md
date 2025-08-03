# 📊 Data Report with YData Profiling

## 📝 Project Description

This project utilizes the `ydata-profiling` (formerly `pandas-profiling`) library to perform a **comprehensive exploratory data analysis (EDA)** on a given dataset. The tool automatically generates an interactive report summarizing the dataset’s structure, missing values, correlations, and variable distributions. It is a valuable step to understand the dataset before applying any data cleaning, feature engineering, or machine learning techniques.

---

## 🎯 Objectives

- Generate an automated profiling report.
- Identify data quality issues such as missing values and duplicates.
- Explore variable types and their distributions.
- Analyze correlations and relationships between features.
- Provide a fast and informative overview for further analysis.

---

## 🧰 Tools & Technologies

- `Python`
- `Pandas`
- `YData Profiling` (`ydata-profiling`)

---

## 📁 Project Files

- `data_report_with_ydata_profiling` : Main notebook for profiling
- `Sample - Superstore` : Input Dataset
- `README` : Project documentation


---

## 🚀 How to Run

1. Clone the repository or upload the notebook to your environment.
2. Install the required package if not already installed:
   ```bash
   pip install ydata-profiling
3. Run the notebook.
4. The profiling report will be shown in the notebook and can also be saved as an HTML file :
profile.to_file("output_report.html")

## 📌 Features of the Report

- **Dataset overview and structure**: Get a high-level summary of the dataset including number of variables, observations, and data types.
- **Summary statistics**: Includes key statistics like mean, standard deviation, min, max, and quartiles for each column.
- **Distribution plots**: Automatically generates histograms and bar plots for numerical and categorical features.
- **Missing values visualization**: Displays a matrix and heatmap to identify patterns and proportions of missing data.
- **Correlation analysis**: Identifies and visualizes highly correlated feature pairs to help reduce redundancy.
- **Duplicate & constant feature detection**: Detects duplicated rows and features with constant values.
- **Interactive HTML report**: Generates a full standalone HTML report that can be viewed in any browser and shared easily.


## 📎 Notes

- This report is generated **before any preprocessing or machine learning** steps.
- Useful for **data understanding**, guiding **data cleaning**, and supporting **feature selection**.





