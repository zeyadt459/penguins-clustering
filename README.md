# Palmer Penguins Clustering

Machine Learning course project. We cluster the Palmer Penguins dataset with K-means and with density-based methods, then compare what each method finds.

Team members: Zeyad Tarek, Abdullah Kamel, Eyad Diaa, Salah Eldin, Saba, Yousef, Abdelrahman.

## The problem

The Palmer Penguins dataset describes 344 penguins by bill length, bill depth, flipper length and body mass. The species label is in the data, but we do not use it for clustering. We treat the measurements as unlabelled and ask whether the data splits into groups on its own, how many groups the data supports, and how well those groups line up with the real species once we compare them at the end.

## Running the notebook

The work is in `penguins_clustering_project.ipynb`.

1. Open it in Jupyter or upload it to Google Colab.
2. Install the dependencies if they are missing: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`.
3. Run all cells from top to bottom. The last cell is a small input form: enter four measurements and it prints the cluster and the distance to each centroid.

## Headline results

| Result | Value |
| --- | --- |
| Rows after cleaning | 342 (from 344) |
| Number of clusters chosen | 2 |
| WCSS at k = 2 | 565.71 |
| Silhouette at k = 2 (K-means) | 0.4472 |
| DBSCAN, eps 0.6 and min_samples 6 | silhouette 0.5613, 37 noise points (10.8%) |
| HDBSCAN, min_cluster_size 25 | silhouette 0.5406, 7 noise points |
| Purity against true species | 0.801 at k = 2, 0.915 at k = 3 |
| Variance kept by PCA | 88.2% |

## Who wrote which section

- Zeyad Tarek: project overview, the pipeline, and why k = 2. `sections/zeyad.md`
- Abdullah Kamel: data cleaning and preparation. `sections/abdullah.md`
- Eyad Diaa: K-means, k-means++ and the WCSS curve. `sections/eyad.md`
- Salah Eldin: DBSCAN and HDBSCAN. `sections/salah.md`
- Saba: the elbow ratio and the silhouette score. `sections/saba.md`
- Yousef: the Davies-Bouldin index, purity, and the tuning step. `sections/yousef.md`
- Abdelrahman: MiniBatch and Bisecting K-means, PCA, the input form and the conclusions. `sections/abdelrahman.md`
