# FortniteIQ – Player Performance & Playstyle Analysis

A Data Mining ABA project that analyzes Fortnite player statistics using **Orange Data Mining**. The project applies supervised classification to categorize player performance and unsupervised clustering to discover groups of players with similar gameplay statistics.

## Project objectives

- Explore and preprocess Fortnite player statistics.
- Classify player performance using Naive Bayes, Decision Tree, and k-Nearest Neighbours (kNN).
- Compare classifiers using 10-fold stratified cross-validation.
- Group players with K-Means clustering.
- Visualize and interpret player groups using scatter plots, box plots, and silhouette analysis.

## Dataset

The project uses a Fortnite player statistics CSV dataset containing **1,435 player records** and 37 original features.

The analysis focuses on Solo-mode attributes:

- `Solo kd`
- `Solo matches`
- `Solo kills`
- `Solo minutesPlayed`
- `Solo winRatio`

The `Player` field is retained as metadata for identification and is not used as a model input.

> Add the original dataset source and license/usage terms here before redistributing the CSV. Do not upload the dataset unless its license permits redistribution.

## Data preparation

1. Load and inspect the CSV in Orange Data Mining.
2. Select relevant Solo-mode features.
3. Discretize `Solo winRatio` into three equal-frequency intervals for classification:
   - Low interval: below 1.95
   - Middle interval: 1.95–4.65
   - High interval: 4.65 and above
4. Use a separate feature-only branch for clustering.
5. Standardize the clustering features before K-Means.

These are dataset-derived intervals, not official Fortnite skill ranks.

## Classification

Three classifiers were evaluated using **10-fold stratified cross-validation** on 1,435 records.

| Classifier | CA (Accuracy) | F1 | AUC | Precision | Recall |
|---|---:|---:|---:|---:|---:|
| Naive Bayes | **0.656** | 0.653 | 0.819 | 0.655 | 0.656 |
| kNN | 0.579 | 0.585 | 0.760 | 0.602 | 0.579 |
| Decision Tree | 0.622 | 0.624 | 0.735 | 0.627 | 0.622 |

**Naive Bayes achieved the highest classification accuracy (65.6%)** in this experiment. The Confusion Matrix was used to inspect correct and incorrect classifications across the three target intervals.

## Clustering

K-Means was configured with:

- Number of clusters: 3
- Initialization: K-Means++
- Re-runs: 10
- Maximum iterations: 300
- Silhouette distance: Euclidean

The reported **average silhouette score was 0.4610**, indicating moderate cluster separation with some overlap.

Box Plot comparisons of the standardized features showed different cluster profiles:

- **C1:** lower relative KD, kills, matches, and playtime.
- **C2:** higher relative KD and kills.
- **C3:** higher relative matches and playtime.

Cluster labels (C1, C2, C3) are arbitrary. These profiles describe patterns in this dataset and should not be interpreted as official player ranks or causal conclusions.

## Tools and techniques

- Orange Data Mining
- Data preprocessing and discretization
- Naive Bayes
- Decision Tree
- k-Nearest Neighbours (kNN)
- 10-fold cross-validation
- Confusion Matrix
- K-Means clustering
- Scatter Plot, Silhouette Plot, and Box Plot

## Suggested repository structure

```text
gaming-data-mining/
├── Orange-Workflow/
│   └── Gaming_Data_Mining.ows
├── Dataset/
│   └── gaming_data.csv
├── Screenshots/
│   ├── data-table.png
│   ├── classification-results.png
│   ├── confusion-matrix.png
│   ├── kmeans-scatter-kd-matches.png
│   ├── kmeans-scatter-playtime-kills.png
│   ├── kmeans-scatter-matches-kills.png
│   ├── silhouette-plot.png
│   └── box-plots/
└── README.md
```

The structure above is a suggested layout; add the corresponding files before treating the repository as complete.

## How to open the project

1. Install [Orange Data Mining](https://orangedatamining.com/).
2. Download the `.ows` workflow.
3. Open it in Orange.
4. If Orange requests the dataset path, browse to the CSV on your computer.

## Limitations

- Classification predicts a discretized `Solo winRatio` category from the selected player statistics; it does not predict future match outcomes.
- The target intervals are derived from this dataset and are not official Fortnite skill tiers.
- K-Means cluster IDs are arbitrary labels; the descriptions are based on observed feature profiles.
- Box Plot values shown after standardization are relative standardized values, not original game-statistic units.
- Results depend on the dataset and preprocessing choices.

## Project title

**FortniteIQ – Player Performance Classification and Playstyle Clustering Using Data Mining**

