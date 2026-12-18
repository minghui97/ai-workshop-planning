# Planning two AI coding workshops

How much seating should be flexible?

[Read on Medium](https://medium.com/@minghuihuang97/how-many-seats-should-you-save-for-someones-first-ai-coding-session-d62130cf39de) · [Offline article](Article.md) · [Executed notebook](Analysis.ipynb)

The study models current use as a proxy for room demand among professional developers. There is no attendance outcome. The two remote examples suggest 64 or 74 current users per 100. On 11,714 held-out answers the context model reduces probability error from 0.23242 to 0.22292 but correctly identifies only 733 of 4,304 non-users. Let participants choose.

## Replay

From this folder with Python 3.12.16 on Windows and a fresh environment, run the following. After installing dependencies, the survey projection works offline. The notebook regenerates the split, predictions and fitted model locally. The notebook overwrites the derived files in the working copy.

```powershell
python -m pip install -r requirements.txt
python -m nbconvert --to notebook --execute --inplace Analysis.ipynb
```

Use pandas and NumPy for data preparation, scikit-learn for the encoder, regression and metrics, joblib for persistence, Matplotlib and seaborn for figures, and Jupyter for execution. Only load trusted model files.

## Files and credit

- [Survey projection](survey.csv.gz) contains all 65,437 ResponseIds and six fields. Source and acknowledgment: [Stack Overflow Developer Survey 2024, results.csv and schema.csv](https://github.com/StackExchange/Survey/tree/main/packages/archive/2024). To recreate in a fresh copy, provide results.csv and omit the projection. Section 2 checks the raw SHA-256. Including both tests exact frame equality. The projection retains only the response key and the six survey fields needed to run the analysis.
- The generated `split.csv` holds every labelled professional ID, binary outcome and partition. The generated `predictions.csv` records probabilities, missingness and paired outcomes. [Metrics](metrics.json) contains counts, scores and scenario estimates.
- [Effects](effects.csv) compares supported levels. [Scenario](scenario.csv) includes the two constructed inputs. The locally fitted `workshop.joblib` consumes the six columns from prepare. Regenerate it with the [pinned packages](requirements.txt).
- [Intent](intent.png) and [audit](audit.png) are notebook outputs used in the article. The project brief comes from Udacity. The notebook and article are original study work created with Codex assistance. No starter was provided.

## Data attribution

This analysis uses the [Stack Overflow 2024 Developer Survey](https://survey.stackoverflow.co/2024/) from Stack Exchange, Inc. The seven-column extract and derived databases are available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Individual contents are covered by the [Database Contents License 1.0](https://opendatacommons.org/licenses/dbcl/1-0/). See the [publisher's data notice](https://github.com/StackExchange/Survey#license-and-data-attribution). The estimates and workshop recommendation are independent of Stack Overflow.
