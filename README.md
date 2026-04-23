#  House Price Prediction using Regression

##  Objective
The objective of this project is to apply regression algorithms to predict **house prices**, which are continuous values, using various features like bedrooms, bathrooms, area, and location.

---

##  Dataset
- **Dataset Name:** House Sales Prediction  
- **Source:** Kaggle  
- **Link:** https://www.kaggle.com/datasets/harlfoxem/housesalesprediction  

### Features:
- Bedrooms, Bathrooms
- Square Footage (living, lot)
- Floors, Condition, Grade
- Location (latitude, longitude)
- Target Variable: **Price**

---

##  Data Loading and Preprocessing

### Steps:
- Loaded dataset using **Pandas**
- Checked for missing values using `df.isnull().sum()`
- Dropped unnecessary columns:
  - `id` (identifier)
  - `date` (not useful for prediction)
- Handled missing values using mean imputation
- Removed duplicate rows
- Handled outliers using **IQR method**
- Applied **StandardScaler** for feature scaling

### Explanation:
- Cleaning ensures better data quality  
- Scaling helps improve model performance  
- Outlier removal reduces noise in the dataset  

---

##  Exploratory Data Analysis (EDA)

### Visualizations Used:
-  Histogram → Understand data distribution  
-  Scatter Plot → Relationship between features and price  
-  Boxplot → Detect outliers  
-  Heatmap → Feature correlation  

### Key Insights:
- Most features are **right-skewed**
- Strong correlation:
  - `sqft_living`, `grade`, `sqft_above` with price
- Moderate correlation:
  - `bathrooms`, `bedrooms`
- Weak correlation:
  - `sqft_lot`, `condition`
- Presence of **outliers**
- Location features influence price

---

##  Model Building

### 1. Linear Regression
**How it works:**
- Finds a linear relationship between features and target  

**Why suitable:**
- Simple baseline model  
- Fast and easy to interpret  

---

### 2. Decision Tree Regressor
**How it works:**
- Splits data into branches based on conditions  

**Why suitable:**
- Handles non-linear relationships  
- Easy to visualize  

---

### 3. Random Forest Regressor
**How it works:**
- Combines multiple decision trees  
- Uses ensemble learning  

**Why suitable:**
- Reduces overfitting  
- Gives better accuracy  

---

##  Model Evaluation

### Metrics Used:
- **MAE (Mean Absolute Error)** → Average error  
- **MSE (Mean Squared Error)** → Penalizes large errors  
- **R² Score** → Model accuracy  

---

##  Results

| Model              | Performance |
|--------------------|------------|
| Linear Regression  | Low        |
| Decision Tree      | Medium     |
| Random Forest      | Best       |

---

##  Conclusion

- **Random Forest Regressor** is the best model  
- It achieved:
  - Lowest MAE and MSE  
  - Highest R² score (~0.85)  

 It captures complex patterns and provides accurate predictions.

---

##  Future Improvements
- Hyperparameter tuning  
- Feature selection  
- Use advanced models (XGBoost)  
- Deploy using Streamlit  

---

