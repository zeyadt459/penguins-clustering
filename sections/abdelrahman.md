# MiniBatch, Bisecting, PCA and the input form

I covered the two faster variants of K-means and then the last part of the notebook. MiniBatch K-means updates the centroids from small random batches instead of the full data, and at k = 2 it reached a WCSS of 565.97 against 565.71 for the full K-means, so the speed cost almost nothing in quality. Bisecting K-means takes the opposite approach: it starts with one cluster and splits one cluster at a time, which makes it cheaper to control the final number of groups.

For the dimensionality reduction, PCA on the four standardised measurements kept 88.2% of the variance, so almost all of the information fits in far fewer directions than four and the clusters can be drawn on a plane without losing much. That fits with the small number of clusters the other methods kept finding.

The notebook's form, section 12, makes sure the work does not stay a set of plots. You type bill length, bill depth, flipper length and body mass, and it returns the cluster and the distance to each centroid. The default example is bill 44.5, bill depth 17.3, flipper 197 and mass 4050, and it lands in cluster 0 with a distance of 0.92 against 2.32 to the other centroid, so the assignment is not borderline. The conclusion I would draw is that the data does split on its own, and that the two groups it prefers are a defensible answer rather than the only one.
