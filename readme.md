# Twitter Data Cleaning and Analysis (MDS4)

Reproducible pipeline from raw Twitter CSV toward analysis-ready data, sentiment, user similarity, and anomaly-oriented extensions.

**Focus authors:** `cnnbrk` (news) vs `YouTube` (platform).

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Open `Twitter_Cleaning_and_Analysis.ipynb` and run cells top to bottom.

## Data

- File: `tweets50k.csv` (~52k tweets, 20 accounts)
- Source: [Harvard Dataverse](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/JBXKFD)

## Status

Project setup skeleton (GitHub issue #3). Cleaning, VADER, similarity, docs, and term paper will be added in later commits (#4–#8).

## Documentation

- This README: technical documentation (to be expanded in #7).
- `term_paper.md`: academic term paper (planned in #8; separate from README).
