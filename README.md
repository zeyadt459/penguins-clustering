# Palmer Penguins Clustering

Machine Learning course project. We cluster the Palmer Penguins dataset with the four families of clustering the course covers, K-means, DBSCAN, a Gaussian mixture and agglomerative clustering, then compare what each method finds.

Team members: Zeyad Tarek, Abdullah Kamel, Eyad Diaa, Salah Eldin, Saba, Yousef, Abdelrahman.

## The problem

The Palmer Penguins dataset describes 344 penguins by bill length, bill depth, flipper length and body mass. The species label is in the data, but we do not use it for clustering. We treat the measurements as unlabelled and ask whether the data splits into groups on its own, how many groups the data supports, and how well those groups line up with the real species once we compare them at the end.

## Running the notebook

The work is in `penguins_clustering_project.ipynb`.

1. Open it in Jupyter or upload it to Google Colab.
2. Install the dependencies if they are missing: `pandas`, `numpy`, `scikit-learn`, `scipy`, `matplotlib`, `seaborn`.
3. Run all cells from top to bottom. Section 12 is a small input form: enter four measurements and it prints the cluster and the distance to each centroid.

There is also a web version of that form: https://zeyadtarek2090-penguin-cluster-explorer.static.hf.space/

## Headline results

| Result | Value |
| --- | --- |
| Rows after cleaning | 342 (from 344) |
| Number of clusters chosen | 2 |
| WCSS at k = 2 | 565.71 |
| Silhouette at k = 2 (K-means) | 0.5315 |
| Davies-Bouldin at k = 2 (K-means) | 0.7141 |
| Gaussian mixture at k = 2 | same partition as K-means; BIC lowest at k = 3 (2553.62) |
| Agglomerative, ward, at k = 2 | same partition as K-means |
| DBSCAN, eps 0.6 and min_samples 6 | silhouette 0.5613, 37 noise points (10.8%) |
| HDBSCAN, min_cluster_size 25 | silhouette 0.5406, 7 noise points |
| Purity against true species | 0.801 at k = 2, 0.915 at k = 3 |
| Variance kept by PCA | 88.2% |

## Who wrote which section

- Zeyad Tarek: project overview, the pipeline, why k = 2, and the later additions, the Gaussian mixture, agglomerative clustering with the dendrogram, the two-crescents demo, the mixed-data baseline, the initialiser comparison, the lecture's elbow rule and the web app. `sections/zeyad.md`
- Abdullah Kamel: data cleaning and preparation. `sections/abdullah.md`
- Eyad Diaa: K-means, k-means++ and the WCSS curve. `sections/eyad.md`
- Salah Eldin: DBSCAN and HDBSCAN. `sections/salah.md`
- Saba: the elbow ratio and the silhouette score. `sections/saba.md`
- Yousef: the Davies-Bouldin index, purity, and the tuning step. `sections/yousef.md`
- Abdelrahman: MiniBatch and Bisecting K-means, PCA, the input form and the conclusions. `sections/abdelrahman.md`
