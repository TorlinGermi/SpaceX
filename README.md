# 🚀 Winning the Space Race with Data Science
### SpaceX Falcon 9 First Stage Landing Prediction

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" />
  <img src="https://img.shields.io/badge/Folium-77B829?style=for-the-badge&logo=leaflet&logoColor=white" />
</p>

## 🌌 Project Overview

Can we predict whether a SpaceX Falcon 9 rocket's first-stage booster will successfully land?

This project explores historical SpaceX Falcon 9 launch data to uncover patterns behind landing outcomes and build machine learning models to predict landing success.

The analysis combines **Python, SQL, data visualization, geographical analysis, and machine learning** to understand launch performance and investigate the factors associated with booster recovery.

*Completed as part of the IBM Data Science Professional Certificate – Capstone Project.*

---

## 🎯 Project Objectives

- Explore historical Falcon 9 launch records.
- Identify patterns in launch sites, payload masses, booster versions, and landing outcomes.
- Perform exploratory data analysis using Python and SQL.
- Visualize launch locations and geographical proximities using Folium.
- Develop an interactive SpaceX launch dashboard using Plotly Dash.
- Build and evaluate classification models to predict landing success.

## 🛠️ Technology Stack

| Area | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn, Plotly |
| Database | SQLite, SQL |
| Geographical Mapping | Folium |
| Interactive Dashboard | Plotly Dash |
| Machine Learning | Scikit-learn |
| Development Environment | Jupyter Notebook |

## 🔍 Project Workflow

The project follows an end-to-end data science workflow:

**01. Data Collection**  
Collected Falcon 9 launch records using the SpaceX REST API and web scraping.

**02. Data Wrangling**  
Cleaned, transformed, and prepared the data for analysis.

**03. Exploratory Data Analysis**  
Investigated launch patterns, payload characteristics, and landing outcomes using Python visualizations and SQL queries.

**04. Geographical Analysis**  
Created interactive Folium maps to explore launch-site locations and their proximity to geographical features.

**05. Interactive Dashboard**  
Developed a Plotly Dash dashboard to explore launch statistics and payload-related landing outcomes.

**06. Predictive Analysis**  
Trained and evaluated classification models to predict Falcon 9 first-stage landing outcomes.

## 🤖 Machine Learning Model Performance

Four classification algorithms were trained and evaluated using 10-fold cross-validation and test accuracy.

| Classification Model | Cross-Validation Accuracy | Test Accuracy |
|---|---:|---:|
| Logistic Regression | 84.64% | 83.33% |
| Support Vector Machine | 84.82% | 83.33% |
| Decision Tree | **87.50%** | 61.11% |
| K-Nearest Neighbors | 84.82% | 83.33% |

🏆 **Best Cross-Validation Result: Decision Tree – 87.50%**

Hyperparameter tuning was performed using `GridSearchCV`. Confusion matrices were also used to examine prediction performance.

*Note: Although Decision Tree achieved the highest cross-validation accuracy, its lower test accuracy indicates weaker generalization on the held-out test set.*

## 📊 Key Project Highlights

- **Data Exploration:** Investigated launch trends, payload masses, orbit types, and landing outcomes.
- **SQL Analysis:** Used filtering, aggregation, grouping, sorting, and nested queries to extract insights.
- **Interactive Mapping:** Visualized launch sites and landing outcomes with Folium markers and clusters.
- **Dashboard Development:** Built interactive charts using Plotly Dash.
- **Predictive Modeling:** Compared four classification algorithms and evaluated their performance.

## 📁 Project Deliverables

- Jupyter Notebooks with complete analysis and implementation.
- SQL queries for launch-data exploration.
- Exploratory data analysis visualizations.
- Interactive Folium launch-site maps.
- Plotly Dash dashboard.
- Classification models and evaluation results.

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

Navigate to the project directory:

```bash
cd YOUR-REPOSITORY
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn folium plotly dash
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the project notebooks and run the cells to explore the analysis.

*Note: Some original IBM Skills Network notebooks use hosted lab resources. Dataset paths or download steps may need adjustment when running outside the original environment.*

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Data collection and web scraping.
- Data cleaning and exploratory data analysis.
- SQL-based data exploration.
- Geospatial data visualization.
- Interactive dashboard development.
- Machine learning classification.
- Hyperparameter tuning and model evaluation.

## 🙏 Acknowledgements

- **IBM Skills Network**
- **Coursera – IBM Data Science Professional Certificate**
- SpaceX public launch data used in the capstone project.

---

<p align="center">
  <b>🚀 Exploring data. Discovering patterns. Predicting outcomes.</b>
  <br/>
  <i>Thank you for visiting this project!</i>
</p>
