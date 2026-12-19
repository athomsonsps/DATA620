# DATA 620 · Week 10 — News Article Classification (AG News)

Andre Thomson | CUNY School of Professional Studies | Fall 2026

**Question:** Can a model classify a news article using its headline and short description?

I used the labeled AG News corpus (World, Sports, Business and Sci/Tech). I compared a majority-class baseline, Multinomial Naive Bayes and Logistic Regression, selected the best classifier on a development set, and evaluated it on the cleaned official test split.

## Results
| Input | Accuracy | Macro F1 |
|---|---:|---:|
| Full text | 91.96% | 0.9195 |
| Headline only | 81.40% | 0.8139 |
| Description only | 90.75% | 0.9073 |
| Capitalization and whitespace changed | 91.96% | 0.9195 |

Logistic Regression correctly classified 6,980 of 7,590 held-out articles. The largest error was Business predicted as Science/Technology (147 articles). The model is trained on historical news excerpts; similar stories and overlapping categories remain limitations. The stress tests are diagnostic checks on the same test set, not independent validation.

## Files
- [Executed notebook](DATA620_Week10_AG_News_Executed.ipynb)
- [HTML export](DATA620_Week10_AG_News_Executed.html)
- [Presentation](DATA620_Week10_AG_News_CODE_SAY_Presentation.pptx)
- [Dataset source and checksums](DATA_SOURCE.md)
- [Results](results/)

## Reproduce
Use Python 3.12, install `python -m pip install -r requirements.txt`, install Jupyter separately if necessary, then run all cells from this folder. The notebook downloads the CSVs and verifies their published checksums. The source news corpus is not redistributed here.

**Recording:** The course requires a short notebook explainer video. Its URL will be added to the notebook once recorded.

**AI assistance:** ChatGPT assisted with implementation, execution, interpretation and presentation preparation.
