# Elevate Labs Internship - Data Analysis

A hands-on data analysis internship repository focused on learning how to move from raw data to meaningful conclusions using **Python and the data science ecosystem**.

This repository uses real-world datasets, including the **Titanic dataset** and a **2020 weather dataset**, to practice the complete data analysis workflow: loading and inspecting data, cleaning and preprocessing it, exploring patterns, creating visualizations, building regression models, and communicating insights.

## Learning Objectives

By the end of this internship, students should be able to:

- Import, inspect, and understand datasets.
- Identify missing values, duplicate records, and outliers.
- Clean and transform data for analysis.
- Create new features that add analytical value.
- Perform exploratory data analysis (EDA).
- Use summary statistics and group-based analysis to find patterns.
- Build clear visualizations with Matplotlib and Seaborn.
- Prepare data and train machine learning regression models.
- Evaluate models using common performance metrics.
- Explain findings and model results in terms of real-world questions and decisions.

## Tools and Technologies

- **Python** - Core programming language
- **NumPy** - Numerical operations and arrays
- **Pandas** - Data loading, cleaning, transformation, grouping, and analysis
- **Matplotlib** - Custom charts and plots
- **Seaborn** - Statistical visualizations
- **Scikit-learn** - Train-test splitting, linear regression, and model evaluation
- **Jupyter Notebook** - Interactive data analysis and documentation

## Main Tasks

### Task 1: Data Cleaning and Preprocessing

`TASK 1.ipynb` demonstrates the first stage of the data analysis process:

- Loading the Titanic dataset with Pandas.
- Reviewing rows, columns, data types, and summary statistics.
- Identifying missing values.
- Handling missing values in columns such as `Age`, `Cabin`, and `Embarked`.
- Creating new features such as cabin deck, cabin count, and ticket group size.
- Exploring individual variables and relationships.
- Detecting and handling outliers, including fare values.

**Key preprocessing concepts covered:**

- Missing-value analysis
- Feature engineering
- Data types and categories
- Outlier detection
- Data transformation
- Data quality checks

### Task 2: Exploratory Data Analysis and Visualization

`TASK 2.ipynb` focuses on understanding patterns and extracting insights:

- Generating summary statistics.
- Examining survival counts.
- Comparing survival outcomes across sex and passenger class.
- Using the Pandas `groupby()` operation for segmented analysis.
- Counting shared tickets and studying passenger groups.
- Encoding categorical data for correlation analysis.
- Calculating Pearson and Spearman correlations.
- Visualizing distributions and relationships with histograms and box plots.

**Key EDA concepts covered:**

- Descriptive statistics
- Frequency and value counts
- Distribution analysis
- Categorical comparisons
- Correlation analysis
- Statistical and visual interpretation

### Task 3: Linear Regression and Model Evaluation

`TASK 3.ipynb` applies data preparation and regression techniques to the `2020.csv` weather dataset:

- Loading the 2020 weather data with Pandas.
- Reviewing dataset shape, descriptive statistics, and missing values.
- Checking null values in columns such as `temp` and `prcp`.
- Converting the `time` column into a Pandas datetime column named `Date`.
- Grouping hourly or recorded weather observations by date.
- Calculating daily average temperature, dew point, and humidity.
- Calculating total daily precipitation.
- Creating a `days_since_start` feature based on the earliest date in the dataset.
- Selecting weather features for a multiple linear regression model.
- Splitting the data into training and testing sets using `train_test_split()`.
- Training a scikit-learn `LinearRegression` model.
- Generating predictions on the test set.
- Evaluating model performance with:
  - Mean Absolute Error (MAE)
  - Mean Squared Error (MSE)
  - R-squared (`R2`) score
- Building a separate simple linear regression between dew point (`dwpt`) and temperature (`temp`).
- Visualizing observed data with a scatter plot and plotting the fitted regression line.

**Key modeling concepts covered:**

- Date conversion and time-based grouping
- Daily weather aggregation
- Feature selection and feature engineering
- Train-test splitting
- Linear regression
- Simple and multiple regression
- Model prediction
- MAE, MSE, and R-squared evaluation
- Regression visualization and interpretation

### Task 4: Logistic Regression for Binary Classification

`TASK 4.ipynb` applies logistic regression to the breast cancer diagnostic dataset:

- Loading the data into a Pandas DataFrame.
- Reviewing dataset shape, descriptive statistics, and diagnosis counts.
- Separating benign and malignant observations for analysis.
- Comparing feature statistics across diagnosis groups.
- Encoding the `diagnosis` column as a binary target (`B=0`, `M=1`).
- Removing non-feature columns from the predictor set.
- Splitting the data into training and testing sets.
- Standardizing features with `StandardScaler`.
- Training a scikit-learn `LogisticRegression` model.
- Generating predictions on the test set.
- Evaluating performance with accuracy, a confusion matrix, and a classification report.

**Key classification concepts covered:**

- Binary target encoding
- Feature selection
- Train-test splitting
- Feature scaling
- Logistic regression
- Prediction
- Accuracy and classification metrics
- Confusion matrix interpretation

## Project Workflow

1. **Load the data** and understand the dataset structure.
2. **Inspect the data** using `head()`, `info()`, `describe()`, and shape attributes.
3. **Check data quality** for missing values and duplicate records.
4. **Clean and preprocess** columns that contain null or inconsistent values.
5. **Create features** that help reveal useful patterns.
6. **Explore variables** with summary statistics and grouped analysis.
7. **Visualize patterns** using appropriate Matplotlib and Seaborn charts.
8. **Prepare time-based features** and aggregate records for modeling.
9. **Split data**, train a regression model, and generate predictions.
10. **Evaluate model performance** using MAE, MSE, and R-squared.
11. **Interpret results** and turn observations into actionable insights.
12. **Document findings** clearly in the notebooks.

## Example Insights to Investigate

- Did passenger class affect survival chances?
- How did survival rates differ by sex?
- Did age or fare help explain survival patterns?
- Did passengers traveling with family or shared tickets behave differently?
- Which variables appear to be strongly associated with survival?
- How accurately can dew point, humidity, precipitation, and time predict temperature?
- How strongly does dew point alone relate to temperature?
- How accurately can a logistic regression model classify benign and malignant diagnoses?
- Which tumor features contribute most to the model's predictions?

> The final README or notebook should explain findings in terms of evidence from the data, not merely report chart outputs.

## Repository Structure

```text
Elevate-Labs-Internship/
|-- TASK 1.ipynb
|-- TASK 2.ipynb
|-- TASK 3.ipynb
|-- TASK 4.ipynb
|-- 2020.csv
|-- .gitignore
|-- LICENSE
`-- README.md
```

## Dataset Setup

Place `Titanic-Dataset.csv` in the same directory as the Task 1 and Task 2 notebooks, or update the `pd.read_csv()` path in those notebooks.

Place `2020.csv` in the same directory as `TASK 3.ipynb`, or update the notebook's `pd.read_csv()` path.

Place `data.csv` in the same directory as `TASK 4.ipynb`, or update the notebook's `pd.read_csv()` path.

The datasets can be obtained from Kaggle or other suitable sources. Ensure that the filenames match the paths used in the notebook code.

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YASHVANTH69/Elevate-Labs-Internship.git
cd Elevate-Labs-Internship
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Activate it on macOS or Linux:

```bash
source .venv/bin/activate
```

### 3. Install the required libraries

```bash
pip install jupyter numpy pandas matplotlib seaborn scikit-learn
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

Open `TASK 1.ipynb`, continue with `TASK 2.ipynb`, `TASK 3.ipynb`, and then `TASK 4.ipynb`.

## Skills Developed

- Data cleaning and preprocessing
- Exploratory data analysis
- Feature engineering
- Statistical reasoning
- Data visualization
- Insight communication
- Python and Jupyter Notebook workflows
- Linear regression modeling
- Model training and evaluation
- Time-based data aggregation
- Binary classification
- Logistic regression
- Feature scaling
- Classification metrics

## Contributing

Contributions are welcome. Interns can improve the notebooks by:

- Improving missing-value handling.
- Removing or explaining outliers consistently.
- Adding clear Markdown explanations between code sections.
- Creating more informative visualizations.
- Summarizing findings and limitations.
- Keeping outputs, code comments, and notebook structure easy to follow.
- Comparing multiple regression techniques and tuning model features.

For substantial changes, create a branch and open a pull request.

## License

This project is licensed under the terms included in the [LICENSE](LICENSE) file.
