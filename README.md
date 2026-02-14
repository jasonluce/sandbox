# Iris Dataset Analysis

Exploratory data analysis and classification of the classic Iris flower dataset
using Python.

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

## Run

```bash
jupyter notebook iris_analysis.ipynb
```

## Contents

The notebook covers:
- Loading and inspecting the Iris dataset
- Summary statistics and distributions
- Visualizations (scatter plots, pair plots, box plots, correlation heatmap)
- Classification with multiple scikit-learn models
- Model evaluation (accuracy, confusion matrix, classification report)

## Dataset

The Iris dataset (150 samples, 4 features, 3 classes) is loaded directly from
`sklearn.datasets` at runtime. No separate download is needed.
