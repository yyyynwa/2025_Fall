# TAICA Data Mining

## Course Overview
NTHU ISA5810, Fall 2025. Data mining techniques, algorithms, and applications in modern
data science.

## Notebooks

11 notebooks across the labs, a scraper, and **two separate competitions** — worth
keeping apart, because they are entirely different tasks that happen to share a course.

### `notebooks/lab1/` — 1
`lab1.ipynb` (was `p2.ipynb`): scientific-computing libraries, data transformation,
visualisation, and frequent-pattern mining on `fetch_20newsgroups`.

### `notebooks/lab2-emotion/` — 7
Lab 2, which *is* the emotion-classification competition: predicting emotion labels over
the `EMO` dataset (`data_identification.csv`, `emotion.csv`).

- The four Lab 2 Phase 2 master notebooks (main and bonus; two revisions of each, one
  from each Google account)
- `subm_c.ipynb`, `subm_c23.ipynb`, `subm_g.ipynb` — the submission runs, which read
  like a leaderboard chase: disgust-class reweighting, confusion-targeted fixes, and
  finally a RoBERTa + classical ensemble. One cell records `0.6338 → target 0.640-0.645`.

### `notebooks/scraping/` — 1
`amazon_reviews_selenium_scraper.ipynb` (2025-11-18): Selenium with a managed
ChromeDriver plus BeautifulSoup, targeting `Frozen_2013_10_10_Reviews.txt` — the Amazon
Fine Food Reviews set used in the text-mining sessions.

### `notebooks/esun-alert-account/` — 2
The **E.SUN (玉山) alert-account prediction competition** — a different task entirely:
flagging suspicious bank accounts rather than classifying text.

`alert_account_detection_v8.ipynb` labels itself `警示帳戶偵測系統 - v8.1 -
高階組合特徵優化版`, so it had been through at least eight rounds of feature work. It
builds:

1. Base features over `acct_transaction.csv`, `acct_alert.csv`, `acct_predict.csv`
2. **Graph features** — accounts and transactions as a NetworkX directed graph, giving
   in-degree, out-degree and PageRank per account
3. **Out-of-fold target encoding**, so the encoding cannot leak the label
4. **SMOTE**, since alert accounts are rare
5. Logistic regression as the floor, then CatBoost / LightGBM / XGBoost, scored under
   stratified K-fold on **average precision** rather than accuracy
6. joblib persistence of the fitted matrices

`esun_feature_plan.ipynb` (2025-12-11) is the planning side of the same competition —
pure markdown, no code. It sets out the base features (transactions per account, total
sent/received, sum/avg/min/max of amounts) and then the correction that mattered:
**transaction amounts are recorded in different currencies and have to be normalised
first**. It was separated from its own implementation for a while — see the note below.

> Both of these spent a while misfiled. They were swept out of Google Drive as
> `Untitled11.ipynb` and `Untitled12.ipynb` and landed in the peptide-toxicity
> repository's `scratch/`; their content gave away that they were not peptide work, but
> not which course they belonged to. They also came from different Google accounts, so
> nothing tied the plan to its implementation.

## Credentials

`notebooks/lab2-emotion/DM2025-Lab2-Master-Phase_2_Bonus__1.ipynb` had a **Gemini API
key** assigned straight to `os.environ["GOOGLE_API_KEY"]`, overriding the `load_dotenv()`
the notebook already does. It is redacted here, but **the original is still live** —
revoke at <https://aistudio.google.com/apikey> (it is an AI Studio key, so it may not
appear in the Cloud Console credentials list).

## Folder Structure
- **Lecture/**: Weekly lecture materials and slides
- **Assignments/**: Homework and assignments
- **Projects/**: Course projects and implementations  
- **Notes/**: Personal study notes
- **Resources/**: Additional materials and references
