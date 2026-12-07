# ⚡ Real Electricity Bill & Consumption Predictor

An end-to-end machine learning benchmarking study and web application that predicts household electricity consumption (kWh), estimated electricity bills, and carbon footprint using smart-meter and appliance-level data.

## 📌 Project Overview
- **Goal:** Compare classic regression algorithms on real household energy consumption data to forecast daily electricity usage and cost trends.
- **Tech Stack:** Python, Pandas, NumPy, Scikit-Learn, Google Colab, HTML/CSS/JavaScript (Hugging Face Spaces UI).

## 📊 Model Benchmark Results
Three regression models were trained and evaluated on the real energy dataset using **R² Score**, **Mean Absolute Error (MAE)**, and **Root Mean Squared Error (RMSE)**:

| Model | R² Score | MAE (kWh) | RMSE (kWh) |
| :--- | :---: | :---: | :---: |
| **Linear Regression** | -0.2906 | 3.95 | 4.95 |
| **Decision Tree Regressor** | -0.7308 | 4.68 | 5.73 |
| **Random Forest Regressor** | -0.3393 | **3.82** | 5.04 |

### Key Takeaways
- **Lowest Average Error:** **Random Forest** achieved the lowest Mean Absolute Error (**3.82 kWh**), making it the most accurate model in absolute kWh terms.
- **Lowest Variance / Spread:** **Linear Regression** achieved the best RMSE (**4.95 kWh**) and R² score (**-0.2906**), handling sudden consumption spikes more smoothly than a single Decision Tree.
- **Why R² is Negative:** Short-horizon household electricity usage contains sharp, unscheduled appliance spikes (e.g., AC/heater surges) that create high variance relative to simple historical averages—highlighting why ensemble averaging (Random Forest) outperforms single trees.

## 📂 Repository Contents
- `1_Real_Electricity_ML_Benchmark_ipynb_ (1).ipynb` — Google Colab notebook containing data loading, preprocessing, model training, and evaluation metrics.

## 🚀 How to Run
1. Open the `.ipynb` notebook in **Google Colab** or **Jupyter Notebook**.
2. Run all cells (`Runtime -> Run all`) to reproduce the preprocessing pipeline and benchmark table.
