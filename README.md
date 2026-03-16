# Titanic Dataset – Data Cleaning & Exploratory Data Analysis (EDA)

## Overview

This task performs **data cleaning and exploratory data analysis (EDA)** on the **Titanic dataset** to understand patterns and relationships among passenger attributes and survival outcomes. The analysis focuses on identifying trends in demographics, passenger class, and ticket information that influenced survival during the Titanic disaster.

## Dataset

The dataset used is the **Titanic Dataset**, commonly used for machine learning and data analysis practice.

**Main Features**

* PassengerId – Unique passenger identifier
* Survived – Survival status (0 = No, 1 = Yes)
* Pclass – Passenger class (1st, 2nd, 3rd)
* Name – Passenger name
* Sex – Gender
* Age – Passenger age
* SibSp – Number of siblings/spouses aboard
* Parch – Number of parents/children aboard
* Fare – Ticket fare
* Embarked – Port of embarkation

## Objectives

* Perform **data cleaning** to handle missing or inconsistent values
* Conduct **exploratory data analysis (EDA)**
* Identify **relationships between variables**
* Discover **patterns affecting passenger survival**

## Technologies Used

* **Python**
* **Pandas** – Data manipulation
* **NumPy** – Numerical operations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualizations

## Data Cleaning Steps

* Filled missing values in **Age** using the mean value
* Filled missing values in **Embarked** using the mode
* Removed **Cabin** column due to excessive missing data
* Verified dataset integrity after cleaning

## Exploratory Analysis

The following analyses were performed:

* Survival distribution of passengers
* Survival comparison by **gender**
* Survival comparison by **passenger class**
* Distribution of **Age** and **Fare**
* Correlation analysis between numerical variables

## Key Insights

* **Female passengers had significantly higher survival rates.**
* **First-class passengers were more likely to survive than those in lower classes.**
* Younger passengers showed slightly higher survival probabilities.
* Higher ticket fares were generally associated with better survival chances.

## Task Structure

```
titanic-eda/
│
├── titanic.csv
├── titanic_eda.ipynb
└── README.md
```

## Conclusion

Exploratory analysis of the Titanic dataset reveals clear relationships between **gender, passenger class, fare, and survival probability**. These insights highlight how socioeconomic and demographic factors influenced survival outcomes during the disaster.

⭐ This task demonstrates the **fundamental workflow of data analysis: data cleaning, exploration, visualization, and insight generation.**
