# California Housing Price Prediction using Linear Regression

## Project Overview
This project uses the California Housing dataset from scikit-learn to build a Machine Learning model that predicts housing prices using **Linear Regression**.

The project demonstrates the complete ML workflow including:
- Data loading
- Data preprocessing
- Exploratory Data Analysis (EDA)
- Feature scaling
- Model training
- Prediction
- Model evaluation

---

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## Dataset
The dataset used in this project is the **California Housing Dataset** provided by scikit-learn.

Features include:
- Median Income
- House Age
- Average Rooms
- Average Bedrooms
- Population
- Average Occupancy
- Latitude
- Longitude

Target:
- Median House Value

Dataset Source:
https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html

---

## Machine Learning Workflow

### 1. Import Libraries
Imported all required Python libraries for:
- Data handling
- Visualization
- Model building
- Evaluation

### 2. Load Dataset
Loaded the California Housing dataset using:
```python
from sklearn.datasets import fetch_california_housing
