# PCA and Logistic Regression on Cancer Dataset

## Overview

This project demonstrates Principal Component Analysis (PCA) on the breast cancer dataset from `sklearn.datasets` to identify essential variables and reduce dimensionality. As a bonus, logistic regression is implemented using the reduced dataset for prediction. 

## Files

- `pca_cancer.py`: Main script for PCA, dimensionality reduction, and logistic regression.
- `cancer_pca_2components.csv`: Output file containing the data reduced to 2 PCA components.
- `README.md`: Instructions and project overview.

## Instructions

### Requirements

- Python 3.8+
- Required libraries: `numpy`, `pandas`, `scikit-learn`

Install dependencies (if needed):
```bash
pip install numpy pandas scikit-learn
```

### Running the Project

1. Run the main script:

    ```bash
    python pca_cancer.py
    ```

2. Outputs:
    - Console prints:
        - Explained variance ratio for the two components.
        - Logistic regression accuracy score.
    - `cancer_pca_2components.csv`: Contains PCA-reduced data for further analysis.

### Project Steps

1. **PCA Implementation**:  
   - Loads and standardizes the cancer dataset features.
   - Applies PCA to extract 2 principal components.

2. **Dimensionality Reduction**:  
   - Dataset is reduced to 2 components to identify essential variables for donor funding.

3. **Logistic Regression (Bonus)**:  
   - Logistic regression is trained and evaluated using the 2 PCA components.

## Coding Standards

- Code is commented for clarity.
- Follows best practices for data analysis in Python.
- Outputs and variables are clearly named for easy understanding.

## Contact

For questions, please contact [Your Name or Email].