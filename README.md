# Week 2 – Data Visualization and Insight Communication with R

## 📌 Project Overview

This project was completed as part of the Week 2 internship task on **Data Visualization and Insight Communication using R**.

The objective of this project is to use data visualization techniques to identify and communicate meaningful patterns, trends, and relationships within a dataset.

The **Titanic Passenger Dataset** used in Week 1 has been continued for this task. The cleaned dataset is used to create multiple visualizations using the **ggplot2** library in R.

---

## 📊 Dataset

**Dataset:** Titanic Passenger Dataset

The dataset contains information about passengers aboard the Titanic, including variables related to:

- Passenger class
- Sex
- Age
- Fare
- Survival outcome
- Embarkation port
- Family information

The cleaned dataset generated during Week 1 is used as the primary input for the visualizations in this project.

### Dataset Files

- `titanic_raw.csv` – Original Titanic dataset
- `titanic_cleaned.csv` – Cleaned and preprocessed dataset from Week 1

---

## 🛠️ Tools and Technologies

- **R**
- **RStudio**
- **ggplot2**
- **Base R**
- **Data Visualization**
- **Exploratory Data Analysis**

---

## 📈 Visualizations

Six different visualizations were created to communicate different aspects of the dataset.

### 1. Survival Counts by Passenger Class and Sex

**Chart Type:** Grouped Bar Chart

This visualization compares the number of passengers who survived and did not survive across different passenger classes, separately for each sex.

It helps identify differences in survival patterns based on passenger class and sex.

---

### 2. Age vs. Fare by Survival Outcome

**Chart Type:** Scatter Plot

This visualization examines the relationship between passenger age and fare paid while using survival outcome to distinguish between passengers who survived and those who did not.

Fare values are capped at the 99th percentile to reduce distortion caused by extreme values.

---

### 3. Age Distribution by Survival Outcome

**Chart Type:** Histogram

The histogram shows the distribution of passenger ages separately for passengers who survived and those who did not.

Five-year age bins are used to make the distribution easier to interpret.

---

### 4. Survival Rate Across Age Groups

**Chart Type:** Line Chart

Passengers are grouped into five-year age intervals and the survival rate for each age group is calculated.

The line chart helps communicate how survival rates vary across different age groups.

---

### 5. Fare Paid by Passenger Class and Survival

**Chart Type:** Boxplot

This visualization compares fare distributions across passenger classes while also showing differences between passengers who survived and those who did not.

The boxplot helps identify differences in the central tendency, spread, and extreme values of fares.

---

### 6. Embarkation Port Composition by Passenger Class

**Chart Type:** 100% Stacked Bar Chart

This visualization shows the proportion of passengers from each embarkation port within each passenger class.

It allows the composition of each passenger class to be compared using percentages rather than raw passenger counts.

---

## 🔍 Key Insights

The visualizations provide several preliminary insights into the Titanic passenger data:

- Survival patterns vary considerably across passenger classes and sex.
- Passenger age and fare can be examined together to identify patterns associated with survival.
- The age distributions of passengers who survived and those who died show different patterns.
- Survival rates vary across different age groups.
- Fare distributions differ between passenger classes and survival outcomes.
- The composition of embarkation ports varies across passenger classes.

These visualizations help transform the cleaned dataset into an easier-to-understand visual narrative.

---

## 📁 Project Structure

```text
Week2-Data-Visualization-R/
│
├── README.md
├── analysis.R
├── titanic_raw.csv
├── titanic_cleaned.csv
│
└── plots_wk2/
    ├── 01_bar_survival_class_sex.png
    ├── 02_scatter_age_fare.png
    ├── 03_histogram_age_by_survival.png
    ├── 04_line_survival_by_age.png
    ├── 05_boxplot_fare_class_survival.png
    └── 06_stackedbar_embarked_class.png
