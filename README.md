# Netflix TV Shows Clustering

## 1. Project Overview

This project uses Unsupervised Machine Learning to group similar Netflix TV Shows using K-Means and Hierarchical Clustering.

The objective is to discover patterns and similarities between TV Shows based on their content characteristics.

## 2. Problem Statement

Netflix has a large collection of TV Shows with different genres, release years, maturity ratings, seasons and production countries.

The goal is to group similar TV Shows without predefined labels and understand the patterns present in the content catalogue.

## 3. Objectives

- Explore the Netflix dataset.
- Filter TV Shows from the dataset.
- Clean missing values.
- Perform feature engineering.
- Scale numerical features.
- Apply K-Means Clustering.
- Apply Hierarchical Clustering.
- Compare clustering results.
- Interpret the identified clusters.

## 4. Dataset Information

**File:** `data/Netflix_titles.csv`

- [View a 100-row data preview](netflix_titles_preview.csv) (the full CSV is too large for GitHub's file preview).
- Original records: 7,787
- Columns: 12
- Movies: 5,377
- TV Shows: 2,410
- Final TV Shows after removing missing ratings: 2,408

Important columns include title, type, country, release_year, rating, duration and listed_in.

**Dataset source:** The exact original download source could not be confirmed.

## 5. Data Preprocessing

The following operations were performed:

1. Selected only TV Shows.
2. Removed records with missing ratings.
3. Extracted the number of seasons from duration.
4. Created genre count.
5. Handled missing country information.
6. Created numerical maturity-rating values.
7. Selected five features.
8. Applied StandardScaler.

## 6. Features Used

| Feature | Description |
|---|---|
| seasons | Number of seasons |
| release_year | Release year |
| maturity | Encoded maturity rating |
| n_genres | Number of genres |
| n_countries | Number of production countries |

Note: Maturity is a simplified numerical encoding, not a true age scale. Missing country information is represented separately as zero in the country count feature.

## 7. Algorithms

### K-Means Clustering

The Elbow Method was used to study different cluster counts. Based on the observed elbow and practical interpretation, six clusters were selected.

### Hierarchical Clustering

Agglomerative Clustering with Ward linkage was applied using six clusters. A dendrogram was generated to inspect the hierarchical structure.

## 8. Results

| Metric | Result |
|---|---:|
| Final TV Shows | 2,408 |
| Features | 5 |
| K-Means clusters | 6 |
| Hierarchical clusters | 6 |
| Adjusted Rand Index | 0.6637 |

The ARI indicates substantial agreement between the two clustering approaches, but their cluster assignments are not identical.

## 9. Cluster Interpretation

The K-Means results showed patterns such as:

- Multi-genre TV Shows
- Limited-genre TV Shows
- Youth-rated content
- Classic TV Shows
- Long-running TV Shows
- Multi-country productions

These are descriptive labels based on the feature profiles, not official Netflix categories.

## 10. Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Git and GitHub

## 11. How to Run

1. Clone this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Make sure the dataset path is correctly configured.
4. Install the required libraries.
5. Run notebook cells in sequence.

## 12. Conclusion

This project demonstrates the use of unsupervised machine learning to identify similarities among Netflix TV Shows.

K-Means and Hierarchical Clustering produced six groups each and showed substantial agreement. The project covers data preprocessing, feature engineering, scaling, clustering, visualization and result interpretation.

## 13. Author

@mrundefined099-debug
