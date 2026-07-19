# 🛒 Amazon Product Sales Analysis

A complete **Data Science project** that performs statistical analysis, data cleaning, exploratory data analysis (EDA), visualization, outlier detection, machine learning, and statistical testing on an Amazon product sales dataset using Python.

---

## 📌 Project Overview

This project analyzes an Amazon Products Sales dataset to discover insights about product pricing, ratings, reviews, discounts, and sales performance.

The project follows the complete Data Science workflow:

- Data Loading
- Statistical Analysis
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- Outlier Detection & Handling
- Machine Learning (Linear Regression)
- Statistical Hypothesis Testing

---

## 📂 Dataset

**Dataset Name**

`amazon_products_sales_data_cleaned.csv`

### Dataset Information

- **Rows:** 42,675
- **Columns:** 17

The dataset contains information such as:

- Product Rating
- Total Reviews
- Original Price
- Discounted Price
- Discount Percentage
- Product Category
- Best Seller Status
- Sponsored Status
- Coupon Availability
- Monthly Purchases

---

# 🛠 Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn

---

# 📚 Project Workflow

## Step 1 — Import Libraries

Required Python libraries are imported for:

- Data manipulation
- Statistical analysis
- Visualization
- Machine Learning

Libraries used include:

- pandas
- numpy
- matplotlib
- seaborn
- scipy
- sklearn

---

## Step 2 — Load Dataset

The dataset is loaded from Google Drive into a Pandas DataFrame.

Basic information displayed includes:

- Number of rows
- Number of columns
- Preview of the dataset

---

## Step 3 — Statistical Analysis

Initial exploration of the dataset includes:

- Dataset Shape
- Column Names
- Data Types
- Dataset Information
- Descriptive Statistics
- Missing Values Analysis
- Duplicate Records Detection

A Missing Values Bar Chart is also generated.

---

## Step 4 — Data Cleaning

Data preprocessing includes:

- Removing duplicate rows
- Encoding categorical features into binary values
- Creating flags for:
  - Sponsored Products
  - Best Seller Products
  - Coupon Availability

This prepares the dataset for analysis and machine learning.

---

## Step 5 — Exploratory Data Analysis (EDA)

EDA includes:

### Central Tendency

- Mean
- Median
- Mode

### Spread

- Standard Deviation
- Variance

### Correlation Matrix

Shows relationships among numerical features.

### Covariance Matrix

Measures directional relationships between variables.

### Category Analysis

- Products per Category
- Average Rating by Category
- Average Discounted Price by Category

---

# 📊 Visualizations

The project includes multiple visualizations:

### 1. Discounted Price Distribution

Histogram with KDE showing product price distribution.

---

### 2. Original Price vs Discounted Price

Scatter plot illustrating pricing relationships.

---

### 3. Correlation Heatmap

Displays correlation between important numerical variables.

---

### 4. Top Product Categories

Horizontal bar chart showing the most common product categories.

---

### 5. Average Rating by Category

Compares average ratings across categories.

---

### 6. Rating vs Reviews

Scatter plot showing the relationship between ratings and customer reviews.

---

### 7. Pair Plot

Visualizes relationships among important numerical features.

---

# 📦 Outlier Detection

Outliers are identified using the **Interquartile Range (IQR)** method.

The project includes:

- Boxplots before outlier removal
- IQR calculation
- Outlier removal
- Boxplots after cleaning

This improves data quality for machine learning.

---

# 🤖 Machine Learning

A **Linear Regression** model is developed to predict:

> **Original Product Price**

### Features Used

- Product Rating
- Total Reviews
- Purchased Last Month
- Discounted Price
- Discount Percentage
- Best Seller Flag
- Sponsored Flag
- Coupon Flag

---

## Model Evaluation

The model is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

An **Actual vs Predicted** scatter plot is also generated.

---

# 🔬 Statistical Testing

The project performs an **Independent T-Test** to compare product ratings between:

- Best Seller Products
- Non-Best Seller Products

This helps determine whether the difference in ratings is statistically significant.

---

# 📈 Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis
- Statistical Analysis
- Data Visualization
- Correlation Analysis
- Outlier Detection
- Feature Engineering
- Linear Regression
- Model Evaluation
- Hypothesis Testing

---

# 📁 Project Structure

```
Amazon_Product_Sales_Analysis.ipynb
README.md
amazon_products_sales_data_cleaned.csv
```

---

# 🚀 How to Run

1. Clone this repository.

```bash
git clone <repository-url>
```

2. Open the notebook in **Google Colab** or **Jupyter Notebook**.

3. Install the required libraries if needed.

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn
```

4. Update the dataset path.

5. Run all notebook cells sequentially.

---

# 📌 Learning Outcomes

Through this project, the following concepts were applied:

- Data preprocessing
- Data visualization
- Statistical analysis
- Exploratory data analysis
- Feature engineering
- Machine learning with Linear Regression
- Model performance evaluation
- Statistical hypothesis testing

---

# 📜 Conclusion

This project demonstrates a complete end-to-end Data Science workflow using a real-world Amazon products dataset. It includes data preprocessing, statistical analysis, exploratory data analysis, visualization, outlier handling, predictive modeling, and hypothesis testing to extract meaningful business insights and build a regression model for price prediction.

---

## 👨‍💻 Author

**Ansh Agarwal**

B.Tech Computer Science Engineering (CSE)

Data Science Semester Project
