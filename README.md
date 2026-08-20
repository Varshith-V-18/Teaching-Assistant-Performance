# Teaching Assistant Performance Classification

A classification project predicting teaching assistant performance (Low/Medium/High) from 151 evaluation records.

## Overview
Multi-class classification on a small, high-dimensional dataset, with emphasis on rigorous validation.

## Approach
- **Data cleaning:** Detected and fixed a headerless-CSV loading issue
- **Encoding:** One-hot encoding for unordered categorical IDs
- **Modeling:** Compared Logistic Regression, Random Forest, SVM, Decision Tree
- **Validation:** Caught inconsistent cross-validation scores caused by data ordering; fixed with StratifiedKFold shuffling for a reliable ~62% estimate
- **Tuning:** GridSearchCV — found performance was data-limited, not configuration-limited

## Key Finding
Reliable ~62% accuracy (nearly double the 33% random baseline for 3 classes). The model separates "High" performance well but confuses adjacent Low/Medium classes — expected given the small dataset. A study in honest evaluation on limited data.

## Tech Stack
Python, pandas, scikit-learn, Matplotlib, Seaborn
