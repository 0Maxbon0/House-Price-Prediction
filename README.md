# California House Price Prediction

This project is part of my training for the **GTC Machine Learning Internship Track**. The objective is to build a regression model that accurately predicts the median housing value in California districts based on a number of features from the 1990 census data.

The entire process, from data exploration to model evaluation, is documented in the accompanying Colab Notebook.

---

## 🚀 Project Overview

The project follows a standard machine learning workflow:

1.  **Data Exploration & Visualization:** Understanding the initial dataset, identifying correlations, and spotting potential issues like missing data and skewed distributions.
2.  **Data Cleaning & Preprocessing:** Handling missing values, transforming skewed numerical features using logarithms, and encoding categorical data (`ocean_proximity`) into a machine-readable format.
3.  **Feature Engineering:** Creating new, potentially more predictive features from existing ones, such as `bedroom_ratio` and `household_rooms`.
4.  **Model Training:** Building and training two different regression models to compare performance:
    * A baseline **Linear Regression** model.
    * A more advanced **Random Forest Regressor** model.
5.  **Model Evaluation:** Assessing the models' performance using R-squared (R²) and Root Mean Squared Error (RMSE) metrics to determine the best-performing model.
6.  **Feature Importance Analysis:** Analyzing the final model to understand which features were the most influential in predicting house prices.

---

## 📊 Results & Key Findings

After training and evaluation, the **Random Forest Regressor** was identified as the superior model.

* **Baseline Model (Linear Regression):** R² Score of ~67%
* **Final Model (Random Forest):** **R² Score of ~82%**

The final model's analysis revealed the key drivers of California house prices:
1.  **Median Income:** The most significant factor.
2.  **Proximity to the Ocean:** The `INLAND` feature was the second most important, indicating a high price premium for coastal properties.
3.  **Geographic Location:** `Longitude` and `Latitude` were highly influential, showing that the model learned specific price patterns for different regions.

---

## 📁 Repository Structure

* `Housing.ipynb`: The main Jupyter Notebook containing all the Python code, analysis, and step-by-step explanations for the entire project.
* `housing.csv`: The raw, unprocessed dataset used at the start of the project.
* `new_housing.csv`: The cleaned and preprocessed dataset with engineered features, ready for modeling.
* `README.md`: This file, providing an overview of the project.

---

## 🛠️ How to Run

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/0Maxbon0/House-Price-Prediction.git](https://github.com/0Maxbon0/House-Price-Prediction.git)
    ```
2.  **Navigate to the project directory:**
    ```bash
    cd House-Price-Prediction
    ```
3.  **Open the notebook:**
    Open the `Housing.ipynb` file in a Jupyter environment like Jupyter Notebook, JupyterLab, or Google Colab.
4.  **Run the cells:**
    Execute the cells sequentially to see the full analysis and model training process.

### Dependencies

The project primarily uses the following Python libraries:
* `pandas`
* `numpy`
* `matplotlib`
* `seaborn`
* `scikit-learn`
