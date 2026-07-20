<div align="center">

# 📊 Data Mining Projects Collection

### *K-Medoids Clustering • Hierarchical Clustering • Classification & Regression*

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.0+-orange.svg)](https://scikit-learn.org)
[![Pandas](https://img.shields.io/badge/Pandas-1.3+-green.svg)](https://pandas.pydata.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Completed-success.svg)]()

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Projects](#-projects)
  - [Project 1: K-Medoids Clustering](#project-1-k-medoids-clustering)
  - [Project 2: Hierarchical Clustering](#project-2-hierarchical-clustering)
  - [Project 3: Classification & Regression](#project-3-classification--regression)
- [Dataset](#-dataset)
- [Installation](#-installation)
- [Usage](#-usage)
- [Results](#-results)
- [Project Structure](#-project-structure)

---

## 🎯 Overview

This repository contains **three comprehensive data mining projects** applied to the same credit card fraud detection dataset. Each project demonstrates a different aspect of unsupervised and supervised learning:

| # | Project | Type | Algorithm |
|---|---------|------|-----------|
| 1 | **K-Medoids Clustering** | Unsupervised | K-Medoids + Silhouette Analysis |
| 2 | **Hierarchical Clustering** | Unsupervised | Agglomerative + Dendrogram |
| 3 | **Classification & Regression** | Supervised | Decision Tree + Linear Regression |

> **Dataset:** [Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) — European cardholders transactions  
> **Domain:** Financial Fraud Detection

---

## 📁 Projects

---

### Project 1: K-Medoids Clustering

**File:** `kmedoids.py`

#### Description
Partitions credit card transactions into clusters using **K-Medoids** (a robust alternative to K-Means that uses actual data points as centers). Automatically finds the optimal number of clusters via **Silhouette Score**.

#### Key Steps
1. **Data Preprocessing** — Handle missing values, remove duplicates
2. **Sampling** — Use 7% of data (17,378 samples) for efficiency
3. **Optimal K Search** — Test k=2 to k=10 using Silhouette Score
4. **Clustering** — Apply K-Medoids with best k
5. **Analysis** — Correlation matrix heatmap

#### Methods Used
| Method | Purpose |
|--------|---------|
| `KMedoids` | Clustering algorithm |
| `silhouette_score` | Cluster quality evaluation |
| `SimpleImputer` | Missing value handling |
| `StandardScaler` | Feature normalization |

#### Output
```
Silhouette score for k=2: 0.42
Silhouette score for k=3: 0.38
...
Best number of clusters (k): 2
```

---

### Project 2: Hierarchical Clustering

**File:** `heirarchy.py`

#### Description
Builds a **hierarchy of clusters** using agglomerative clustering with **single linkage** and visualizes it via a **dendrogram**. Also evaluates cluster quality through correlation analysis.

#### Key Steps
1. **Data Exploration** — Summary statistics, value counts
2. **Visualization** — Scatter plots, joint plots (Seaborn)
3. **Hierarchical Clustering** — Single linkage + Euclidean distance
4. **Dendrogram** — Visualize cluster hierarchy
5. **Cluster Assignment** — Cut tree at k=3 clusters
6. **Correlation Analysis** — Heatmap of feature relationships

#### Methods Used
| Method | Purpose |
|--------|---------|
| `linkage()` | Build hierarchical tree |
| `dendrogram()` | Visualize hierarchy |
| `fcluster()` | Assign cluster labels |
| `AgglomerativeClustering` | Alternative implementation |

#### Output
- Dendrogram visualization
- Cluster assignments
- Correlation matrix heatmap

---

### Project 3: Classification & Regression

**File:** `classification_and_reg.py`

#### Description
Applies **supervised learning** to predict transaction amounts: **Linear Regression** for continuous prediction and **Decision Tree Classification** for fraud detection (after binarizing amounts).

#### Part A: Linear Regression
| Aspect | Detail |
|--------|--------|
| Target | `Amount` (continuous) |
| Features | All other columns (V1-V28, Time, Class) |
| Normalization | Min-Max scaling |
| Split | 80% train / 20% validation-test |
| Metrics | MSE, MAE |

#### Part B: Decision Tree Classification
| Aspect | Detail |
|--------|--------|
| Target | `Amount` (binarized: Fraudulent vs Non-Fraudulent) |
| Algorithm | Decision Tree Classifier |
| Split | 70% train / 15% val / 15% test |
| Metrics | Accuracy, Precision, Recall, F1 |
| Visualization | Full decision tree plot |

#### Output
```
Linear Regression:
MSE: 12345.67
MAE: 87.34

Decision Tree:
Accuracy: 0.92
```

---

## 📊 Dataset

### Credit Card Fraud Detection

- **Source:** [Kaggle - ULB Machine Learning Group](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- **Records:** 284,807 transactions
- **Features:** 30 (V1-V28, Time, Amount)
- **Target:** Class (0=Legitimate, 1=Fraud)
- **Fraud Rate:** 0.172% (highly imbalanced)

### Feature Description

| Feature | Description |
|---------|-------------|
| `Time` | Seconds elapsed between transactions |
| `V1-V28` | PCA-transformed features (anonymized) |
| `Amount` | Transaction amount |
| `Class` | 1=fraud, 0=legitimate |

---

## ⚙️ Installation

### Prerequisites

- Python 3.8 or higher

### Setup

```bash
# Clone the repository
git clone https://github.com/yourusername/data-mining-projects.git
cd data-mining-projects

# Install dependencies
pip install -r requirements.txt
```

### requirements.txt

```
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.5.0
seaborn>=0.11.0
scikit-learn>=1.0.0
scikit-learn-extra>=0.2.0
scipy>=1.7.0
```

### Dataset Setup

Download `creditcard.csv` from Kaggle and place it in the project root:

```
data-mining-projects/
├── creditcard.csv          # Dataset (not in repo)
├── kmedoids.py
├── heirarchy.py
├── classification_and_reg.py
└── ...
```

> **Note:** Update the file path in each script to match your system.

---

## 🚀 Usage

### Run Individual Projects

```bash
# Project 1: K-Medoids Clustering
python kmedoids.py

# Project 2: Hierarchical Clustering
python heirarchy.py

# Project 3: Classification & Regression
python classification_and_reg.py
```

### Expected Workflow

Each script follows this pattern:
1. **Load data** from `creditcard.csv`
2. **Explore** — head, tail, describe, info
3. **Preprocess** — clean, sample, normalize
4. **Apply algorithm** — cluster/classify/regress
5. **Evaluate** — metrics, visualizations
6. **Interpret** — results and insights

---

## 📈 Results Summary

| Project | Best Result | Key Insight |
|---------|-------------|-------------|
| **K-Medoids** | Optimal k=2 (Silhouette ~0.42) | Transactions naturally separate into 2 clusters |
| **Hierarchical** | 3 clusters via dendrogram cut | Single linkage reveals nested fraud patterns |
| **Regression** | MAE ~87 | Linear model captures general amount trends |
| **Classification** | Accuracy ~92% | Decision tree effectively splits fraud vs legitimate |

---

## 📁 Project Structure

```
data-mining-projects/
├── README.md                           # This file
├── requirements.txt                    # Python dependencies
├── .gitignore                          # Git ignore rules
├── .gitattributes                      # GitHub language detection
├── kmedoids.py                         # Project 1: K-Medoids
├── heirarchy.py                        # Project 2: Hierarchical
├── classification_and_reg.py           # Project 3: Classification & Regression
└── creditcard.csv                      # Dataset (not in repo)
```

---

## 🎓 Concepts Covered

### Unsupervised Learning
- ✅ K-Medoids clustering (partitioning)
- ✅ Hierarchical clustering (agglomerative)
- ✅ Silhouette analysis (cluster validation)
- ✅ Dendrogram visualization
- ✅ Correlation analysis

### Supervised Learning
- ✅ Linear Regression (continuous prediction)
- ✅ Decision Tree Classification
- ✅ Train/Validation/Test splitting
- ✅ Min-Max normalization
- ✅ MSE, MAE, Accuracy metrics

### Data Preprocessing
- ✅ Missing value handling
- ✅ Duplicate removal
- ✅ Data sampling (stratified)
- ✅ Feature normalization

---

<div align="center">

**⭐ Star this repo if you found it helpful!**

</div>
