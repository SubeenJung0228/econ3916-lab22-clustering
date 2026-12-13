# Clustering Economies with K-Means

## Objective

I grouped countries by their development indicators with K-Means and checked how well those groups line up with the World Bank's income groups.

## Methodology

- I downloaded 10 World Bank development indicators and kept 209 countries.
- 18.2% of the Gini values were missing, so I filled them with the median.
- I standardized the indicators so each one counts equally in the distance calculation.
- I fitted K-Means with K=4.
- I compared K from 2 to 10 using the silhouette score.
- I drew the clusters on the first two principal components, which keep 54.8% of the variance.
- I compared the clusters with the World Bank's income groups.
- I wrote my own prompt asking an AI for a function that chooses K by silhouette. I used one round and checked its output against my own numbers.

## Key Findings

- **Cluster sizes (K=4):** 53, 11, 51 and 94 countries.
- **Choice of K:** The silhouette score was highest at K=2 (0.2729). At K=4 it was 0.2065. The data does not clearly support four clusters.
- **Two components:** The two principal components keep 54.8% of the variance, so the 2D plot leaves out almost half of the spread between countries.
- **Income groups:** The clusters only partly match the World Bank's groups.
  - The richest cluster lines up well: 50 of its 51 countries are High income.
  - The 94-country middle cluster is mixed. It holds 27 High-income economies and 50 Upper-Middle ones.
  - 15 of those 27 High-income economies have at least one value filled with the median. Some of the mixing may come from the imputation and not from the countries themselves.
- **AI-written function:** I checked the function against my results. Every chosen K and all 17 silhouette scores matched. It chose K=2 when K ran from 2 to 10, and K=4 when K ran from 3 to 10.
- **Sensitivity to starting points:** When I used `n_init=10` instead of a single start, the choice for K from 3 to 10 changed from 4 to 5. The K=4 result depends on how K-Means is started, so I would not treat it as settled.
