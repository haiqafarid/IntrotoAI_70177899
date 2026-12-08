# Task B1 Dataset: Real or Fake Job Postings (EMSCAD)

- **Source**: Kaggle (`shivamb/real-or-fake-fake-jobposting-prediction`)
- **URL**: https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
- **Original Corpus**: Employment Scam Aegean Dataset (EMSCAD), University of the Aegean.

## How to Download
Using Kaggle CLI (requires Kaggle API credentials):
```bash
kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p B1_Fake_Job_Postings/data/
```
Or via `kagglehub` in Python:
```python
import kagglehub
path = kagglehub.dataset_download("shivamb/real-or-fake-fake-jobposting-prediction")
```
The expected file is `fake_job_postings.csv` (17,880 rows x 18 columns including `fraudulent`).
