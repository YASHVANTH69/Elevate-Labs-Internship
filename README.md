# Elevate Labs Internship - Data Analysis

A hands-on data analysis internship repository focused on learning how to move from raw data to meaningful conclusions using **Python and the data science ecosystem**.

This repository uses the **Titanic dataset** to practice the complete data analysis workflow: loading and inspecting data, cleaning and preprocessing it, exploring patterns, creating visualizations, and communicating insights.

## Learning Objectives

By the end of this internship, students should be able to:

- Import, inspect, and understand datasets.
- Identify missing values, duplicate records, and outliers.
- Clean and transform data for analysis.
- Create new features that add analytical value.
- Perform exploratory data analysis (EDA).
- Use summary statistics and group-based analysis to find patterns.
- Build clear visualizations with Matplotlib and Seaborn.
- Explain findings in terms of real-world questions and decisions.

## Tools and Technologies

- **Python** - Core programming language
- **NumPy** - Numerical operations and arrays
- **Pandas** - Data loading, cleaning, transformation, grouping, and analysis
- **Matplotlib** - Custom charts and plots
- **Seaborn** - Statistical visualizations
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

## Project Workflow

1. **Load the data** and understand the dataset structure.
2. **Inspect the data** using `head()`, `info()`, `describe()`, and shape attributes.
3. **Check data quality** for missing values and duplicate records.
4. **Clean and preprocess** columns that contain null or inconsistent values.
5. **Create features** that help reveal useful patterns.
6. **Explore variables** with summary statistics and grouped analysis.
7. **Visualize patterns** using appropriate Matplotlib and Seaborn charts.
8. **Interpret results** and turn observations into actionable insights.
9. **Document findings** clearly in the notebooks.

## Example Insights to Investigate

- Did passenger class affect survival chances?
- How did survival rates differ by sex?
- Did age or fare help explain survival patterns?
- Did passengers traveling with family or shared tickets behave differently?
- Which variables appear to be strongly associated with survival?

> The final README or notebook should explain findings in terms of evidence from the data, not merely report chart outputs.

## Repository Structure

```text
Elevate-Labs-Internship/
|-- TASK 1.ipynb
|-- TASK 2.ipynb
|-- .gitignore
|-- LICENSE
`-- README.md
```

## Dataset Setup

Place `Titanic-Dataset.csv` in the same directory as the notebooks or update the `pd.read_csv()` path in the notebook.

You can obtain the dataset from Kaggle or another Titanic dataset source and ensure that the filename matches the path used in the code.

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
pip install jupyter numpy pandas matplotlib seaborn
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

Open `TASK 1.ipynb` first, then continue with `TASK 2.ipynb`.

## Skills Developed

- Data cleaning and preprocessing
- Exploratory data analysis
- Feature engineering
- Statistical reasoning
- Data visualization
- Insight communication
- Python and Jupyter Notebook workflows

## Contributing

Contributions are welcome. Interns can improve the notebooks by:

- Improving missing-value handling.
- Removing or explaining outliers consistently.
- Adding clear Markdown explanations between code sections.
- Creating more informative visualizations.
- Summarizing findings and limitations.
- Keeping outputs, code comments, and notebook structure easy to follow.

For substantial changes, create a branch and open a pull request.

## License

This project is licensed under the terms included in the [LICENSE](LICENSE) file.
