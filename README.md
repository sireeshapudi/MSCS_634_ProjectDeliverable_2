# MSCS_634_ProjectDeliverable_2

## Regression Modeling and Performance Evaluation


# Project Overview

This project focuses on developing regression models to predict Airbnb listing prices using the cleaned New York City Airbnb dataset created during Project Deliverable 1.

The project applies feature engineering, data preprocessing, multiple regression techniques, model evaluation metrics, and cross-validation to identify the model that best predicts listing prices.

---

# Dataset

Dataset Used:

**cleaned_nyc_airbnb.csv**

Target Variable:

**Price**

Number of Records:

48,000+ Airbnb listings

The dataset includes numerical and categorical variables describing Airbnb properties throughout New York City.

---

# Feature Engineering

The following preprocessing techniques were performed before model training:

- Selected relevant predictor variables
- One-Hot Encoding for categorical features
- Standardization of numerical variables
- Train/Test split
- Pipeline-based preprocessing

Predictor variables include:

- Room Type
- Borough
- Minimum Nights
- Number of Reviews
- Reviews per Month
- Host Listing Count
- Availability
- Latitude
- Longitude

---

# Regression Models

Three regression models were developed:

1. Linear Regression
2. Ridge Regression
3. Lasso Regression

Each model predicts Airbnb listing prices using the engineered feature set.

---

# Model Evaluation

The models were evaluated using:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

Five-fold Cross Validation was also performed to evaluate each model's ability to generalize to unseen data.

---

# Visualizations

The notebook includes:

- Actual vs Predicted Prices
- Residual Plot
- Residual Distribution
- Error Distribution
- Feature Coefficients
- Model Comparison Charts
- Cross Validation Comparison
- Error Metric Comparison

---

# Results

The regression models demonstrated the ability to predict Airbnb listing prices using both numerical and categorical variables.

Regularization techniques produced competitive prediction accuracy while reducing the risk of overfitting.

Cross-validation confirmed that the selected model generalized well across multiple subsets of the dataset.

The analysis also showed that location, room type, availability, minimum nights, and review activity contribute significantly to Airbnb pricing.

---

# Challenges Encountered

### Feature Encoding

Categorical variables required conversion before model training.

**Solution**

One-Hot Encoding was applied using Scikit-learn's ColumnTransformer.

---

### Different Feature Scales

Numerical variables had significantly different ranges.

**Solution**

StandardScaler normalized numerical features before regression.

---

### Model Generalization

A model performing well on test data may not generalize to unseen data.

**Solution**

Five-fold Cross Validation was used to evaluate model robustness.

---

### Model Comparison

Different regression models produce different prediction accuracy.

**Solution**

Performance metrics were compared using tables and visualizations.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---


# Running the Notebook

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Then:

1. Open the notebook.
2. Ensure the cleaned dataset is in the same folder.
3. Run every notebook cell sequentially.
4. Review the generated visualizations and exported comparison file.

---

# Future Improvements

Future work could improve prediction accuracy by:

- Hyperparameter tuning
- Elastic Net Regression
- Random Forest Regression
- Gradient Boosting Regression
- XGBoost Regression
- Log transformation of price
- Additional feature engineering

---

# Conclusion

This deliverable successfully developed and evaluated multiple regression models for predicting Airbnb listing prices.

The project demonstrated the complete regression modeling workflow, including preprocessing, feature engineering, model training, performance evaluation, visualization, and cross-validation.

The resulting models provide valuable insights into the factors that influence Airbnb pricing and establish a strong foundation for future predictive analytics projects.