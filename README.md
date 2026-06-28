# Medical Insurance Cost Analysis

**Author:** Breno Campos Gomes  
**Course:** Data Analysis — Personal Project

## Overview

This project analyzes the [Medical Cost Personal Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance) to predict annual medical insurance charges (`charges`) using demographic and lifestyle features. The workflow includes data cleaning, exploratory data analysis (EDA), and a comparative regression study using **Linear Regression**, **Polynomial Regression**, and **Ridge Regression**.

## Prediction Question

> **Predict `charges` from the other columns in the dataset.**

## Files

| File | Description |
|------|-------------|
| `data.csv` | Raw dataset |
| `analysis.ipynb` | Full analysis notebook |
| `chat.txt` | Generative AI interaction log |
| `requirements.txt` | Python dependencies |

## Setup

```bash
pip install -r requirements.txt
```

## Run the Notebook

```bash
jupyter notebook analysis.ipynb
```

Or execute top-to-bottom in VS Code / JupyterLab. The notebook expects `data.csv` in the same directory.

## Reproducibility

- Random seed: `42` for train/test split and cross-validation
- All paths are relative (`data.csv` in project root)
- Dependencies are pinned in `requirements.txt`

## AI Documentation

Generative AI (Cursor / Claude) was used for guidance on project structure, EDA planning, and modeling strategy. All interactions are documented in `chat.txt`.
