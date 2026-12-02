<p align="center">
  <img src="banner.svg" width="100%" alt="Heart Disease Prediction — classification on the Framingham dataset" />
</p>

# Heart Disease Prediction

A classification study on the **Framingham Heart Study** dataset that estimates a patient's ten-year risk of coronary heart disease.

## Dataset

`framingham.csv` — **4,240 patient records** with 15 health and lifestyle features plus the `TenYearCHD` target.

## Approach

1. Missing-value imputation with `SimpleImputer`
2. Feature scaling with `MinMaxScaler` / `StandardScaler`
3. Train/test split
4. Models: Support Vector Classifier (SVC) and Decision Tree
5. Evaluation with a classification report (precision, recall, F1)

## Files

| File | Description |
|---|---|
| `heart_data_set.ipynb` | Main notebook |
| `framingham.csv` | Dataset |

## Requirements

```bash
pip install pandas numpy scikit-learn matplotlib jupyter
```

## Run

```bash
jupyter notebook heart_data_set.ipynb
```

## Author

**Muhammad Adil** — AI & Data Science, SZABIST ZABTech, Karachi
[GitHub](https://github.com/adilkhattak42201-del) · [LinkedIn](https://www.linkedin.com/in/muhammad-adil-744b2a35a/) · [Email](mailto:adilkhattak42201@gmail.com)
