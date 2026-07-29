# Twitter Data Cleaning and Analysis (MDS4)

Reproducible pipeline from raw Twitter CSV to analysis-ready data, VADER sentiment, user similarity, and anomaly-oriented extensions.

**Focus authors:** `cnnbrk` (news) vs `YouTube` (platform). Similarity is computed across all 20 accounts.

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Open `Twitter_Cleaning_and_Analysis.ipynb` and run top to bottom (downloads NLTK `stopwords` / `vader_lexicon` on first run).

## Architecture

![Pipeline architecture](docs/architecture.png)

```text
tweets50k.csv
  -> load + schema checks
  -> clean (drop geo/id, missing, datetime)
  -> visibility / data-gap checks
  -> text clean + stopwords
  -> VADER (compound + label)
  -> teacher-style analyses (focus: cnnbrk vs YouTube)
  -> user similarity (0.5 behavior/sentiment + 0.5 TF-IDF)
  -> sentiment spikes + agglomerative clustering
  -> assertions
  -> export results/ (figures, tables, summary JSON)
```

## Data

- File: `tweets50k.csv` (~52,543 tweets, 20 accounts; retweets neglected)
- Source: [Harvard Dataverse](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/JBXKFD)
- Core fields: `author`, `content`, `date_time`, `language`, `number_of_likes`, `number_of_shares`
- Dropped for analysis: `country`, `latitude`, `longitude`, `id` (mostly missing / unused)

### Quality assumptions

- `date_time` is stored as `DD/MM/YYYY HH:MM` and parsed with `format='%d/%m/%Y %H:%M'`. Without an explicit format, pandas may treat values as US `MM/DD` and drop (or mis-parse) a large share of rows; with the correct format, essentially all timestamps parse and ~52.5k rows remain analysis-ready.
- Missing `content` / `author` / residual unparseable `date_time` rows are dropped.
- Account time spans still differ (e.g. `cnnbrk` is short); trends and similarity should be interpreted with that visibility gap in mind.
- Paper-facing tables/figures are exported under `results/` (`pic/`, `csv/`, `summary_for_paper.json`) when the notebook is run end-to-end.

## Algorithms

### VADER

Rule/lexicon sentiment for social short text (`nltk` `SentimentIntensityAnalyzer`). We store `compound` and map labels with ±0.05 thresholds (same as the course example notebook). Limits: lexicon coverage, sarcasm, non-English tweets.

### User similarity

Per-author features: posting rate, length, likes/shares, language diversity, mean/std compound, pos/neu/neg rates.  
`S_beh` = cosine after `StandardScaler`.  
`S_txt` = TF-IDF (`no_stopwords`) cosine.  
`S = 0.5 * S_beh + 0.5 * S_txt`.

### Extensions

1. Visibility / data-gap checks (counts, span_days, null rates)  
2. Sentiment spikes: monthly compound z-score, `|z| >= 2`  
3. Agglomerative clustering on scaled behavior/sentiment features (k via silhouette 3–6)

## Results & limitations

See executed outputs in `Twitter_Cleaning_and_Analysis.ipynb` and exported artifacts in `results/` (figures/tables for volume, sentiment, similarity heatmap, spikes, clusters).

Limitations: unequal time windows across accounts; VADER on non-English text; TF-IDF ignores word order; similarity is descriptive, not a proven bot detector.

## Documentation split

- **This README:** technical system documentation for reviewers.  
- **Paper files:** [file/学期论文终稿_EN.md](file/学期论文终稿_EN.md) and `Twitter Account Behaviour Comparison — Term Paper Yue Ma.pdf` contain the academic write-up and paper-facing figures.
