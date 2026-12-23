# Data cleaning and preparation

I was responsible for getting the raw table into a state where the clustering is about the penguins and not about gaps and typos. The dataset starts with 344 rows and ends with 342. The species counts before cleaning were 152 Adelie, 124 Gentoo and 68 Chinstrap, and after cleaning 151, 123 and 68, so the rows we lost were not all from one species.

For missing values we treated the two kinds differently. Two rows have no measurements at all, and filling those would invent a penguin sitting in the middle of the data, exactly where it would pull a centroid towards it, so those rows were dropped. Nine further rows have a missing `sex` but complete measurements, and since `sex` is not part of the clustering matrix those rows are perfectly usable, so they were kept and the column was filled with its mode. That takes the table from 344 rows to 342 with no missing values left.

For duplicates we checked rather than assumed. `duplicated().sum()` is zero, so there was nothing to drop. Every row is a different bird measured on a different day, and the check stays in the notebook rather than being claimed in the report.

For outliers we used two rules, the 1.5 x IQR fences and the z-score. No value falls outside the IQR fences of any of the four measurements, and the z-score flags only three mild cases, all between 2.5 and 3 standard deviations: two long bills and one heavy Gentoo. We kept them on purpose. They are real large-billed and heavy birds rather than recording errors, and capping or deleting three points out of 342 would trim real birds out of the groups we are trying to recover. The scale problem they represent is solved by standardisation instead of by deleting data.

Two categorical columns were encoded as well, `sex` and `island`, both one-hot. Neither ends up in the clustering matrix: `island` is almost the same variable as the answer, and adding `sex` to the matrix lowers the silhouette at k = 2 from 0.5315 to 0.4429. Section 2.5 runs the lecture's mixed-data recipe, which does combine them, as a baseline.

The last step was standardisation. The four measurements are on different scales, with body mass in the thousands of grams and bill depth in millimetres, so I scaled every column to mean zero and unit variance before any distance-based method ran. All the clustering numbers in the rest of the project are on the standardised data.
