# Income Classification Using LightGBM

A machine learning classification project built in Jupyter Notebook (`Income_Classification_Using_LightBGM.ipynb`) that predicts whether an individual's annual income exceeds a specific threshold (e.g., `$50K/year`) using the **LightGBM (Light Gradient Boosting Machine)** algorithm.

---

## 📋 Table of Contents
- [Overview](#overview)
- [Why LightGBM?](#why-lightgbm)
- [Dataset](#dataset)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Workflow & Methodology](#workflow--methodology)
- [Evaluation Metrics](#evaluation-metrics)
- [License](#license)

---

## 🔍 Overview
Income prediction is a classic binary classification problem in tabular data modeling. Using demographic and employment attributes (such as age, education, occupation, and hours worked per week), this project trains a gradient-boosted decision tree model with `LightGBM` to classify individuals into income brackets accurately and efficiently.

---

## ⚡ Why LightGBM?
- **High Speed & Efficiency:** Uses histogram-based algorithms to bucket continuous feature values, speeding up training and lowering memory usage.
- **Leaf-Wise Tree Growth:** Grows trees leaf-wise rather than level-wise, often achieving higher accuracy on structured tabular datasets.
- **Native Categorical Support:** Handles categorical features effectively without heavy one-hot encoding overhead.

---

## 📊 Dataset
- **Target Variable:** `income` (Binary classification: `<=50K` vs. `>50K`)
- **Key Features:**
  - `age`: Age of the individual
  - `workclass`: Employment sector (Private, Self-employed, Government, etc.)
  - `education` / `education-num`: Highest education level achieved
  - `marital-status`: Marital status
  - `occupation`: Type of occupation
  - `relationship` & `sex`: Demographic attributes
  - `capital-gain` & `capital-loss`: Investment gains and losses
  - `hours-per-week`: Average working hours per week
  - `native-country`: Country of origin

*(Note: Update feature names above if your dataset uses slightly different column headers, such as the UCI Adult Census Income dataset.)*

---

## 📁 Repository Structure
```text
Income_Classification_Using_LightBGM-/
├── Income_Classification_Using_LightBGM.ipynb   # Data preprocessing, LightGBM training, and evaluation notebook
└── README.md                                    # Project documentation
```

---

## 🚀 Getting Started

### Option 1: Run in Google Colab
1. Open [Google Colab](https://google.com).
2. Select **File > Open notebook > GitHub**.
3. Paste the repository URL:
   ```text
   https://github.com/chandanachatterjee056-collab/Income_Classification_Using_LightBGM-
   ```
4. Open `Income_Classification_Using_LightBGM.ipynb` and select **Runtime > Run all**.

### Option 2: Run Locally
1. **Clone the repository:**
   ```bash
   git clone https://github.com/chandanachatterjee056-collab/Income_Classification_Using_LightBGM-.git
   cd Income_Classification_Using_LightBGM-
   ```

2. **Install required dependencies:**
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn lightgbm jupyter
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook Income_Classification_Using_LightBGM.ipynb
   ```

---

## ⚙️ Workflow & Methodology
1. **Exploratory Data Analysis (EDA):** Examining class distribution, missing values (e.g., `?` entries), and feature correlations.
2. **Data Preprocessing:** Imputing missing values, encoding categorical columns, and preparing features for LightGBM.
3. **Train-Test Split:** Splitting the data into training and testing sets (with stratification to preserve class balance).
4. **Model Training:** Training the `LGBMClassifier` model and tuning key hyperparameters (e.g., `learning_rate`, `num_leaves`, `n_estimators`).
5. **Model Evaluation:** Assessing classification performance on unseen test data.

---

## 📈 Evaluation Metrics
Model performance is evaluated using standard binary classification metrics:

| Metric | Score |
| :--- | :---: |
| **Accuracy** | `0.00%` |
| **Precision** | `0.00` |
| **Recall** | `0.00` |
| **F1-Score** | `0.00` |
| **ROC-AUC Score** | `0.00` |

*(Replace the placeholder values above with the exact output scores from your notebook.)*

---

## 📄 License
This project is open-source and available under the [MIT License](https://opensource.org).
