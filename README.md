# 🏡 AI & Machine Learning – Task 2
## House Price Prediction using Machine Learning

### 📌 Project Overview
This project focuses on predicting median house prices using the California Housing Dataset. Three different Machine Learning regression algorithms are trained and evaluated to identify the best-performing model.

### 🎯 Project Objectives
- Understand feature engineering and feature scaling.
- Train multiple regression models.
- Evaluate model performance.
- Compare different Machine Learning algorithms.
- Identify the best-performing model.

### 📊 Dataset
**California Housing Dataset**

The dataset contains housing-related information from California.

**Input Features:**
- Median Income
- House Age
- Average Rooms
- Average Bedrooms
- Population
- Average Occupancy
- Latitude
- Longitude

**Target Variable:** Median House Value (`HousePrice`).

### 🛠️ Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

### 🤖 Machine Learning Algorithms
1. Linear Regression
2. Ridge Regression
3. Decision Tree Regressor

### ⚙️ Project Workflow
1. Import required libraries.
2. Load the California Housing Dataset.
3. Separate input features and target variable.
4. Split the dataset into training and testing sets.
5. Apply feature scaling using StandardScaler.
6. Train three regression models.
7. Generate predictions.
8. Evaluate models using RMSE and R².
9. Visualize actual versus predicted house prices.
10. Compare model performance.

### 📈 Model Performance Results

| Model | RMSE | R² Score |
|---|---:|---:|
| Linear Regression | 0.745581 | 0.575788 |
| Ridge Regression | 0.745557 | 0.575816 |
| Decision Tree | 0.703033 | 0.622823 |

### 🏆 Best Performing Model
The Decision Tree Regressor achieved the best performance among the three tested models.

- RMSE: 0.703033
- R² Score: 0.622823

It achieved the lowest RMSE and highest R² score.

### 📝 Conclusion
This project demonstrates how Machine Learning regression algorithms can be used for house price prediction.

After training and evaluating three different models, the Decision Tree Regressor performed best on the test dataset.

The project provided practical experience in data preprocessing, feature scaling, model training, evaluation, and visualization.

### 📂 Project Files
- `AI_ML_Task2_Model_Comparison.ipynb` – Complete Python implementation.
- `AI_ML_Task2_Project_Report_Completed.pdf` – Project report.
- `model_comparison_results.csv` – Model evaluation results.

### 👨‍💻 Author
**Your Name**

AI & Machine Learning Project – Task 2.
