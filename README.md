# WiDS Global Datathon 2026: Wildfire Risk Prediction

This repository contains a complete workflow for the WiDS Global Datathon 2026 challenge, focused on predicting wildfire risk and evacuation timing using machine learning and survival analysis.

## Project Overview

- **Goal:** Predict the probability and timing of wildfire events requiring evacuation, using a rich set of engineered and environmental features.
- **Approach:** The notebook walks through data loading, exploratory data analysis (EDA), feature engineering, preprocessing, model training (including Cox regression and Random Forests), calibration, evaluation, and submission generation.

## Data Description

- `data/train.csv`: Training data with features and target columns (`event`, `time_to_hit_hours`).
- `data/test.csv`: Test data for which predictions are required (no targets).
- `data/sample_submission.csv`: Template for submission format.
- `data/metaData.csv`: Metadata describing each feature, its type, category, and definition.

## How to Use

1. **Install requirements:**
   - Python 3.8+
   - Install dependencies: `pip install -r requirements.txt` (or see notebook for inline installs)
2. **Run the notebook:**
   - Open `WiDS_EDA_and_Modeling.ipynb` in Jupyter or VS Code.
   - Execute cells in order for a full walkthrough, from EDA to model evaluation and submission.
3. **Generate submission:**
   - The notebook produces a `submission.csv` file in the required format.

## Key Insights

- The data contains both numerical and categorical features, with some missing values and skewed distributions.
- Feature engineering and careful preprocessing (imputation, scaling, encoding) are crucial for robust modeling.
- Both regression (time prediction) and classification (event prediction) models are evaluated, with calibration to improve probability estimates.
- Model performance is assessed using MAE, RMSE, ROC AUC, and accuracy.

## Results

- The notebook provides baseline results and insights at each step, with suggestions for further improvements (e.g., advanced feature engineering, ensembling, deeper calibration).

## File Structure

```
WiDSWorldWide_GlobalDathon26/
├── WiDS_EDA_and_Modeling.ipynb
└── data/
    ├── train.csv
    ├── test.csv
    ├── sample_submission.csv
    └── metaData.csv
```

## Authors

-

## License

This project is for educational and competition use only. See competition rules for details.
