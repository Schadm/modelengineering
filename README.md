# Breast Cancer Diagnosis Prediction (DLBDSME01 – Model Engineering)

An interpretable machine learning solution to classify breast tumor fine needle aspirates (FNA) as **benign (B)** or **malignant (M)**, structured strictly according to the **CRISP-DM** methodology.

## Project Overview & Key Results
* **Goal:** Develop a highly accurate (F1 > 0.95) and fully interpretable classification model to support physicians in clinical decision-making.
* **Dataset:** Breast Cancer Wisconsin (Diagnostic) Dataset (N = 569 samples, 30 cell nucleus features).
* **Selected Model:** L1-regularized **Logistic Regression** trained on a reduced, low-collinearity feature set (**21 features**), encapsulated in a leak-free Scikit-Learn pipeline (`SmartLogTransformer` → `StandardScaler` → `LogisticRegression`).
* **Test Set Performance (N = 114):**
  * **F1-Score:** `0.9762`
  * **Recall:** `0.9762`
  * **Precision:** `0.9762`

## Repository Structure

```text
modelengineering/
├── data/
│   ├── final/                            # Final modeling-ready datasets (reserved for production)
│   ├── interim/                          # Cleaned data & stratified train/test splits
│   └── raw/                              # Original immutable raw dataset (data.csv)
├── docs/                                 # CRISP-DM project documentation notebooks (Phases 1–6)
│   ├── 1. Business Understanding.ipynb
│   ├── 2. Data understanding.ipynb
│   ├── 3. Data preparation.ipynb
│   ├── 4. Modeling.ipynb
│   ├── 5. Evaluation.ipynb
│   └── 6. Deployment.ipynb
├── notebooks/                            # Executable data science & modeling notebooks
│   ├── 1_data_understanding.ipynb
│   ├── 2_data_preparation.ipynb
│   └── 3_modeling_and_evaluation.ipynb
├── modelengineering.code-workspace       # VS Code workspace configuration
├── requirements.txt                      # Python dependencies
└── README.md                             # Project documentation
```

## Setup & Reproduction

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd modelengineering
   ```

2. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Run the workflow:**
   Execute the calculation notebooks in `notebooks/` in numerical order (`1` $\rightarrow$ `3`), or inspect the full CRISP-DM report in `docs/`.

## References
* Street, W. N., Wolberg, W. H., & Mangasarian, O. L. (1993). *Nuclear feature extraction for breast tumor diagnosis*. Electronic Imaging.
* Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993). *Breast Cancer Wisconsin (Diagnostic)* [Dataset]. UCI Machine Learning Repository.
