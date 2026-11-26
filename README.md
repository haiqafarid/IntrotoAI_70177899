# IntrotoAI_70177899
| Haiqa Farid |
| 70177899 |
| Section B |
| AI-101 Introduction to Artificial Intelligence |
| Dr. Muhammad Awais |

## Tasks attempted

| Pool | Task | Status |
|---|---|---|
| A (Numerical) | **A2: Concrete Compressive Strength** | Done |
| B (Numerical + Text) | [add task ID, e.g. B2] | [in progress / done] |
| C (Sequence-to-Sequence) | [add task ID, e.g. C3] | [in progress / done] |

Bonus tasks: none.

## Links

| Task | Notebook | Report |
|---|---|---|
| A2 | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177899_A2_Report.pdf](A2_Concrete_Strength/report/70177899_A2_Report.pdf) |
| B | [add link] | [add link] |
| C | [add link] | [add link] |

## A2 summary

Predicting concrete compressive strength (MPa) from mix design and age (UCI id 165, 1030 samples).
Five models (Linear, Poly + Ridge, Random Forest, Gradient Boosting, MLP) were compared with and without two engineered
features (water/cement ratio, log(age)). Best model: Gradient Boosting with engineered features,
test MAE 2.805, RMSE 4.183, R2 0.932. Random seed: 42.

## How to run

1. Open the notebook in Google Colab (upload the `.ipynb`, or use File > Open notebook > GitHub).
2. Add a first cell and run: `!pip install ucimlrepo`
3. Choose Runtime > Run all. The dataset downloads automatically (see `data/README.md` in each task folder).
4. Figures are saved to a `figures/` folder next to the notebook.

Packages are listed in `requirements.txt`.

## Repository structure

```
AI101-ML-Assignment-701-77899/
|-- README.md
|-- AI_DISCLOSURE.md
|-- requirements.txt
|-- A2_Concrete_Strength/
|   |-- A2_notebook.ipynb
|   |-- figures/
|   |-- report/  (PDF + source/)
|   `-- data/README.md
|-- B?_.../   (Pool B task)
`-- C?_.../   (Pool C task)
```

## AI use

See `AI_DISCLOSURE.md`.
