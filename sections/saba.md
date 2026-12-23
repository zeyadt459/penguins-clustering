# The elbow ratio and the silhouette score

I worked on the two measures that answer the question of how many clusters to keep. The first is the elbow, and instead of reading the plot by eye we used the ratio between consecutive WCSS values. It is 2.418 going from one cluster to two, 1.491 from two to three and 1.263 from three to four, so the large drop happens when going from one cluster to two and the curve flattens after that. That is the reason the project settles on k = 2. The perpendicular-distance version of the same rule puts the bend at k = 3, and the notebook reports both rather than hiding the disagreement.

The second is the silhouette, which compares how close a point is to its own cluster against how close it is to the nearest other cluster. For k = 2 to 10 the scores were 0.5315, 0.4472, 0.3996, 0.3789, 0.3680, 0.3309, 0.2961, 0.2791 and 0.2840. There is no k = 1 value because a single cluster has nothing to be separated from, and among the meaningful values the score is highest at k = 2 and falls steadily after it.

Both measures point the same way, which is why the choice of two clusters is not just a reading of one plot. What I would say if asked is that the elbow tells you where adding a cluster stops paying for itself, and the silhouette tells you how clean the separation is at each k, and here they agree.
