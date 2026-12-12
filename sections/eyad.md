# K-means and the WCSS curve

I covered the main K-means run. K-means assigns each penguin to the nearest centroid and then moves the centroids to the mean of their members, repeating until the assignment stops changing. We initialised it with k-means++ so that the starting centroids are spread out instead of landing next to each other, which matters because plain random starts can put two centroids in the same dense region.

We ran it for k from 1 to 5 so that we could see how the within-cluster sum of squares behaves. The WCSS values were 1368.0 for k = 1, 565.71 for k = 2, 379.39 for k = 3, 300.40 for k = 4 and 149.42 for k = 5. The biggest relative drop is between k = 1 and k = 2, and the rest of the drops are smaller each time, which is the shape the elbow method looks for.

At our chosen k of 2 the two clusters came out with 219 and 123 penguins, so they are clearly not equal in size, and that is worth knowing before reading anything into the labels: the larger cluster holds most of the data and the smaller one is the more distinct group.
