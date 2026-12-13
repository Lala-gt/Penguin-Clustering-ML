# 🐧 Penguin Clustering: Machine Learning Project

**Grouping Antarctic penguins by body measurements with unsupervised learning**

Machine Learning, Fall 2026/2027 · Faculty of Computers and Information Technology · Helwan National University

## 📌 Overview

Can penguins be grouped into meaningful clusters without telling the model what they are? We compare eight clustering algorithms on four body measurements, tune each one, and select a final model. A simple GUI assigns a new penguin to a group.

**Result:** K-Means with 2 clusters, which separates smaller from larger penguins.

## 🎯 Objectives

- Explore, clean and preprocess the data.
- Apply and tune different clustering algorithms.
- Evaluate and compare the models.
- Interpret the resulting clusters.
- Build a GUI for the final model.

## 📊 Dataset

[Palmer Penguins Dataset Extended](https://www.kaggle.com/datasets/samybaladram/palmers-penguin-dataset-extended) (Kaggle)

- `palmerpenguins_extended.csv`: 3,430 rows, 11 columns. Used for modelling.
- `palmerpenguins_original.csv`: used to show that the cleaning steps handle real missing values.

**Features used:** `bill_length_mm`, `bill_depth_mm`, `flipper_length_mm`, `body_mass_g`

`species` is excluded from training and used only to evaluate the clusters. `health_metrics` and `year` are also excluded.

## ⚙️ Workflow

1. **Exploratory data analysis:** distributions, boxplots, correlations and pairplots.
2. **Cleaning:** fixed the island typo (`Torgensen`), checked missing values and duplicates, and capped outliers using the IQR rule.
3. **Preprocessing:** tested encoding and two scalers; the final models use `StandardScaler` on the four numeric features.
4. **Modelling and tuning:** experiments with each algorithm, tuned with `GridSearchCV`.
5. **Evaluation:** Silhouette, Davies-Bouldin, Calinski-Harabasz, ARI, NMI and stability.
6. **Application:** interactive notebook dashboard and Streamlit app.

## 🤖 Algorithms

| Algorithm | Role |
| --- | --- |
| K-Means | Baseline |
| Gaussian Mixture Model | Probabilistic clustering |
| HDBSCAN | Density-based, detects noise |
| DBSCAN | Density-based |
| Agglomerative | Hierarchical |
| Spectral | Graph-based |
| Birch | Scalable hierarchical |
| MiniBatch K-Means | Faster K-Means variant |

## 📈 Results

**Final model: K-Means with k = 2.**

| Model | Silhouette | Davies-Bouldin | Calinski-Harabasz | ARI (species) |
| --- | --- | --- | --- | --- |
| K-Means | 0.427 | 0.938 | 3232 | 0.051 |
| GMM | 0.423 | 0.954 | 3209 | 0.049 |
| Spectral | 0.436 | 0.856 | 2690 | 0.034 |
| Agglomerative | 0.369 | 1.029 | 2813 | 0.053 |
| HDBSCAN (rejected) | 0.446 | 0.732 | 139 | 0.010 |
| DBSCAN (rejected) | -0.036 | 0.835 | 6 | 0.000 |

The final model is chosen by average rank over Silhouette, Davies-Bouldin, Calinski-Harabasz and stability, not by a single score. HDBSCAN and DBSCAN had no setting that passed the validity rules.

| Cluster | Birds | Bill length (mm) | Bill depth (mm) | Flipper (mm) | Body mass (g) |
| --- | --- | --- | --- | --- | --- |
| Smaller penguins | 2,278 | 31.7 | 17.5 | 191.5 | 4,127 |
| Larger penguins | 1,152 | 51.9 | 20.3 | 237.6 | 6,202 |

The clusters are **size groups, not species**.

## 🚀 How to Run

### On Kaggle

1. Upload the notebook.
2. Add the dataset with **Add Input**, or turn **Internet** on.
3. Click **Run All**.
4. Download `penguin_project_files.zip` from the Output tab.

### Streamlit app

Extract the zip, open a terminal in that folder, then run:

```bash
pip install -r requirements.txt
python -m streamlit run app/streamlit_app.py
```

## 📁 Project Structure

```
├── penguin-clustering-project.ipynb
├── app/streamlit_app.py
├── data/
├── models/
├── reports/
└── requirements.txt
```

## 🛠️ Technologies

Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy · Scikit-learn · ipywidgets · Streamlit · Jupyter

## 👥 Team

| Member | Name | Algorithm | Additional part |
| --- | --- | --- | --- |
| 1 | Sadeem Mohsen | K-Means, MiniBatch K-Means | |
| 2 | Salma Mohamed Awad | Birch | EDA |
| 3 | Kareem Ashraf | Spectral | Data cleaning |
| 4 | Mohamed Alaa | HDBSCAN | Preprocessing |
| 5 | Omar Mohamed | DBSCAN | GUI |
| 6 | Ali Ahmed | Agglomerative | Model comparison |
| 7 | Salma Islam | GMM | Cluster interpretation |

## ⚠️ Limitations

- The separation between the two clusters is moderate (Silhouette about 0.43).
- The extended dataset covers 2021 to 2025 and appears to be an extended version of the original data, so results should be read with that in mind.
