# COMM742 – Bluesky UK Energy Transition Sentiment Analysis

Code and aggregate outputs for a pilot study of sentiment polarity in UK energy-transition discourse on Bluesky, submitted for **COMM742: Introduction to Computational Social Science Methods** (University of Liverpool, 2026/27).

## What is in this repository

| Path | Contents |
|---|---|
| `742_bluesky_uk_energy.ipynb` | Data collection, preprocessing, VADER scoring, manual validation (Cohen's κ, confusion matrix), and result tables |
| `results/table1_overall.csv` | Overall VADER sentiment distribution |
| `results/table2_by_group.csv` | Sentiment distribution by keyword group |
| `results/table2_group_sizes.csv` | Posts per keyword group |
| `results/kappa.txt` | Cohen's κ, confusion matrix, per-class precision/recall |
| `results/compound_hist.png` | VADER compound-score distribution |
| `data/README.md` | Note on data availability and privacy |
| `requirements.txt` | Python dependencies |

## Data collection

- **Source:** Bluesky public AppView endpoint `app.bsky.feed.searchPosts` (no authentication).
- **Window:** January 2025 – June 2026.
- **Collected:** 13 December 2026.
- **Keyword groups:** `"energy bills" UK`, `"net zero" UK`, `"heat pump" UK`, `"renewable energy" UK`, `"clean energy" UK`.
- **Final corpus:** 6,921 posts from 3,403 accounts.

The `UK` term was used as a search term, not a geo-location filter; author location was not verified. Only public posts were collected. Author handles and DIDs were not analysed.

## Key results

| Metric | Value |
|---|---:|
| Overall VADER labels (N = 6,921) | 60.5% positive, 20.8% negative, 18.7% neutral |
| Human validation (n = 132) | Cohen's κ = 0.350 ("fair") |
| Human-negative posts read as positive | 24/49 (49.0%) |
| Positive-label precision | 0.41 |
| Positive / neutral / negative recall | 0.95 / 0.29 / 0.49 |

The central finding is a **systematic positive bias** in VADER for this discourse: lexical polarity is not the same as discursive stance.

## How to run

1. Open `742_bluesky_uk_energy.ipynb` in Google Colab or Jupyter.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Change `DRIVE_DIR` in the notebook to a local output folder (the original used Colab's `/content/bluesky_uk_energy/`).
4. Run the notebook from top to bottom. The collection cells require network access to `api.bsky.app`; results will vary if the API's index changes.

The notebook writes intermediate CSVs (`raw_*.csv`, `raw_combined.csv`, `clean.csv`, `analyzed.csv`, `validation_sample.csv`). These are **not** committed to this repository; see `data/README.md`.

## Data availability and ethics

Only public posts were collected; private messages were not accessed. Author handles/DIDs were not analysed. Raw and cleaned post-level data are **not** shared here because they contain public post text and could allow re-identification. Aggregate outputs are provided in `results/`, and the notebook can re-collect the data from the public API.

The study was assessed as low-risk under the course's ethics frameworks (AoIR, 2020; BPS, 2021; University of Glasgow, n.d.).

## License

Code: MIT License. See `LICENSE`.

## Citation

If you refer to this pilot, please cite the accompanying essay (2026):

*Sentiment Polarity in UK Energy Transition Discourse on Bluesky: An Exploratory Validation of VADER*. COMM742 coursework, University of Liverpool.
