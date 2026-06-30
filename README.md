# Titanic Advanced EDA & Feature Engineering

## Project Overview

This project demonstrates a complete data preprocessing pipeline using the Titanic dataset. It covers Exploratory Data Analysis (EDA), missing value treatment, outlier detection and handling, and feature engineering to transform raw data into a clean dataset suitable for machine learning.

---

## Objectives

- Perform Exploratory Data Analysis (EDA)
- Identify and handle missing values
- Detect and treat outliers using the IQR method
- Engineer meaningful predictive features
- Export a cleaned dataset ready for machine learning

---

## Dataset

- **Dataset:** Titanic Passenger Dataset
- **Source:** https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

---

## Project Workflow

### 1. Library Initialization
- Imported required Python libraries.
- Configured visualization settings.

### 2. Dataset Loading
- Loaded the Titanic dataset from the original GitHub CSV source.

### 3. Exploratory Data Analysis
- Dataset overview
- Missing value analysis
- Summary statistics
- Correlation analysis
- Distribution visualization
- Boxplots

### 4. Missing Value Treatment

Handled missing values using statistical imputation:

| Column | Method |
|---------|--------|
| Age | Median Imputation |
| Embarked | Mode Imputation |
| Cabin | Filled with "Unknown" |

### 5. Outlier Detection

- Applied the Interquartile Range (IQR) method.
- Calculated lower and upper fences.
- Detected Fare outliers.

### 6. Outlier Treatment

Applied Winsorization (clipping) to cap extreme Fare values while preserving all observations.

### 7. Feature Engineering

Created four new features:

- FamilySize
- IsAlone
- AgeGroup
- Title

### 8. Export

Exported the cleaned dataset as:

```
cleaned_data.csv
```

---

## Project Structure

```
Titanic-Advanced-EDA-Feature-Engineering
│
├── Titanic_Data_Preprocessing.ipynb
├── cleaned_data.csv
├── requirements.txt
└── README.md
```

---

## Results

- Successfully handled missing values.
- Detected and treated outliers.
- Engineered four new predictive features.
- Produced a cleaned dataset suitable for machine learning.

---

## Future Improvements

- Feature Scaling
- Categorical Encoding
- Machine Learning Model Development
- Model Evaluation
- Hyperparameter Tuning
- Cross Validation

---

## Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
```

Install the dependencies using:

```bash
pip install -r requirements.txt
```

---

## How to Run

1. Clone the repository.

```bash
git clone https://github.com/returnzerovicky/Titanic-Advanced-EDA-Feature-Engineering.git
```

2. Open the notebook in Jupyter Notebook or Google Colab.

3. Run all cells sequentially.

4. The cleaned dataset will be generated as:

```
cleaned_data.csv
```

---

## Author

**Sharmila Rapeti**

GitHub: https://github.com/returnzerovicky
