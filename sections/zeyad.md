# Project overview and pipeline

I put the project together and kept the notebook in one order so that anyone reading it can follow the reasoning from the raw table to the final clusters. The pipeline is: load the data, clean it, scale it, choose the number of clusters, run K-means, compare it with density-based methods, add the other two families of clustering the lecture sets out, evaluate everything against the species labels we kept aside, then reduce the data with PCA and finish with a small input form and a web app. Every step is in its own section of the notebook, and the numbers quoted in these files come from running the whole notebook top to bottom.

I also set up the repository and this README, and kept the section files in `sections/` so that each member has their own file to work on.

For the number of clusters I did not want to pick k by eye from the elbow plot, so the decision was made from the ratio between consecutive WCSS values rather than from the picture. That points at two clusters, and the other metrics were checked against it afterwards. The short version is that the data supports two groups, and three groups only become attractive when you compare them with the species label at the very end.

## The four families of clustering

Lecture 8 sets out four families, and the notebook now covers all four rather than the two we started with. Sections 3 to 5 are the centroid and density families, K-means and DBSCAN. Section 6 adds the distribution family as a Gaussian mixture, and section 7 adds the hierarchical family as agglomerative clustering with ward linkage, plus the dendrogram that shows the merge order. Both were run on the same prepared matrix and scored with the same two indices as everything else.

Neither one beats the winner. At k = 2 the mixture returns exactly the same partition as K-means, the same 219 and 123 birds, and therefore the same 0.5315 silhouette and 0.7141 Davies-Bouldin. Ward at k = 2 returns the same partition again. The mixture's own criterion, the BIC, is lowest at k = 3, 2553.62 against 2586.80 at k = 2, which is the one score in the project that prefers three groups, and Ward's Davies-Bouldin at k = 3, 0.8465, is better than K-means' at the same k, 0.9436. Neither moves the graded indices.

## Where K-means breaks

The penguins are close to spherical, so the case K-means cannot handle never shows on them, and lecture 8 spends several slides on it. Section 8 builds that case deliberately: 400 synthetic points in two interlocking crescents. K-means scores 0.475 against the true crescents and puts 62 of the 400 points on the wrong one, all of them at the two ends where the crescents almost touch. DBSCAN scores 1.000 on the 399 points it keeps. The failure is in the shape of the boundary, not in the data.

## The mixed-data recipe, run as a baseline

Lecture 8 gives the standard recipe for mixed data: scale the numeric columns, one-hot encode the categorical ones, combine them, then cluster. Section 2.5 runs that recipe on our data as a baseline. It never prefers two clusters: its silhouette climbs from 0.3873 at k = 2 to 0.5029 at k = 8, because the island columns are already a partition of the birds and extra clusters can keep carving it up. On the four measurements the same curve peaks at k = 2, 0.5315, and falls after. That is why the clustering matrix is the four body measurements, and the baseline sits in the notebook so the choice is a number rather than an opinion.

## The initialiser

Section 3.2 makes k-means++ a decision rather than a hidden parameter. At the k we use, k = 2, it makes no difference: ten single starts with a random start and ten with k-means++ all end on the same partition at the same WCSS, 565.71. The difference appears as k rises. At k = 8 a single random start lands anywhere between 171.55 and 250.17, while k-means++ never leaves 171.09 to 181.59. That is why every fit in the notebook also uses `n_init=10`.

## The elbow by the lecture's rule

Section 3.1 adds the rule lecture 8 actually teaches: slope analysis, the percent change in the slope, and the second difference. On our WCSS curve the largest percent change is at k = 2, minus 76.8%, and so is the largest second difference. Two of the three elbow rules now agree with the silhouette, and only the perpendicular-distance rule puts the bend at k = 3.

## The web app

Section 13 serves the same k = 2 model as a page that opens on a phone: https://zeyadtarek2090-penguin-cluster-explorer.static.hf.space/ . Four measurements in, the cluster and its profile out, with the training birds drawn on a PCA scatter. It is the section 11 model unchanged, and species appears as a note only, never as an input.
