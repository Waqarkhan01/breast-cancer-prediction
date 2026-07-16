# Breast Cancer Prediction using Logistic Regression

**Author:** Mohammad Waqar Khan

A machine learning project that predicts whether a breast tumor is **malignant (M)** or **benign (B)**, based on features computed from digitized images of a fine needle aspirate (FNA) of a breast mass.

## Dataset

The dataset contains 30 numeric features (radius, texture, perimeter, area, smoothness, compactness, concavity, concave points, symmetry, fractal dimension — each as mean, standard error, and worst value) describing cell nuclei, along with a diagnosis label (`M` = malignant, `B` = benign).

## Approach

1. Load and explore the dataset
2. Define target (`diagnosis`) and features (30 numeric columns)
3. Split data into train/test sets (70/30)
4. Train a **Logistic Regression** model
5. Evaluate using confusion matrix, accuracy, and classification report

## Results

| Metric | Score |
|---|---|
| Accuracy | ~95.9% |
| Precision (Benign) | 0.98 |
| Recall (Benign) | 0.95 |
| Precision (Malignant) | 0.93 |
| Recall (Malignant) | 0.97 |

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook Cancer_Prediction.ipynb
```

## Tech Stack

- Python
- pandas
- scikit-learn
- Jupyter Notebook

## Author

**Mohammad Waqar Khan**
