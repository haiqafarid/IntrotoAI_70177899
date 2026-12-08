# Task A1 Dataset: Breast Cancer Wisconsin (Diagnostic)

- **Source**: UCI Machine Learning Repository (ID 17) / `scikit-learn` built-in dataset
- **URL**: https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Citation**: Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1995). Breast Cancer Wisconsin (Diagnostic). UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B

## How to Load / Download
This dataset is loaded directly via `scikit-learn`:
```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
```
Or via `ucimlrepo`:
```python
from ucimlrepo import fetch_ucirepo
bc = fetch_ucirepo(id=17)
```
