# Data cleaning and preparation

I was responsible for getting the raw table into a state where the clustering is about the penguins and not about gaps and typos. The dataset starts with 344 rows and ends with 342. The species counts before cleaning were 152, 68 and 124, and after cleaning they were 151, 68 and 123, so the rows we lost were not all from one species.

For missing values we dropped the rows that could not be filled sensibly rather than guessing values. For duplicates we kept one copy of each repeated row. For outliers we used two rules, the IQR rule and the z-score, and removed the points that both flagged as extreme, so that a single bad measurement would not pull a centroid towards it.

The last step was standardisation. The four measurements are on different scales, with body mass in the thousands of grams and bill depth in millimetres, so I scaled every column to mean zero and unit variance before any distance-based method ran. All the clustering numbers in the rest of the project are on the standardised data.
