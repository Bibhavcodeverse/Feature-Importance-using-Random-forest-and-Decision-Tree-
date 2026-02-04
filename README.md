# Feature Importance Analysis (Random Forest vs Decision Tree)

## Overview
This project aims to analyze and identify the most significant features contributing to heart disease using two popular machine learning algorithms: **Decision Tree** and **Random Forest**. By training these models on a heart disease dataset, we can extract feature importance scores to understand which factors (e.g., chest pain type, cholesterol levels) have the highest impact on the diagnosis.

## Dataset
The analysis uses the **Heart Disease Dataset** (`heart.csv`). It contains the following features:

-   `age`: Age in years
-   `sex`: Sex (1 = male; 0 = female)
-   `cp`: Chest pain type (0-3)
-   `trestbps`: Resting blood pressure (in mm Hg)
-   `chol`: Serum cholestoral in mg/dl
-   `fbs`: Fasting blood sugar > 120 mg/dl (1 = true; 0 = false)
-   `restecg`: Resting electrocardiographic results (0-2)
-   `thalach`: Maximum heart rate achieved
-   `exang`: Exercise induced angina (1 = yes; 0 = no)
-   `oldpeak`: ST depression induced by exercise relative to rest
-   `slope`: The slope of the peak exercise ST segment
-   `ca`: Number of major vessels (0-3) colored by flourosopy
-   `thal`: Thalassemia (1 = normal; 2 = fixed defect; 3 = reversable defect)
-   `target`: Diagnosis of heart disease (1 = presence; 0 = absence)

## Methodology

### 1. Decision Tree Analysis
We use a single **Decision Tree Classifier** to model the data. Decision trees are easy to interpret and visualize.
-   **File**: `decision tree.ipynb`
-   **Approach**: The model is trained, and `feature_importances_` are extracted. These values represent the relative importance of each feature in making splits within the tree.

### 2. Random Forest Analysis
We use a **Random Forest Classifier**, which is an ensemble of multiple decision trees. This typically provides a more robust and accurate measure of feature importance by averaging the results of many trees.
-   **File**: `randomforest.ipynb`
-   **Approach**: The model is trained (e.g., with 100 estimators), and `feature_importances_` are averaged across all trees in the forest.

## Project Structure

```
├── decision tree.ipynb   # Analysis using Decision Tree
├── randomforest.ipynb    # Analysis using Random Forest
├── heart.csv             # Dataset file
└── README.md             # Project documentation
```

## Installation & Usage

### Dependencies
Ensure you have Python installed along with the following libraries:

```bash
pip install pandas scikit-learn
```

### Running the Analysis
You can run the notebooks using Jupyter Notebook or JupyterLab:

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/Bibhavcodeverse/Feature-Importance-using-Random-forest-and-Decision-Tree-
    ```
2.  **Navigate to the directory**:
    ```bash
    cd Feature-Importance-using-Random-forest-and-Decision-Tree-
    ```
3.  **Open the notebooks**:
    ```bash
    jupyter notebook "decision tree.ipynb"
    jupyter notebook "randomforest.ipynb"
    ```

## Key Findings
Based on the analysis (refer to the notebooks for exact values), features like **Top Feature 1** (e.g., `cp` or `ca`) and **Top Feature 2** generally show the highest importance in predicting heart disease presence.
