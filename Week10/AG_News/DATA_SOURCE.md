# AG News — dataset source and reproducibility

AG News is a four-category news classification benchmark (World, Sports, Business, Sci/Tech), described in Zhang, Zhao & LeCun (2015), *Character-level Convolutional Networks for Text Classification*: https://arxiv.org/abs/1509.01626

Original benchmark CSV mirror:
- Training: https://raw.githubusercontent.com/mhjabreel/CharCnn_Keras/master/data/ag_news_csv/train.csv
- Test: https://raw.githubusercontent.com/mhjabreel/CharCnn_Keras/master/data/ag_news_csv/test.csv
- Repository: https://github.com/mhjabreel/CharCnn_Keras/tree/master/data/ag_news_csv
- Dataset description: https://huggingface.co/datasets/ganqu/openbackdoor/blob/main/agnews/readme.txt

Each CSV has three fields: numeric class label, headline/title, short description. Training has 120,000 records; test has 7,600.

MD5 (verified when executing the notebook):
- train.csv: b1a00f826fdfbd249f79597b59e1dc12
- test.csv: d52ea96a97a2d943681189a97654912d

The full source article texts are not redistributed in this ZIP. The notebook fetches them from the source for educational use, or reuses matching CSVs in data/. Respect source content rights and dataset usage terms.

Cleaning uses a case- and whitespace-normalized exact text key (not near-duplicate detection). There were 151 repeated training rows, including 22 keys with conflicting labels; the first source record is retained. Ten test articles overlapping the training keys were excluded, leaving 7,590 held-out documents. Metrics therefore apply to the cleaned split, not the unmodified benchmark.

Published CSV URLs and MD5 values: https://docs.pytorch.org/text/stable/_modules/torchtext/datasets/ag_news.html
