# 🚢 Titanic Dataset - Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project is part of **Task 5 - Data Analyst Internship**, focusing on **Exploratory Data Analysis (EDA)** using the Titanic dataset from Kaggle.  
The goal is to clean the dataset, explore it visually and statistically, and extract meaningful insights.

---

## 📂 Dataset
- **Source**: [Titanic - Kaggle](https://www.kaggle.com/c/titanic/data?select=train.csv)  
- **Rows**: 891  
- **Columns**: 12 (Passenger details, survival info, fares, etc.)

---

## 🛠 Tools & Libraries Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

---

## 📊 Steps Performed
1. **Data Loading & Inspection**  
   - Used `.info()`, `.describe()`, `.isnull().sum()` to understand data shape, types, and missing values.
   
2. **Data Cleaning**  
   - Filled missing `Age` with median.  
   - Filled missing `Embarked` with mode.  
   - Dropped `Cabin` (too many missing values).  
   - Removed unnecessary columns: `PassengerId`, `Name`, `Ticket`.  
   - Converted categorical columns (`Sex`, `Embarked`) to numeric.

3. **Exploratory Data Analysis (EDA)**  
   - **Univariate Analysis**: Histograms, boxplots.  
   - **Bivariate Analysis**: Countplots, scatterplots, survival rates by gender/class.  
   - **Multivariate Analysis**: Catplots showing survival distribution.  
   - **Correlation Analysis**: Heatmap, pairplot.

4. **Observations**  
   - Higher survival rate among females.  
   - Passengers in 1st class had higher survival chances.  
   - Age distribution shows many young adults onboard.  
   - Fare distribution is highly skewed with a few high-value outliers.  

5. **Final Summary**  
   - Dataset cleaned & ready for modeling or deeper analysis.  
   - Patterns and trends clearly identified.

---

## 📂 Files in this Repository
- `titanic_eda.ipynb` → Jupyter Notebook with code and visualizations.
- `titanic_clean.csv` → Cleaned dataset after preprocessing.
- `titanic_eda.pdf` → PDF report of analysis and findings.
- `README.md` → This file.

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   https://github.com/Tejapasupuleti07/titanic-eda-task5-data-analyst-internship/edit/main





INTERVIEW QUESTIONS:

1.EDA importance → Understanding data before modeling, finding patterns, detecting anomalies.

2.Plots for correlation → Heatmap, pairplot, scatterplot.

3.Handling skewed data → Log transform, Box-Cox transform, remove outliers.

4.Detect multicollinearity → Correlation matrix, VIF (Variance Inflation Factor).

5.Univariate/Bivariate/Multivariate → Number of variables analyzed together.

6.Heatmap vs Pairplot → Heatmap shows correlations, pairplot shows scatter relationships between all features.

7.Summarizing insights → Bullet points of main patterns & anomalies.

