# Clustering archive: alternative models (saved 2026-12-02)

Results of all clustering models that are no longer in `MASTERFILE.ipynb` (hierarchical clustering and k-means on other features), so the report text can refer to them. All computed on the same 277 river stations and the 1,284 complete days of `master_df`.

## Files

- `alternative_models_k2-8.csv`: one row per model and k (2 to 8).
  - `silhouette`: mean silhouette on the model's own input.
  - `sizes`: stations per cluster.
  - `within_corr`: mean correlation of the daily series between two stations of the same cluster.
  - `neighbours_same`: share of each station's 5 nearest stations (km) in the same cluster; `neighbours_chance`: the same share expected by chance from the cluster sizes.
  - `ARI_vs_baseline_k3`: agreement with the final k-means clusters (daily series, k = 3).

## Models

- **k-means baseline (daily series)**: final model; standardised daily average level, best of 5 seeds x 200 restarts.
- **hierarchical single / complete / average / ward**: agglomerative clustering on the same standardised daily series (Euclidean distance).
- **k-means X_mag4**: p99_rel, exceed_mean, exceed_max, rl10 (levels relative to the station: (level - median) / IQR); X_exc: exceed_mean, exceed_max; X_magloc: p95_rel, p99_rel, exceed_mean, exceed_max, rl10 + latitude/longitude with weight 2; location only: latitude, longitude. Features clipped to the 1st-99th percentile and standardised; k-means++ with 50 restarts.

## Key numbers for the report

| Model | k | Silhouette | Cluster sizes | Neighbours in same cluster (chance) | Within-cluster correlation | ARI with final |
|---|---|---|---|---|---|---|
| **k-means, daily series (final)** | **3** | **0.182** | **134, 84, 59** | **0.88 (0.37)** | **0.718** | **1.00** |
| Hierarchical, single | 3 | 0.297 | 275, 1, 1 | 0.98 (0.98) | 0.603 | 0.00 |
| Hierarchical, average | 3 | 0.298 | 274, 2, 1 | 0.98 (0.98) | 0.606 | 0.00 |
| Hierarchical, complete | 3 | 0.210 | 271, 5, 1 | 0.97 (0.96) | 0.608 | 0.00 |
| Hierarchical, Ward | 3 | 0.160 | 145, 73, 59 | 0.84 (0.39) | 0.709 | 0.62 |
| k-means, X_mag4 | 2 | 0.593 | 214, 63 | 0.76 (0.65) | 0.632 | 0.16 |
| k-means, X_exc | 2 | 0.620 | 220, 57 | 0.78 (0.67) | 0.631 | 0.15 |
| k-means, X_magloc | 3 | 0.328 | 146, 72, 59 | 0.85 (0.39) | 0.706 | 0.69 |
| k-means, location only | 3 | 0.403 | 116, 97, 64 | 0.95 (0.35) | 0.691 | 0.50 |

Magnitude features are measured relative to the station's IQR and depend strongly on it (Spearman correlation with the IQR in m: p99_rel -0.46, exceed_mean -0.49, exceed_max -0.43, rl10 -0.48; with longitude +0.42 to +0.54). The group of 63 strongly rising stations (X_mag4, k = 2) has a median IQR of 0.16 m compared with 0.28 m and contains no loch; neither location, response speed (lag-1 autocorrelation) nor IQR predicts the group better than the majority class (75-79% vs 77%).

## Previous report text (removed from the notebook)

<!-- old notebook cell 627ecb93 -->

## 7.1 Clustering: k-means and hierarchical clustering (Pierrick)

### Model choice

We compare two clustering algorithms on the standardised water level series (see Feature Engineering): **k-means** and **hierarchical clustering**. K-means assigns each station to the nearest of k cluster centres and minimises the within-cluster sum of squares; its centres can be read as a "typical" water level pattern per cluster. Hierarchical clustering starts with every station as its own group and repeatedly merges the two most similar groups, which produces a dendrogram showing the grouping at every number of clusters. How the similarity of two groups is measured is defined by the linkage; we compare single, complete and average linkage. Both methods group stations whose levels rise and fall at the same times.

Both methods also need a dissimilarity between two stations. We use the squared Euclidean distance between the standardised series, for which k-means is defined: its cluster centres are means, and the mean is the point with the smallest squared Euclidean distance to all stations of a cluster. For standardised series, this distance is equivalent to the cosine dissimilarity (one minus the correlation), so it compares the timing of rises and falls. For hierarchical clustering, which accepts any dissimilarity, we also test the absolute (Manhattan) and the cosine dissimilarity. We first tune k-means, then fit hierarchical clustering and compare both approaches on the same criteria (Table 4).

We also considered clustering on per-station summary statistics (mean, standard deviation, skewness). We rejected this because these statistics are dominated by river size and were heavily distorted by the measurement errors described above, whereas the full time series captures *when* rivers respond.

### Number of clusters

The elbow curve (Figure 2, left panel) decreases smoothly without a clear kink, and the silhouette scores are low for all k (between 0.14 and 0.18, Figure 2, right panel).

<p align="center">
  <img src="Images/Figure2_k.png" width="50%">
</p>
<p align="center"><em>Figure 2: Elbow curve (left) and silhouette score (right) of k-means for k = 2 to 10 (best of five seeds with 200 restarts each).</em></p>

This indicates that the stations form a continuum rather than sharply separated groups. Since no single criterion is decisive, we compare all values of k on four criteria (Table 3): separation (silhouette), reproducibility across five random seeds with 200 restarts each, stability when the model is refitted on a random half of the days (both measured by the mean adjusted Rand index, ARI; 1 means identical clusters), and the size of the smallest cluster.

<div align="center">

| k | Silhouette | Silhouette on half of the days (mean ± SD) | ARI between seeds | ARI on half of the days | Smallest cluster |
|---|---|---|---|---|---|
| 2 | 0.162 | 0.166 ± 0.003 | 1.000 | 0.936 | 105 |
| **3** | **0.182** | **0.181 ± 0.006** | **0.990** | **0.837** | **59** |
| 4 | 0.157 | 0.165 ± 0.006 | 0.982 | 0.660 | 54 |
| 5 | 0.172 | 0.173 ± 0.006 | 0.998 | 0.882 | 37 |
| 6 | 0.181 | 0.167 ± 0.022 | 0.950 | 0.795 | 28 |
| 7 | 0.142 | 0.147 ± 0.014 | 0.910 | 0.721 | 28 |
| 8 | 0.147 | 0.146 ± 0.007 | 0.874 | 0.670 | 17 |
| 9 | 0.148 | 0.147 ± 0.004 | 0.786 | 0.664 | 17 |
| 10 | 0.143 | 0.144 ± 0.006 | 0.818 | 0.725 | 15 |

*Table 3: Comparison of the number of clusters k.*

</div>

**How to read the silhouette.** A common rule of thumb (Kaufman and Rousseeuw, 1990) reads an average silhouette above 0.7 as a strong structure, 0.5 to 0.7 as a reasonable structure, 0.25 to 0.5 as a weak structure, and below 0.25 as no substantial structure. All our values (0.14 to 0.18) lie in the lowest range. The rivers therefore do not form naturally separated groups; as shown in the comparison of approaches below, they form a continuum, and the clusters divide this continuum into regions of similar behaviour. This is why we do not simply choose the k with the highest silhouette. The differences between the best values (k = 3: 0.182, k = 6: 0.181, k = 5: 0.172) are small compared with how much the silhouette varies when the model is refitted on half of the days, and the high value of k = 6 does not hold up there (0.167 ± 0.022). The silhouette alone therefore does not settle the choice, but it favours k = 3, the only value whose high silhouette also holds on half of the days (0.181 ± 0.006).

The stability criteria leave k = 2, k = 3 and k = 5 as candidates; all other values are clearly less stable on half of the days (ARI 0.80 or lower, Table 3). k = 2 is the most stable solution (ARI 0.94), but its silhouette is clearly lower (0.162) and it only separates the east from the west of Scotland. k = 5 is slightly more stable than k = 3 on half of the days (0.88 compared with 0.84), but its silhouette is lower (0.172 compared with 0.182) and its smallest cluster contains only 37 stations. We therefore choose **k = 3**, which separates the stations best and is still stable. The solutions for different k are approximately nested: k = 5 mainly divides the eastern cluster of k = 3 into the south-east and the north-east and separates Tayside, which lies between the southern and the eastern cluster. It can therefore serve as a finer regional subdivision where more detail is needed. k = 4 is a poor choice: it is the least stable value up to k = 8 on half of the days (0.66).


---

<!-- old notebook cell 58fb6c6c -->

With k = 3, the result depends only little on the seed: with a single initialisation, the within-cluster sum of squares (inertia) ranges from 105,532.7 to 105,617.0 (Figure 3). With 200 restarts, two seeds reach the lowest inertia (105,531.7) and the other two a nearly identical solution (105,532.3) that differs in the assignment of only a few stations (ARI 0.98). For the final model we use **200 restarts** per seed and keep the best of the four seeds. The clusters are numbered by size, from cluster 0 (largest) to cluster 2 (smallest).


---

<!-- old notebook cell hier-intro -->

### Hierarchical clustering

As a second algorithm we use agglomerative hierarchical clustering. It starts with every station as its own cluster and repeatedly merges the two closest clusters. The *linkage* defines the distance between two clusters A and B; we compare the three standard choices:

- **Single linkage:** the smallest distance between a station in A and a station in B.
- **Complete (maximum) linkage:** the largest distance between a station in A and a station in B.
- **Average linkage:** the average distance over all pairs of stations from A and B.

Unlike k-means, hierarchical clustering needs no random initialisation, so the result is deterministic. Figure 4 shows the dendrogram of each linkage, cut at the number of clusters with the best silhouette score and, for comparison, at k = 3 as for k-means.

---

<!-- old notebook cell hier-compare-intro -->

<p align="center">
  <img src="Images/Figure4a_single.png" width="32%">
  <img src="Images/Figure4b_complete.png" width="32%">
  <img src="Images/Figure4c_average.png" width="32%">
</p>
<p align="center"><em>Figure 4: Dendrograms of hierarchical clustering with (a) single, (b) complete and (c) average linkage, showing the last 40 merges. Coloured branches: clusters at the number of clusters with the best silhouette score (dashed line); dotted line: cut into three clusters.</em></p>

For all three linkages the best silhouette is reached with only two clusters, and the dendrograms show why. With **single linkage** (Figure 4a), the tree is a staircase: at almost every step a single station or a small group joins one large cluster, and the last merges attach a few isolated stations. Because two clusters merge as soon as *one* pair of stations is similar, the large cluster keeps growing (chaining), and the best "partition" simply separates the most unusual stations from the rest. **Average linkage** (Figure 4c) looks similar, only slightly less extreme, because averaging over all pairs dampens but does not remove this effect. **Complete linkage** (Figure 4b) produces the most branched tree, because two clusters merge only when *all* their stations are close. Even so, its cut into three clusters leaves 271 of 277 stations in one cluster, and because each merge depends on the single most dissimilar pair of stations, the tree changes strongly when the data change slightly.

**Other dissimilarities.** The cosine dissimilarity gives the same clusters as the Euclidean distance for all three linkages (output of the cell above), because for standardised series the Euclidean distance increases strictly with one minus the correlation. The absolute (Manhattan) dissimilarity changes complete linkage (clusters of 162, 112 and 3 stations; ARI with k-means 0.37), but not the overall picture: with every dissimilarity and every linkage, at least one cluster contains three stations or fewer.

### Comparison of approaches

We compare all approaches with k = 3 on the same standardised series, using four criteria (Table 4):

- **Silhouette:** how much closer stations are to their own cluster than to the nearest other cluster (−1 to 1, higher is better). We report it both on the data each model was fitted to and on the standardised series `X`; only the second compares all approaches on the same distances.
- **Within-cluster correlation:** the average correlation between the water level series of two stations in the same cluster.
- **Stability:** we refit each approach on a random half of the days, 20 times, and compare the result with the clusters from all days (mean ARI). A stable clustering reflects the rivers' behaviour rather than particular events in the sample.
- **Smallest cluster:** very small clusters are of little use for regional planning.

---

<!-- old notebook cell compare-final -->

<div align="center">

| Approach | Silhouette on its own data | Silhouette on X | Within-cluster correlation | Stability (ARI) | Cluster sizes | ARI with k-means |
|---|---|---|---|---|---|---|
| **k-means (final)** | **0.182** | **0.182** | **0.718** | **0.84** | **134, 84, 59** | **1.00** |
| k-means, robust standardisation | 0.159 | 0.175 | 0.715 | 0.82 | 137, 73, 67 | 0.825 |
| k-means, average + min + max | 0.162 | 0.182 | 0.718 | 0.88 | 134, 84, 59 | 1.00 |
| k-means, months weighted equally | 0.184 | 0.183 | 0.719 | 0.83 | 136, 82, 59 | 0.95 |
| k-means, gaps ≤ 3 days interpolated | 0.187 | 0.182 | 0.720 | 0.93 | 134, 82, 61 | 0.925 |
| k-means, seasonal cycle removed | 0.184 | 0.183 | 0.721 | 0.89 | 135, 77, 65 | 0.91 |
| k-means, no standardisation | 0.435 | 0.003 | 0.596 | 0.91 | 197, 79, 1 | 0.02 |
| Hierarchical, complete | 0.210 | 0.210 | 0.608 | 0.46 | 271, 5, 1 | ≈ 0 |
| Hierarchical, average | 0.298 | 0.298 | 0.606 | 0.68 | 274, 2, 1 | ≈ 0 |
| Hierarchical, single | 0.297 | 0.297 | 0.603 | 0.57 | 275, 1, 1 | ≈ 0 |

*Table 4: Comparison of clustering approaches with three clusters. Silhouette on its own data: computed on the matrix the model was fitted to; silhouette on X: computed on the standardised series used by the final model, so that all partitions are compared on the same distances. ARI with k-means: agreement with the final k-means clusters (1 = identical).*

</div>

**Why a higher silhouette is not better here.** The four approaches with a clearly higher silhouette (0.21 to 0.44, on their own data) give no useful groups: each puts almost all stations into one or two clusters and separates one to five unusual stations (cluster sizes in Table 4). Without standardisation, a single station with a high gauge level forms a cluster of its own, and the hierarchical methods leave 271 to 275 of the 277 stations in one cluster. A high silhouette here only shows that a few stations are far from all others, not that the stations form groups. We therefore choose the model on several criteria together: silhouette, within-cluster correlation, stability and clusters of useful size.

**Hierarchical clustering.** None of the three linkages produces a usable grouping. All three reach a higher silhouette than k-means, but only because they leave almost all stations (275, 274 and 271 of 277 for single, average and complete linkage) in one large cluster and split off two to six individual stations; their within-cluster correlation is correspondingly lower (0.60 to 0.61 compared with 0.72). For single linkage this is the chaining effect: one similar pair of stations is enough to merge two clusters, so one cluster keeps absorbing the others; average linkage is affected in a weaker form, because a few very dissimilar stations stay far from all others. All three are also clearly less stable than k-means (ARI 0.46 to 0.68 on random halves of the days); complete linkage is the least stable, because each merge is decided by the single most dissimilar pair of stations and is therefore sensitive to individual events. K-means is the only approach that divides all stations into groups of useful size.

**Why do hierarchical clustering and k-means disagree so much?** The difference is not caused by the implementation: as a check, Ward's linkage, which like k-means minimises the within-cluster sum of squares, agrees reasonably well with k-means (ARI 0.62). The difference lies in the data. The hierarchical methods split off the stations that are far from all others: Garry (Ness) at Craigard and Earn at Aberuchill (all three linkages), Moriston at Levishie (average and complete linkage) and three stations on the River Lyon (complete linkage). The stations split off by single and average linkage are about three times as far from their nearest neighbour as a typical station (39 compared with 12). These rivers lie below large lochs or in hydropower schemes, which suggests that their flow is regulated and therefore does not follow the weather like that of their neighbours. Apart from these few stations, the rivers form a continuum rather than separate groups (see Table 5). Single and average linkage only split where there is a gap, and apart from these outliers there is none. K-means instead divides the continuum into regions of similar behaviour, which is what is needed for regional planning, even though the boundaries between the regions are gradual.

**Standardisation.** Without standardisation, k-means is stable (0.91), but only because it sorts the stations by their typical water level: one cluster contains a single station with a mean level of 8 m, and the other two divide the remaining stations by level (medians 0.4 and 0.8 m). On its own unscaled data this partition even has the highest silhouette of all approaches (0.435), because levels of very different height are easy to separate; on the standardised series it is close to zero (0.003), so the stations in a cluster do not behave alike. This shows why silhouettes can only be compared on the same data, and why Table 4 reports both.

We therefore choose **k-means with k = 3** on the standardised series as the final model.

### Final clusters

The final clusters contain 134, 84 and 59 stations (Figure 5). Although the clustering used no location information, the clusters are clearly **spatially coherent** on the map. This suggests that neighbouring rivers respond to the same weather systems. The clusters are characterised in the next section.

<p align="center">
  <img src="Images/Figure5_map.png" width="40%">
</p>
<p align="center"><em>Figure 5: Final k-means clusters (k = 3) on a map of Scotland. Each point is one monitoring station.</em></p>

---

<!-- old notebook cell final-quality-md -->

**How distinct are the clusters?** Table 5 shows how well each cluster is separated. Cluster 0 (south and centre) is the most distinct: no station is closer to another cluster (silhouette 0.25), and its stations are strongly correlated with each other (0.75). Cluster 1 (east) is moderately distinct (silhouette 0.15; 6% of its stations are on average closer to another cluster). Cluster 2 (north-west) is the least distinct and the least homogeneous: one in five of its stations has a negative silhouette, and the within-cluster correlation is only 0.59, as expected for many small, fast-responding catchments that react to local showers. The stations with the lowest silhouette lie near the cluster boundaries on the map, for example Dee at Mar Lodge and Tromie at Tromie Bridge in the Cairngorms.

<div align="center">

| Cluster | Region | Stations | Silhouette | Stations with negative silhouette | Within-cluster correlation |
|---|---|---|---|---|---|
| 0 | South and centre | 134 | 0.25 | 0% | 0.75 |
| 1 | East | 84 | 0.15 | 6% | 0.69 |
| 2 | North-west Highlands and islands | 59 | 0.07 | 20% | 0.59 |

*Table 5: Separation of the final clusters. For comparison, the average correlation between stations of different clusters is 0.53.*

</div>

The typical patterns of the clusters (their centres) are also strongly correlated with each other, from 0.68 to 0.78; they are least similar for the east and the north-west (0.68). The clusters therefore describe a gradual change across Scotland, from the wet, fast-responding north-west to the drier, slowly responding east, rather than sharply separated types of river. The boundaries between clusters should be read as approximate.


---

<!-- old notebook cell silhouette-check-md -->

**Visual check of the solution.** The silhouette is highest at k = 3, but the best value is not necessarily a good one, so we also check the solution visually and against a null model (Figure 6). For every k, the silhouette of the river data lies clearly above that of simulated data with the same correlations but no clusters (panel d; at k = 3: 0.18, compared with at most 0.10 in 95% of the null samples), so the clusters are not an artefact of the method. Cluster 0 contains no badly assigned station, whereas 12 of the 17 stations with a negative silhouette belong to the north-west cluster (panel b). These stations lie where the clusters meet: their median distance to the nearest station of another cluster is 27 km, compared with 50 km for well-assigned stations (panel a). In the space of the first two principal components, the stations form one connected band rather than separate clouds (panel c). The clusters are therefore real, but their boundaries are gradual.

<p align="center">
  <img src="Images/Figure6_silhouette.png" width="70%">
</p>
<p align="center"><em>Figure 6: Visual check of the k-means solution (k = 3). (a) Silhouette of every station on the map; red: closer on average to another cluster. (b) Silhouette of every station, sorted within each cluster; dashed line: mean. (c) Stations in the space of the first two principal components; circles: negative silhouette. (d) Mean silhouette against k for the river data and the 95th percentile of a null model with the same correlations but no clusters.</em></p>

