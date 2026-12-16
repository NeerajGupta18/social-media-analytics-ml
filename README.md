<h1 align="center">📊 Social Media Analytics & ML — YouTube + Facebook</h1>

<p align="center"><em>From raw platform data to engagement clusters: EDA, visual insights and K-Means segmentation.</em></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.9" />
  <img src="https://img.shields.io/badge/Pandas-2.0-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas 2.0" />
  <img src="https://img.shields.io/badge/NumPy-1.24-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy 1.24" />
  <img src="https://img.shields.io/badge/scikit--learn-1.3-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn 1.3" />
  <img src="https://img.shields.io/badge/Matplotlib_+_Seaborn-11557C?style=for-the-badge" alt="Matplotlib + Seaborn" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Notebooks-Jupyter_/_Colab-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter / Colab" />
  <img src="https://img.shields.io/badge/ML-K--Means_+_PCA-8A2BE2?style=for-the-badge" alt="K-Means + PCA" />
  <img src="https://img.shields.io/badge/STATUS-COMPLETED-brightgreen?style=for-the-badge" alt="Status: completed" />
</p>

---

## 📌 Overview

An end-to-end data science project on two social media datasets.

- **YouTube:** exploratory analysis of the top ~1,000 channels worldwide: subscribers, views, uploads, earnings, categories and countries.
- **Facebook:** about 7,000 posts from Facebook Marketplace sellers, used to find what drives reactions, comments and shares, then grouped into engagement clusters with **K-Means** and shown in 2D with **PCA**.

---

## ✅ What's built

| # | Part | What it does | Notebook |
|---|---|---|---|
| 1 | 🧹 **Data cleaning** | Fixes encodings and types (dates, currency), handles missing values, adds time features (hour, day of week, month) | both |
| 2 | 📺 **YouTube EDA** | Top channels, category averages (subscribers, uploads, earnings), channel types, subscribers vs views correlation | `youtube_eda_analysis.ipynb` |
| 3 | 🌍 **Country analysis** | Channels per country, and subscribers compared with population, unemployment and tertiary education rates | `youtube_eda_analysis.ipynb` |
| 4 | 🕒 **Posting-time analysis** | Average Facebook reactions by hour and by day of week, engagement by post type | `facebook_ml_clustering.ipynb` |
| 5 | 🤖 **Clustering** | Standard scaling, Elbow method over k, final K-Means (k = 3) and cluster profiles | `facebook_ml_clustering.ipynb` |
| 6 | 📉 **PCA view** | Projects the scaled features to 2 components to plot the clusters | `facebook_ml_clustering.ipynb` |

---

## 🗂️ Datasets

| File | Rows | Used for |
|---|---|---|
| `data/Global YouTube Statistics.csv` | ~1,000 channels | YouTube EDA and country analysis |
| `data/Facebook_Marketplace_data.csv` | ~7,050 posts | Engagement analysis and clustering |

---

## 📊 Key visualizations

### 🔝 Top YouTube channels
<p align="center"><img src="images/top_channels.png" width="750" alt="Top YouTube channels" /></p>

### 📊 Category-wise analysis
<p align="center"><img src="images/category_analysis.png" width="750" alt="Category-wise analysis" /></p>

### 🌍 Country-wise distribution
<p align="center"><img src="images/country_distribution.png" width="750" alt="Country-wise distribution" /></p>

### 🤖 Elbow method
<p align="center"><img src="images/elbow_method.png" width="750" alt="Elbow method" /></p>

### 📉 PCA cluster view
<p align="center"><img src="images/cluster_visualization.png" width="750" alt="PCA cluster visualization" /></p>

---

## 📈 Key insights

- 🎯 Entertainment and Music lead engagement
- 📊 Subscribers and views are strongly correlated
- 🕒 Posting time has a clear effect on engagement
- 🤖 Posts fall into distinct engagement clusters
- 🌍 The USA and India lead the content creation ecosystem

---

## 1. Quick start

### Run in Colab (no setup)

- 📺 [YouTube analysis notebook](https://colab.research.google.com/drive/12jXzheepVzAAruN9RixexOi8usrvp3aO?usp=sharing)
- 🤖 [Facebook ML clustering notebook](https://colab.research.google.com/drive/1TPVh0etj7ADcwc-aUC0wELBcm0d3SG4p?usp=sharing)

### Run locally

```bash
git clone https://github.com/NeerajGupta18/social-media-analytics-ml.git
cd social-media-analytics-ml
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
pip install jupyter plotly   # plotly is used by one chart in the YouTube notebook
jupyter notebook
```

The notebooks read the CSV files by file name (for example `pd.read_csv("Facebook_Marketplace_data.csv")`), so open them with the `data/` folder as the working directory, or copy the CSVs next to the notebooks.

---

## 🛠️ Tech stack

| Category | Tools |
|---|---|
| Language | Python |
| Data analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn, Plotly |
| Machine learning | scikit-learn: StandardScaler, K-Means |
| Dimensionality reduction | PCA |
| Environment | Jupyter / Google Colab |

---

## 📁 Project structure

```
social-media-analytics-ml/
├── data/
│   ├── Global YouTube Statistics.csv
│   └── Facebook_Marketplace_data.csv
├── notebooks/
│   ├── youtube_eda_analysis.ipynb
│   └── facebook_ml_clustering.ipynb
├── images/                 # charts used in this README
├── requirements.txt
└── README.md
```

---

## 🚦 Project status

**Completed.** Both notebooks run end to end, and the charts above are exported from them.

---

<p align="center">Built with ☕ and 🧠 by <a href="https://github.com/NeerajGupta18">Neeraj Sudesh Gupta</a></p>
