# data-science-portfolio
End-to-End Data Science Projects | HR Analytics, Time Series, Clustering
# 📊 Data Science Portfolio

**Author:** Agshin  
**Goal:** Data Science position in Germany 🇩🇪  
**Status:** Actively learning and building projects

---

## 🛠️ Skills

| Category | Tools |
|---|---|
| Languages | Python, SQL |
| ML Libraries | Scikit-learn, XGBoost, LightGBM |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Time Series | ARIMA, Facebook Prophet |
| Clustering | K-Means, Hierarchical, DBSCAN |
| MLOps | Joblib, Model Monitoring |
| Explainability | SHAP |
| Database | SQLite |

---

## 📁 Projects

### 1. 🏢 HR Analytics — Employee Attrition Prediction
**Dataset:** IBM HR Analytics (1,470 employees, 35 features)  
**Goal:** Predict which employees are likely to leave the company

**What I did:**
- SQL analysis (5 queries, business insights)
- Python EDA (correlation, statistics)
- ML Models: Logistic Regression, Random Forest, XGBoost
- Class imbalance handling with SMOTE
- Feature importance with SHAP
- MLOps: model saving, loading, monitoring

**Results:**
- Best model: Logistic Regression (ROC-AUC: 0.806)
- Key finding: OverTime is the strongest attrition factor
- Business value: Identified high-risk employee profile

---

### 2. 🛒 Superstore Sales — Time Series Forecasting
**Dataset:** Superstore Sales (9,994 orders, 2014-2017)  
**Goal:** Forecast monthly sales for 2018

**What I did:**
- Monthly aggregation and trend analysis
- Stationarity testing (ADF test)
- ARIMA model (MAE: $24,905)
- Facebook Prophet model (MAE: $14,410)
- 2018 forecast: $778,335 (+6.2% growth)

**Results:**
- Prophet outperformed ARIMA by 42%
- Key finding: November is peak month ($121,137 forecast)
- Business value: Seasonal inventory planning

---

### 3. 👥 Superstore — Customer Segmentation
**Dataset:** Superstore Sales (793 unique customers)  
**Goal:** Identify customer segments for targeted marketing

**What I did:**
- RFM Analysis (Recency, Frequency, Monetary)
- Outlier detection with Isolation Forest
- K-Means Clustering (K=4, selected via Elbow + Silhouette)
- Hierarchical Clustering (Ward linkage, ARI=0.491)
- Dimensionality reduction: PCA (86.8% variance) + t-SNE

**Customer Segments:**
| Segment | Count | Avg Monetary | Strategy |
|---|---|---|---|
| 🐋 Whales | 104 (13.8%) | $6,819 | Personal manager |
| 👑 VIP | 254 (33.7%) | $2,818 | Loyalty program |
| 😴 Passive | 292 (38.8%) | $1,575 | Re-engagement campaign |
| 💔 Lost | 103 (13.7%) | $1,460 | Win-back campaign |

**Business value:** Targeting Passive customers could generate +$72,094 revenue

---

## 📈 Learning Path
SQL ✅ → EDA ✅ → ML + SHAP ✅ → MLOps ✅ →
Time Series ✅ → Clustering ✅ → Deep Learning 🔄

---

## 📬 Contact
- **GitHub:** github.com/AgshinMusali
- **Email:** agshinmusali@gmail.com

---
*This portfolio is actively updated as I continue learning.*
