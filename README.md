# Breast cancer outcomes | Classification and regression

How much does a model learn when one outcome accounts for almost 85% of the test set? This project compares classification methods for recorded mortality status and separately estimates survival months for records marked deceased.

Adapted from my University of Westminster Machine Learning and Data Mining coursework. This is an educational analysis of a supplied dataset. It is unsuitable for clinical use.

## What the test results show

The tuned logistic regression model correctly classified 1,024 of 1,206 test records. A baseline that always predicted “Alive” would get 1,021 right. The model identified only 24 of 185 deaths (13.0% recall), missing 161. Accuracy alone hides that weakness.

| Classifier | Test accuracy |
| --- | ---: |
| Always predict Alive | 84.66% |
| Logistic regression | 84.99% |
| Logistic regression after grid search | 84.91% |
| K-nearest neighbours | 82.26% |
| Soft voting (logistic regression and Gaussian Naive Bayes) | 79.60% |
| Gaussian Naive Bayes | 79.02% |

Five-fold grid search optimised accuracy. On this split, tuning produced one fewer correct prediction than the original model.

### Survival months

Of 4,024 input rows, 4,019 remained after cleaning. The regression exercise used only the 616 records marked deceased, including 185 in the regression test set.

| Regressor | Mean absolute error (months) | Test R² |
| --- | ---: | ---: |
| Multiple linear regression | 20.23 | −0.008 |
| Full decision tree | 29.06 | −1.055 |
| Depth-limited tree (5) | 21.38 | −0.137 |

Limiting tree depth reduced the average absolute error by 7.68 months. All three negative R² scores show that even the strongest model fell short of a constant reference using the test-set mean. Restricting the sample to recorded deaths and excluding observations above 120 months limits interpretation. This analysis cannot estimate survival for the whole cohort.

### How much simpler was the smaller tree?

Both exported trees started from 431 training records and split first on oestrogen receptor status. The depth limit reduced the node count by 94% and the test mean absolute error by 26%. These changes are consistent with less overfitting on this split.

| Tree | Nodes | Leaves | Leaves with one training record |
| --- | ---: | ---: | ---: |
| Full | 825 | 413 | 395 |
| Depth-limited | 49 | 25 | 8 |

The diagrams are excluded because single-record leaves show observed survival times. Run notebook 03 locally to inspect both SVGs.

### Data checks

I compared regenerated tables with the coursework exports after CSV parsing. All values, columns and row order matched in the cleaned table (4,019 × 18), classification table (4,019 × 14) and regression table (616 × 14). Only the two modelling tables are written by this portfolio version. Both exclude the record identifier.

## Run privately

Use Python 3.12. Place an authorised copy of the original CSV at `data/input.csv`. The dataset is excluded. From this folder on Windows, run:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyter lab
```

Open the notebooks in order using the environment above. Each kernel should start in the notebooks folder.

1. **01_preprocessing** checks labels, missingness and inconsistent records, then writes the two encoded datasets to the data folder. Survival months are excluded from the classification features.
2. **02_classification** compares three classifiers, examines errors and tunes logistic regression.
3. **03_ensemble_and_regression** combines classifier probabilities and compares linear and tree regression. Full tree diagrams are best viewed in the exported SVG files.

## What I would improve

- Split the raw data first and fit preprocessing inside each training fold. The coursework encoded categories before the split. Use one-hot encoding for unordered features and scale distances for KNN.
- Select a decision threshold using validation data. Compare recall, precision and balanced accuracy against a dummy classifier. Reserve a fresh test set for final evaluation because the original comparison used test scores for selection.
- Check the reason for the 120-month cutoff and consider methods that account for censored observations if follow-up information permits.

## Provenance and privacy

Private review copy. The notebooks retain teaching-material acknowledgements. Paths and plot sizing were adapted, the redundant L2 parameter was omitted, and the individual case demonstration and full cleaned data export were removed. Code cells were tested sequentially with the supplied dataset, with interactive display suppressed. Results may vary by library version.

Clear notebook outputs before committing any rerun. Output cells may expose individual records. Check university sharing rules and rights to teaching materials before making this repository public.
