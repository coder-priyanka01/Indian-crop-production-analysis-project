# 🇮🇳 Indian Crop Production Analysis

An exploratory data analysis project focused on understanding India's agricultural production patterns using Python, SQL, NumPy, Pandas and data visualization techniques.

## 📌 Project Overview

This project analyzes district-level agricultural data across India to explore crop production trends, state-wise performance, yearly variations and relationships between different crops.

Using the ICRISAT District-Level Dataset, the project examines major crops such as Rice, Wheat, Maize, Sugarcane and Cotton to identify meaningful agricultural patterns and insights.

## 🎯 Key Objectives

- Analyze historical crop production trends across India.
- Identify top-performing states for major crops.
- Compare crop production across different years.
- Study relationships and correlations between crops.
- Explore crop area, production and yield patterns.
- Perform statistical analysis and identify potential outliers.
- Create visualizations to communicate agricultural insights.

## 📂 Dataset

**Dataset:** ICRISAT District-Level Data

- **Records:** 12,418 rows
- **Columns:** 80
- **Coverage:** District-level agricultural data across multiple years
- **Key information:** State, district, year, crop area, production and yield.

The dataset includes agricultural information for crops such as Rice, Wheat, Maize, Sugarcane and Cotton, along with fruits, vegetables and other categories.

## 🛠️ Data Analysis & Methodology

### 1. Data Cleaning and Preparation
- Loaded and explored the dataset using Pandas.
- Checked missing values and data types.
- Applied numerical conversions where required.
- Used missing-value handling techniques.
- Identified potential outliers using the IQR method.

### 2. Exploratory Data Analysis
- Calculated mean, median, variance and standard deviation.
- Analyzed total and average crop production.
- Compared yearly production patterns.
- Identified leading states for selected crops.
- Examined relationships between crop production variables.

### 3. SQL Analysis
Used MySQL queries to explore agricultural data, including:

- Crop production summaries.
- Year-wise production analysis.
- Top crop and state comparisons.
- Crop area versus production analysis.
- State and year-based aggregation.

### 4. Data Visualization
Created visualizations using Matplotlib and Seaborn:

- Year-wise crop production trends.
- State-wise production comparisons.
- Crop correlation heatmaps.
- Crop production distribution plots.
- Top 10 rice-producing states.
- State-wise crop production heatmaps.

## 📊 Key Insights

- Compared production patterns of major crops such as Rice, Wheat and Maize.
- Explored differences in agricultural production across Indian states.
- Analyzed historical changes in crop production over the years.
- Examined correlations between selected crop production variables.
- Studied variations in production using statistical measures.

## 💻 Tech Stack

| Category | Tools & Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Database | MySQL |
| Environment | Jupyter Notebook |
| Dataset | ICRISAT District-Level Data |
| Version Control | Git & GitHub |

## 📁 Project Structure

```text
Indian-crop-production-analysis-project/
│
├── CropData.ipynb
├── ICRISAT-District Level Data.csv
├── Sql query.sql
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone https://github.com/coder-priyanka01/Indian-crop-production-analysis-project.git
```

**2. Navigate to the project folder**

```bash
cd Indian-crop-production-analysis-project
```

**3. Install required libraries**

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open `CropData.ipynb` to explore the complete analysis.

## 🌱 Project Applications

- Agricultural data analysis and reporting.
- Understanding regional crop production patterns.
- Historical agricultural trend analysis.
- Supporting data-driven agricultural planning.
- Exploring crop diversification and production variations.

## 👩‍💻 Author

**Priyanka Kumari**

Data Analyst | Python | SQL | Data Visualization

[GitHub](https://github.com/coder-priyanka01)
