# Predicting Apartment Noise Levels using Machine Learning

This project applies **predictive analytics and machine learning** to estimate apartment noise levels based on building layouts, environmental connectivity, and view-related features.  
It provides a scalable and cost-efficient approach for **urban planning and real estate analytics** where traditional acoustic measurement is expensive or unavailable.

---

## 📘 Project Overview
Urban noise pollution significantly impacts property desirability and public health.  
Using a dataset of **275,826 rooms across 42,207 apartments in 3,093 buildings** (Swiss Dwellings, Archilyse AG), this project builds regression models to predict overall residential noise levels.

---

## 🧮 Methodology
- **Data Preprocessing**
  - Aggregated room-level to apartment-level features
  - Feature selection (17 key predictors)
  - Missing value treatment and noise target construction
- **Models Evaluated**
  - Linear Regression, Ridge Regression
  - Random Forest
  - XGBoost (best performer)
  - Multilayer Perceptron (MLP)
  - Ensemble averaging
- **Evaluation Metric:** Root Mean Squared Error (RMSE)

---

## 🏆 Results
| Model | Test RMSE | R² | Key Insights |
|-------|------------|----|--------------|
| XGBoost (Tuned) | **8.29** | **0.36** | Best accuracy and generalisation |
| Random Forest | 13.73 | 0.21 | Stable but less accurate |
| MLP | 14.19 | 0.16 | Underperformed on structured data |
| Ensemble | 8.31 | 0.38 | Slight gain over XGBoost |

**Feature Importance:** Primary street view, building view, and sky visibility were top predictors of apartment noise.

---

## 🧠 Key Learnings
- Ensemble and tree-based models outperform deep learning for structured tabular data.
- Model interpretability is crucial for decision-making in urban analytics.
- Area-weighted aggregation and regularisation improve scalability and generalisation.

---

## 🛠️ Tech Stack
- **Python** (Pandas, NumPy, Scikit-Learn, XGBoost)
- **Jupyter Notebook**
- **Matplotlib / Seaborn** for EDA and visualisation

---

## 📚 Context
Developed as part of the **UCL MSc Business Analytics – MSIN0097 Predictive Analytics** module (Individual Coursework).

---

## 🧑‍💻 Author
**Jesselyn Lastantini**  
*MSc Business Analytics, University College London (2024–2025)*  
