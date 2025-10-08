# Kernel SVM — Classification Example

This small workspace contains a Jupyter notebook that demonstrates Kernel SVM (Support Vector Machine) classification on a simple social network ads dataset. The notebook follows a typical machine-learning workflow: data loading, preprocessing, training, evaluation, and visualization.

## Contents

- `kernel_svm.ipynb` — Jupyter notebook with the end-to-end Kernel SVM example.
- `Social_Network_Ads.csv` — Dataset used by the notebook (features + target).

## Dataset

The dataset is a small CSV commonly used in classification tutorials. Typical columns:
- `User ID` — identifier (not used for training)
- `Gender` — categorical
- `Age` — numeric
- `EstimatedSalary` — numeric
- `Purchased` — target (0/1)

## What this notebook shows

- Loading the CSV into pandas
- Encoding categorical variables and scaling features
- Fitting a Kernel SVM (RBF) classifier using scikit-learn
- Evaluating with a confusion matrix and accuracy
- Visualizing decision boundaries and results

## Requirements

- Python 3.8+ (or any modern 3.x)
- Jupyter or JupyterLab (or VS Code with Jupyter extension)
- Packages: numpy, pandas, matplotlib, seaborn, scikit-learn

If you prefer to create a `requirements.txt`, add these lines:

```
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

## Quick start (PowerShell)

Open PowerShell in the project folder and run:

```powershell
# create a virtual environment
python -m venv .venv

# activate (PowerShell)
. .venv\Scripts\Activate.ps1

# install packages
pip install -r requirements.txt

# or install directly if you don't have requirements.txt
pip install numpy pandas matplotlib seaborn scikit-learn jupyter

# start Jupyter Notebook and open kernel_svm.ipynb
jupyter notebook kernel_svm.ipynb
```

Note: If PowerShell blocks script execution, run this once (as current user):

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
```

## How to run in VS Code

- Install the Python extension and Jupyter extension.
- Open the folder in VS Code, select the correct Python interpreter (your virtualenv), then open and run `kernel_svm.ipynb`.

## Notes & next steps

- The notebook is intended for learning and demonstration purposes only.
- Feel free to add a `requirements.txt` or `environment.yml` if you want reproducible installs.
- You can expand the notebook by adding cross-validation, hyperparameter tuning, or a small unit test verifying preprocessing steps.

## License

This repository is provided as-is for learning and demo purposes. Modify and use freely.
