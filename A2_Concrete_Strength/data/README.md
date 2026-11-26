# Data for A2

The dataset is **not** stored in this repository.

**Dataset:** Concrete Compressive Strength, UCI Machine Learning Repository (id 165), by I-C. Yeh.
Link: https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength

**How to get it:** the notebook downloads it automatically:

    # pip install ucimlrepo
    from ucimlrepo import fetch_ucirepo
    concrete = fetch_ucirepo(id=165)
    X = concrete.data.features
    y = concrete.data.targets

1030 samples, 8 numeric inputs, target = compressive strength in MPa.
