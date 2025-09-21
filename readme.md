# Mall Customer Segmentation & Unsupervised Learning

This project analyzes mall customer data using unsupervised learning techniques in Python. The workflow is organized in a Jupyter notebook (`customer.ipynb`) and covers data cleaning, feature engineering, dimensionality reduction, clustering, and visualization.

## Folder Structure

- `customer.ipynb` — Main notebook with all code and analysis steps.
- `Mall_Customers.csv` — Input dataset with customer demographics and spending data.
- `Mall_Customers_Clustered.csv` — Output dataset with cluster labels and embeddings.
- `Online Retail.xlsx` — Additional retail transaction data.

## Workflow Overview

### 1. Data Loading & Exploration
- Loads mall and online retail datasets.
- Displays sample rows, shapes, column types, and summary statistics.
- Counts unique values and most frequent categories.
- Reports missing values.

### 2. Data Cleaning & Feature Engineering
- Bins age into groups (`Young`, `Adult`, `Senior`).
- Detects unrealistic values (negative/zero age or income).
- Removes rows with missing key values and duplicates.
- Filters out customers under 18.
- Creates categorical columns (e.g., `IncomeLevel`, `SpendingCategory`).
- Applies feature scaling (standardization).
- Computes new features (e.g., income-to-age ratio, high-value customer flag).

### 3. Visualization
- Histograms, bar charts, scatter plots, boxplots, and heatmaps for exploratory analysis.

### 4. Dimensionality Reduction
- Runs PCA and t-SNE on standardized features.
- Adds PCA and t-SNE components to the DataFrame.
- Visualizes embeddings colored by category.

### 5. Clustering
- Runs k-means clustering for k=2 to 10 and plots elbow and silhouette curves.
- Assigns cluster labels for optimal k.
- Runs hierarchical clustering and visualizes dendrogram.
- Compares hierarchical and k-means cluster assignments.

### 6. Cluster Profiling & Export
- Profiles clusters by average age, income, spending score, and size.
- Checks cluster sizes for balance.
- Exports the final DataFrame with cluster labels and embeddings to `Mall_Customers_Clustered.csv`.



## Dependencies

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- scipy






