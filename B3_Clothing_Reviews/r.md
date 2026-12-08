# Task B3 Dataset: Women's E-Commerce Clothing Reviews

- **Source**: Kaggle (`nicapotato/womens-ecommerce-clothing-reviews`)
- **URL**: https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews

## How to Download
Using Kaggle CLI (requires Kaggle API credentials):
```bash
kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p B3_Clothing_Reviews/data/
```
Or via `kagglehub` in Python:
```python
import kagglehub
path = kagglehub.dataset_download("nicapotato/womens-ecommerce-clothing-reviews")
```
The expected file is `Womens Clothing E-Commerce Reviews.csv` (23,486 rows x 10 columns).
