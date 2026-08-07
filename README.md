# 🎬 Netflix Content Recommendation using Clustering Techniques

An end-to-end **Business Intelligence and Data Mining** project that analyzes the Netflix content catalog and develops a **content-based recommendation system** using **K-Means** and **Hierarchical Clustering**. The project compares both clustering algorithms to identify the most effective approach for grouping similar movies and TV shows while generating actionable business insights.

---

## 📌 Project Overview

With thousands of titles available on streaming platforms, discovering relevant content can be challenging. This project leverages unsupervised machine learning techniques to organize Netflix content into meaningful clusters based on metadata such as genre, duration, release year, content rating, and description. These clusters are then used to recommend similar content and derive business insights.

The project follows the complete Business Intelligence workflow, from data preparation to recommendation generation.

---

## 🎯 Objectives

* Perform comprehensive data cleaning and preprocessing.
* Conduct Exploratory Data Analysis (EDA) to understand Netflix's content distribution.
* Engineer meaningful features for clustering.
* Implement and compare **K-Means** and **Hierarchical Clustering** algorithms.
* Evaluate clustering performance using standard metrics.
* Interpret cluster characteristics to generate business insights.
* Demonstrate a content-based recommendation system using cluster membership.

---

## 📂 Dataset

**Netflix Movies and TV Shows Dataset**

**Source:** https://www.kaggle.com/datasets/shivamb/netflix-shows

The dataset contains information such as:

* Title
* Type (Movie / TV Show)
* Director
* Cast
* Country
* Date Added
* Release Year
* Rating
* Duration
* Genre(s)
* Description

---

## 🛠️ Tech Stack

* Python
* Pandas
* NumPy
* Scikit-learn
* SciPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## 📁 Project Structure

```text
Netflix-Content-Recommendation/
│
├── dataset/
│   └── netflix_titles.csv
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda.ipynb
│   ├── 04_feature_engineering.ipynb
│   ├── 05_kmeans.ipynb
│   ├── 06_hierarchical.ipynb
│   ├── 07_algorithm_comparison.ipynb
│   └── 08_recommendation_demo.ipynb
│
├── images/
├── report/
├── presentation/
├── requirements.txt
└── README.md
```

---

## 🔄 Project Workflow

```text
Dataset
   │
   ▼
Data Understanding
   │
   ▼
Data Cleaning
   │
   ▼
Feature Engineering
   │
   ▼
Exploratory Data Analysis
   │
   ▼
Data Preprocessing
   │
   ▼
K-Means Clustering
   │
   ▼
Hierarchical Clustering
   │
   ▼
Algorithm Comparison
   │
   ▼
Cluster Interpretation
   │
   ▼
Content Recommendation
   │
   ▼
Business Insights
```

---

## 📊 Exploratory Data Analysis

The project explores the Netflix dataset through visualizations including:

* Movies vs TV Shows
* Content growth over the years
* Genre distribution
* Country-wise content production
* Content rating distribution
* Duration analysis
* Release year trends
* Top directors
* Missing value analysis
* Correlation analysis

---

## 🤖 Machine Learning Models

### K-Means Clustering

* Fast and scalable clustering algorithm
* Optimal number of clusters determined using the Elbow Method and Silhouette Score
* Suitable for large datasets

### Hierarchical Clustering

* Builds a hierarchy of clusters
* Visualized using dendrograms
* Useful for understanding natural relationships within the data

---

## 📈 Evaluation Metrics

The clustering algorithms are compared using:

* Silhouette Score
* Davies–Bouldin Index
* Cluster Size Distribution
* PCA Visualization
* Cluster Interpretability

---

## 🎯 Recommendation System

A content-based recommendation system is built using the generated clusters.

Given a selected movie or TV show, the system identifies its cluster and recommends similar titles from the same cluster based on shared characteristics.

---

## 💡 Business Insights

The project aims to answer questions such as:

* Which genres dominate Netflix's catalog?
* How has Netflix's content evolved over time?
* Which countries contribute the most content?
* What are the defining characteristics of each content cluster?
* Which clustering algorithm is more suitable for organizing streaming content?

---

## 🚀 Future Improvements

* Integrate user ratings for hybrid recommendation.
* Incorporate NLP-based semantic similarity using movie descriptions.
* Deploy the recommendation engine as a web application.
* Explore advanced clustering algorithms such as DBSCAN and Gaussian Mixture Models.
* Build an interactive dashboard using Power BI or Tableau.

---

## 👥 Team

This project was developed as part of the **DSC402C-5 Business Intelligence** course mini project.

---

## 📜 License

This project is intended for educational and academic purposes.
