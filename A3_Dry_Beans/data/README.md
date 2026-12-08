# Task A3 Dataset: Dry Bean Dataset

- **Source**: UCI Machine Learning Repository (ID 602)
- **URL**: https://archive.ics.uci.edu/dataset/602/dry+bean+dataset
- **Citation**: Koklu, M., & Ozkan, I. A. (2020). Multiclass classification of dry beans using computer vision and machine learning techniques. Computers and Electronics in Agriculture, 174, 105507. https://doi.org/10.24432/C50S4B

## How to Download
Automatically fetched in the notebook via `ucimlrepo`:
```python
from ucimlrepo import fetch_ucirepo
dry_bean = fetch_ucirepo(id=602)
X = dry_bean.data.features
y = dry_bean.data.targets
```
Or download `DryBeanDataset.zip` directly from the UCI link above and place the extracted file in this `data/` folder.
