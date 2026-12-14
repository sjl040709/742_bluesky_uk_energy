# Data availability

Raw and cleaned post-level data are **not** included in this repository. They contain public post text and could allow re-identification, so they are withheld to protect user privacy.

Aggregate results are in [`../results/`](../results/):

- `table1_overall.csv` – overall VADER sentiment distribution
- `table2_by_group.csv` – sentiment by keyword group
- `table2_group_sizes.csv` – posts per keyword group
- `kappa.txt` – Cohen's κ, confusion matrix, per-class precision/recall
- `compound_hist.png` – VADER compound-score distribution

The notebook can re-collect the data from Bluesky's public AppView endpoint (`app.bsky.feed.searchPosts`) for the window January 2025–June 2026, subject to rate limits and API availability. Author handles and DIDs are not analysed.
