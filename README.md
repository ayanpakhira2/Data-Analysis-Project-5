# Data-Analysis-Project-5
Exploratory Data Analysis (EDA) — Titanic Dataset

Objective

Explore the Titanic passenger dataset using Python (Pandas, Matplotlib, and Seaborn) to understand data quality, uncover survival patterns, and summarize findings in a Jupiter Notebook and PDF report.

Dataset

File: titanic.csv (891 rows, 12 columns)

Key Features: Survived, Pclass, Sex, Age, SibSp, Parch, Fare, Cabin, Embarked

What I Did

Data Inspection: Checked dataset structure, summary statistics, missing values, and category counts using .info(), .describe(), and .value_counts().

Univariate Analysis: Plotted histograms with KDE curves for Age and Fare to inspect distributions and skewness.

Bivariate Analysis: Built countplots (Survival by Sex and Pclass), boxplots (Age by Survived, Fare by Pclass), and a scatterplot (Age vs. Fare by Survived).

Multivariate Analysis: Created a correlation heatmap (sns.heatmap) and a pairplot (sns.pairplot) to spot feature relationships.

Observations & Summary: Added clear observations under every plot and compiled all findings into a PDF report.

Key Findings

Overall Survival: Only 38.38% (342 out of 891) of passengers survived.

Gender: Female passengers had a 74.20% survival rate compared to 18.89% for males.

Passenger Class: Survival rate was 62.96% in 1st Class, 47.28% in 2nd Class, and 24.24% in 3rd Class.

Correlations: Pclass and Fare have the strongest correlation (-0.55). Survived correlates negatively with Pclass (-0.34) and positively with Fare (+0.26).

Missing Values & Outliers: Cabin has 687 missing values (77.1%), Age has 177 missing values (19.9%), and Fare is strongly right-skewed with outliers up to $512.33.

Files Included

Task5_Titanic_EDA.ipynb — Complete Jupyter Notebook with code, outputs, charts, and observations

Task5_Titanic_EDA_Report.pdf — Clean PDF report summarizing all visuals and findings

titanic.csv — Dataset used for the analysis

README.md — Project overview
