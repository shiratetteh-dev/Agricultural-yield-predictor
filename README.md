# 🌾 Agricultural Crop Yield Predictor
### Predicting Standard Crop Yield Using Machine Learning

---

## 📋 Project Overview
This project analyses farm survey data from the Maji Ndogo 
agricultural dataset to predict standard crop yields using 
various machine learning models. The goal is to help farmers 
and agricultural planners make data-driven decisions about 
crop management.

---

## 📊 Dataset
- **Source:** Maji Ndogo Farm Survey Database
- **Size:** 5,000+ farm records
- **Features:** Temperature, Rainfall, Soil Fertility, 
  pH levels, Pollution levels, Plot Size, Annual Yield
- **Target Variable:** Standard Yield

---

## 🔍 Project Workflow
1. **Data Exploration** — Understanding dataset structure 
   and statistics
2. **Data Visualization** — Identifying patterns and 
   relationships
3. **Correlation Analysis** — Heatmap of feature 
   relationships
4. **Model Building** — Training 5 different ML models
5. **Model Comparison** — Evaluating performance metrics
6. **Business Insights** — Actionable recommendations
7. **Model Deployment** — Saving best model with Pickle

---

## 🤖 Models Used & Results

| Model | R² Score | MSE | RMSE |
|-------|----------|-----|------|
| **Linear Regression** | **0.6185** ✅ | 0.0051 | 0.0713 |
| Ridge Regression | 0.6182 | 0.0051 | 0.0713 |
| LASSO Regression | 0.5291 | 0.0063 | 0.0792 |
| Decision Tree | 0.3974 | 0.0080 | 0.0896 |
| Random Forest | 0.4245 | 0.0077 | 0.0876 |

**Winner: Linear Regression** with R² = 0.6185

---

## 💡 Key Findings
- Linear Regression outperformed all complex models
- Confirms predominantly **linear relationships** in the data
- Ridge regularisation showed minimal improvement over 
  base Linear Regression (difference of only 0.0003)
- LASSO's lower performance confirms all features 
  contribute meaningfully — none should be removed
- Tree-based models underperformed — confirming linear 
  data structure

---

## 🛠️ Tools & Technologies
- **Language:** Python 3
- **Libraries:** 
  - Pandas & NumPy (Data manipulation)
  - Matplotlib & Seaborn (Visualization)
  - Scikit-learn (Machine Learning)
  - SQLAlchemy (Database connection)
  - Pickle (Model saving)
- **Environment:** Google Colab / Jupyter Notebook

---

## 📁 Project Structure
Agricultural_Yield_Predictor/
│
├── Agricultural_Yield_Predictor.ipynb  ← Main notebook
├── crop_yield_predictor.pkl            ← Saved model
├── README.md                           ← This file
└── data/
└── Maji_Ndogo_farm_survey_small.db ← Dataset
---

## 🚀 How To Run This Project
1. Clone the repository
```bash
git clone https://github.com/[your-username]/Agricultural-Yield-Predictor
```
2. Open the notebook in Google Colab or Jupyter
3. Upload the database file to your environment
4. Run all cells sequentially

---

## 📈 Business Recommendations
1. **Use Linear Regression** for crop yield predictions — 
   most accurate and interpretable
2. **Monitor pollution levels** — negatively impacts yield
3. **Optimise soil fertility** — strong predictor of yield
4. **Consider rainfall patterns** when planning planting 
   seasons
5. **Additional data** on irrigation and pest control 
   could improve model accuracy beyond 61.85%

---

## 👩‍💻 About The Author
**Bushira Ali Tetteh**
Data Analyst | Machine Learning | Python

📧 shiratetteh@gmail.com
💼 Bushira Ali
🌍 Accra, Ghana

*Specialising in data-driven solutions for 
African agricultural and business sectors*

---

## 📬 Contact
Interested in similar analysis for your business?
- 📧 Email: shiratetteh@gmail.com
- 💼 Upwork: https://www.upwork.com/freelancers/~01ceaa1e3fdb11422a
