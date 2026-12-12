# Project overview and pipeline

I put the project together and kept the notebook in one order so that anyone reading it can follow the reasoning from the raw table to the final clusters. The pipeline is: load the data, clean it, scale it, choose the number of clusters, run K-means, compare it with density-based methods, evaluate everything against the species labels we kept aside, then reduce the data with PCA and finish with a small input form. Every step is in its own section of the notebook, and the numbers quoted in these files come from running the whole notebook top to bottom.

I also set up the repository and this README, and kept the section files in `sections/` so that each member has their own file to work on.

For the number of clusters I did not want to pick k by eye from the elbow plot, so the decision was made from the ratio between consecutive WCSS values rather than from the picture. That points at two clusters, and the other metrics were checked against it afterwards. The short version is that the data supports two groups, and three groups only become attractive when you compare them with the species label at the very end.
