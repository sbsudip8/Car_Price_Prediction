Car Price Prediction using Machine Learning
📌 Project Overview

Car Price Prediction is a Machine Learning project that predicts the selling price of a used car based on various features such as manufacturing year, fuel type, kilometers driven, and transmission type.

The main objective of this project is to build a regression model that can estimate the market price of a car accurately.

This project includes:

Data Preprocessing
Exploratory Data Analysis (EDA)
Feature Engineering
Regression Model Training
Model Evaluation
📂 Dataset Information

The dataset contains details of used cars and their selling prices.

Features
Year → Manufacturing year of the car
Present_Price → Current showroom price
Driven_kms → Total kilometers driven
Fuel_Type → Petrol/Diesel/CNG
Selling_type → Dealer/Individual
Transmission → Manual/Automatic
Owner → Number of previous owners
Target Variable
Selling_Price → Selling price of the car
🛠 Technologies Used
Python
NumPy
Pandas
Matplotlib
Seaborn
Scikit-learn
📊 Project Workflow
1. Import Libraries

Required Python libraries are imported.

2. Load Dataset

Dataset is loaded using Pandas.

3. Data Preprocessing
Checking missing values
Encoding categorical data
Feature selection
Data cleaning
4. Exploratory Data Analysis

Visualization techniques are used to analyze:

Car price distribution
Correlation between features
Impact of fuel type and transmission on price
5. Feature Engineering

Additional features such as car age are created for better prediction.

6. Train-Test Split

Dataset is divided into:

Training Data
Testing Data
7. Model Training

Regression algorithms used:

Linear Regression
Random Forest Regressor
8. Model Evaluation

Performance is evaluated using:

Mean Absolute Error (MAE)
Mean Squared Error (MSE)
R² Score
📈 Output

The trained model predicts the estimated selling price of a car.

Example:

Input:
Year = 2018
Present Price = 7.5
Driven kms = 35000
Fuel Type = Petrol
Transmission = Manual

Predicted Selling Price:
5.8 Lakhs
▶️ How to Run the Project
Step 1: Clone Repository
git clone <repository-link>
Step 2: Install Dependencies
pip install pandas numpy matplotlib seaborn scikit-learn
Step 3: Run the Program
python car_price_prediction.py
📷 Sample Visualizations
Correlation Heatmap
Car Price Distribution Plot
Fuel Type vs Selling Price
Actual vs Predicted Price Graph
🎯 Future Improvements
Use advanced boosting algorithms like XGBoost
Add real-time prediction interface
Deploy using Flask or Streamlit
Improve accuracy with larger datasets
