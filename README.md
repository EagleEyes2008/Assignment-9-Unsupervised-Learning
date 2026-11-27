# Customer Segmentation Using Unsupervised Learning

## Project Overview

This project applies unsupervised machine learning techniques to perform customer segmentation using the Mall Customers Dataset. The goal is to identify hidden customer groups based on demographic information and spending behavior.

The project uses clustering algorithms and dimensionality reduction techniques to discover patterns within customer data and visualize customer segments.

## Student Information

**Name:** Muhammad Ateeq Baig

**Course:** Introduction to Artificial Intelligence - Machine Learning

## Dataset

**Dataset Name:** Mall Customers Dataset

The dataset contains 200 customer records with the following attributes:

- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

Dataset Source:

https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial

## Project Objectives

- Perform data preprocessing and feature engineering.
- Apply K-Means Clustering for customer segmentation.
- Apply Hierarchical Clustering for comparison.
- Determine the optimal number of clusters using the Elbow Method and Dendrogram analysis.
- Evaluate clustering performance using Silhouette Score.
- Implement Principal Component Analysis (PCA) for dimensionality reduction.
- Visualize customer segments in a two-dimensional space.
- Discuss deployment and monitoring strategies for a production environment.

---

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

---

## Machine Learning Techniques

### Clustering Algorithms

#### 1. K-Means Clustering

K-Means partitions customers into groups based on feature similarity. The Elbow Method was used to determine the optimal number of clusters.

#### 2. Hierarchical Clustering

Agglomerative Hierarchical Clustering was applied using Ward Linkage and visualized using a dendrogram.

### Dimensionality Reduction

#### Principal Component Analysis (PCA)

PCA was used to reduce the dataset from four dimensions to two dimensions, making cluster visualization easier.

---

## Project Workflow

### Step 1: Data Exploration

- Load dataset
- Examine data structure
- Check data types
- Verify missing values
- Review summary statistics
