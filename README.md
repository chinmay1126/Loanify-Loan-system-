# Loanify — Loan Approval Prediction System

Loanify is a supervised machine learning project that predicts whether a loan application will be approved or rejected. It covers the full ML workflow — exploratory data analysis, feature engineering, model training, and evaluation — using three classification algorithms: **K-Nearest Neighbors (KNN)**, **Logistic Regression**, and **Naive Bayes**.

## Overview

Loan approval is a binary classification problem: given an applicant's financial and personal details, predict whether their loan will be approved (1) or rejected (0). This project builds and compares multiple models to identify the approach that best balances precision, recall, and overall predictive performance.

## Features

- **Exploratory Data Analysis (EDA)** — understand distributions, correlations, and trends in the loan dataset
- **Feature Engineering** — clean and transform raw applicant data into model-ready features
- **Multiple Classification Models**
  - K-Nearest Neighbors (KNN)
  - Logistic Regression
  - Naive Bayes
- **Model Evaluation** using standard classification metrics:
  - Precision
  - Recall
  - F1-score

## Tech Stack

- **Language:** Python
- **Environment:** Jupyter Notebook
- **Core Libraries:** pandas, NumPy, scikit-learn, matplotlib / seaborn

## Repository Structure

```
Loanify-Loan-system-/
├── Untitled.ipynb              # Main notebook: EDA, feature engineering, modeling, evaluation
├── loan_approval_data (1).csv  # Dataset used for training and evaluation
└── README.md                   # Project documentation
```

## Getting Started

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/chinmay1126/Loanify-Loan-system-.git
   cd Loanify-Loan-system-
   ```

2. (Recommended) Create a virtual environment
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. Install the required dependencies
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn jupyter
   ```

### Usage

1. Launch Jupyter Notebook
   ```bash
   jupyter notebook
   ```
2. Open `Untitled.ipynb`
3. Run the cells in order to reproduce the EDA, feature engineering, model training, and evaluation steps

## Model Evaluation

Each model is evaluated using:

| Metric    | Description                                                  |
|-----------|----------------------------------------------------------------|
| Precision | Proportion of predicted approvals that were actually correct   |
| Recall    | Proportion of actual approvals that were correctly identified  |
| F1-score  | Harmonic mean of precision and recall                          |

Comparing these metrics across KNN, Logistic Regression, and Naive Bayes helps identify the most reliable model for this dataset.

## Roadmap

- [ ] Add a `requirements.txt` for reproducible environments
- [ ] Refactor notebook into modular scripts (`data_prep.py`, `train.py`, `evaluate.py`)
- [ ] Add hyperparameter tuning (e.g., GridSearchCV)
- [ ] Deploy the best model via a simple API or web app
- [ ] Add unit tests for data preprocessing functions

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

## License

No license has been specified for this repository. Consider adding one (e.g., MIT) to clarify how others may use this project.

## Author

**Chinmay** — [@chinmay1126](https://github.com/chinmay1126)
