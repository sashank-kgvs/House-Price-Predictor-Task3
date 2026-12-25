# 🏡 House Price Prediction | Machine Learning

### Model Validation, Overfitting Analysis & Hyperparameter Tuning
**Artificial Intelligence & Machine Learning Internship | Task 3 | Maincrafts**

---

## 🚀 Overview

Building a machine learning model is only the beginning. The real challenge is ensuring that it performs well on data it has never encountered.

This project focuses on **House Price Prediction using Machine Learning**, with particular attention to model validation, overfitting detection, cross-validation, and hyperparameter optimization.

Three regression approaches were evaluated, and GridSearchCV was used to optimize the Decision Tree Regressor.

**Final Result:** The optimized Decision Tree achieved a testing RMSE of **0.6349** and testing R² of **0.6924**.

## ✨ Key Highlights

- Implemented Linear Regression, Ridge Regression, and Decision Tree Regression.
- Identified severe overfitting in the original Decision Tree.
- Applied 5-Fold Cross-Validation.
- Optimized model parameters using GridSearchCV.
- Compared training and testing performance.
- Improved Decision Tree testing RMSE by approximately **9.68%**.
- Saved and verified the final model using Joblib.

## 🎯 Project Objectives

- Analyze overfitting and underfitting.
- Evaluate training and testing performance.
- Implement K-Fold Cross-Validation.
- Optimize hyperparameters using GridSearchCV.
- Evaluate models using RMSE and R².
- Select the best-performing model based on generalization.

## 📊 Dataset

**California Housing Dataset**

Obtained using Scikit-learn's `fetch_california_housing()` function.

| Dataset Property | Details |
|---|---|
| Total Records | 20,640 |
| Input Features | 8 |
| Target Variable | MedHouseVal |
| Training Samples | 16,512 |
| Testing Samples | 4,128 |
| Missing Values | 0 |
| Train-Test Split | 80:20 |

The target variable represents median house values in units of $100,000.

## 🧠 Machine Learning Models

| Model | Purpose |
|---|---|
| Linear Regression | Baseline regression |
| Ridge Regression | Regularized regression |
| Decision Tree Regressor | Nonlinear prediction |
| Optimized Decision Tree | Final tuned model |

## ⚙️ Hyperparameter Optimization

GridSearchCV was applied to the Decision Tree Regressor.

**Parameters explored:**

```python
param_grid = {
    "max_depth": [5, 10, 15, 20, None],
    "min_samples_split": [2, 5, 10, 20]
}
```

**Best Configuration:**

| Parameter | Selected Value |
|---|---|
| max_depth | 10 |
| min_samples_split | 20 |
| Cross-Validation Folds | 5 |
| Best GridSearchCV RMSE | 0.6409 |
| Parameter Combinations | 20 |
| Total Model Fits | 100 |

## 🏆 Model Performance Comparison

| Model | Training RMSE | Testing RMSE | Training R² | Testing R² |
|---|---:|---:|---:|---:|
| Linear Regression | 0.7197 | 0.7456 | 0.6126 | 0.5758 |
| Ridge Regression | 0.7197 | 0.7456 | 0.6126 | 0.5758 |
| Original Decision Tree | 0.0000 | 0.7030 | 1.0000 | 0.6228 |
| **Optimized Decision Tree** | **0.4929** | **0.6349** | **0.8183** | **0.6924** |

### 📈 Optimization Results

| Metric | Original Decision Tree | Optimized Decision Tree |
|---|---:|---:|
| Testing RMSE | 0.7030 | **0.6349** |
| Testing R² | 0.6228 | **0.6924** |

The optimized model achieved:

- Approximately **9.68% reduction in testing RMSE**.
- Improved testing R² from 0.6228 to 0.6924.
- Better balance between training and testing performance.
- Reduced overfitting compared with the original Decision Tree.

## 🔍 Cross-Validation Results

Five-fold cross-validation was used to evaluate baseline model stability.

| Model | Mean CV RMSE | Standard Deviation |
|---|---:|---:|
| Linear Regression | 0.7205 | 0.0139 |
| Ridge Regression | 0.7205 | 0.0139 |
| Decision Tree | 0.7330 | 0.0269 |

## 📸 Project Visualizations

### 1. Overfitting Analysis

![Overfitting Analysis](plots/overfitting_analysis.png)

### 2. Cross-Validation Results

![Cross Validation Results](plots/cross_validation_results.png)

### 3. Hyperparameter Comparison

![Hyperparameter Comparison](plots/hyperparameter_comparison.png)

### 4. Final Model Comparison

![Final Model Comparison](plots/final_model_comparison.png)

### 5. Actual vs Predicted Values

![Actual vs Predicted](plots/actual_vs_predicted.png)

## 🛠️ Technology Stack

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## 📁 Project Structure

```text
House_Price_Predictor_Task3/
│
├── AI_ML_Task3_Model_Validation_Tuning.ipynb
│
├── model/
│   └── best_house_price_model.joblib
│
├── plots/
│   ├── overfitting_analysis.png
│   ├── cross_validation_results.png
│   ├── hyperparameter_comparison.png
│   ├── final_model_comparison.png
│   └── actual_vs_predicted.png
│
├── reports/
│   ├── Task3_Technical_Report.pdf
│
└── README.md
```

## 💻 Installation & Execution

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd House_Price_Predictor_Task3
```

**3. Install dependencies**

```bash
pip install numpy pandas matplotlib seaborn scikit-learn joblib jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open `AI_ML_Task3_Model_Validation_Tuning.ipynb` and execute the cells.

*Note: An internet connection may be required for the initial California Housing dataset download.*

## 📦 Load the Trained Model

The optimized model is saved using Joblib.

```python
import joblib

model = joblib.load(
    "model/best_house_price_model.joblib"
)

print("Model loaded successfully!")
print(model)
```

## 🧩 Skills Demonstrated

- Regression Modeling
- Data Analysis and Preprocessing
- Overfitting Detection
- Model Validation
- Cross-Validation
- Hyperparameter Optimization
- GridSearchCV
- Performance Evaluation
- Model Comparison
- Model Serialization

## 🔮 Future Improvements

- Experiment with Random Forest and Gradient Boosting.
- Explore additional hyperparameter combinations.
- Investigate feature importance.
- Evaluate additional validation strategies.
- Develop an interactive house price prediction application.



⭐ If you find this project interesting, consider giving the repository a star!

**Project:** House Price Prediction  
**Internship:** Maincrafts AI/ML Internship  
**Task:** Task 3 | Model Validation & Hyperparameter Tuning
