# DBSCAN and HDBSCAN

I worked on the density-based methods, where the number of clusters is not an input and points that sit in low-density regions are labelled as noise instead of being forced into a group. That is the main difference from K-means: these methods can leave a penguin unassigned.

For DBSCAN I used eps 0.6 and min_samples 6. It found 37 noise points, which is 10.8% of the data, and left 305 points that could be scored. On those 305 points the silhouette was 0.5613 and the Davies-Bouldin index was 0.6646, both better than K-means scored on the full dataset, but it is worth remembering that this is a comparison on a smaller set because the noise points are excluded from the score.

HDBSCAN builds a hierarchy of densities and does not need eps at all. With min_cluster_size 25 it found only 7 noise points and scored 335 points, with a silhouette of 0.5406 and a Davies-Bouldin index of 0.6975. So it kept far more of the data than DBSCAN while staying close to it on both metrics, which is the trade-off I took away from this part: DBSCAN separates the dense core more sharply, HDBSCAN is less wasteful with the edges.
