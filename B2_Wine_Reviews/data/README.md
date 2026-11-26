# Data for B2

The dataset is **not** stored in this repository (the download is about 50 MB).

**Dataset:** Wine Reviews (WineEnthusiast), Kaggle, by Zack Thoutt.
Link: https://www.kaggle.com/datasets/zynicide/wine-reviews
File used: `winemag-data-130k-v2.csv` (129,971 rows, 13 columns; target = `points`).

**How to get it**
1. Create a free Kaggle account and open the link above.
2. Click Download > Download dataset as zip (`archive.zip`).
3. Run the notebook in Google Colab. The loading cell asks you to upload the zip, then unzips it automatically.

Alternative with the Kaggle API (needs an API token):

kaggle datasets download -d zynicide/wine-reviews --unzip -p data/
