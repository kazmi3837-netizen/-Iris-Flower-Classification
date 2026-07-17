# 🌸 Iris Flower Classification

## 📌 Project Overview

This project builds a machine learning classification model to predict the species of an Iris flower using its physical measurements. The Iris dataset is one of the most popular datasets for learning and practicing machine learning classification techniques.

The project includes data exploration, visualization, model training, evaluation, and comparison of multiple machine learning algorithms.

---

## 🎯 Objective

The objective of this project is to classify Iris flowers into one of the following three species:

- Setosa
- Versicolor
- Virginica

using the following flower measurements:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📂 Dataset

The project uses the **Iris dataset** provided by **Scikit-learn**.

No external dataset download is required.

Source:
```python
from sklearn.datasets import load_iris
```

Dataset Information:

- Total Samples: 150
- Features: 4
- Classes: 3

Classes:

- Setosa
- Versicolor
- Virginica

---

## 📊 Exploratory Data Analysis (EDA)

The following analyses were performed:

- Dataset shape
- Data types
- Missing value check
- Descriptive statistics
- Class distribution

---

## 📈 Data Visualization

Visualizations included:

- Pairplot
- Boxplots for all features

These visualizations help understand feature distributions and relationships among different Iris species.

---

## 🌿 Feature Selection

Based on the visual analysis:

- Petal Length
- Petal Width

were identified as the most discriminative features because they clearly separate the three Iris species.

---

## 🤖 Machine Learning Models

The following classification algorithms were trained and evaluated:

- Logistic Regression
- Random Forest Classifier

---

## 📋 Model Evaluation

Each model was evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report
  - Precision
  - Recall
  - F1-Score

The best-performing model was selected based on its overall accuracy and classification performance.

---

## 📁 Project Structure

```
Iris-Flower-Classification/
│
├── Iris_Flower_Classification.ipynb
├── README.md
└── images/ (optional)
```

---

## ▶️ How to Run

1. Clone the repository.

```bash
git clone https://github.com/your-username/Iris-Flower-Classification.git
```

2. Open the project folder.

3. Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

4. Launch Jupyter Notebook.

```bash
jupyter notebook
```

5. Open **Iris_Flower_Classification.ipynb** and run all cells.

---

## 📌 Results

- Successfully loaded and explored the Iris dataset.
- Performed complete Exploratory Data Analysis (EDA).
- Created visualizations to understand feature relationships.
- Trained multiple machine learning classification models.
- Evaluated model performance using standard classification metrics.
- Identified the best-performing model for Iris flower classification.

---

## 🚀 Future Improvements

- Hyperparameter tuning
- Cross-validation
- Additional classification algorithms
- Interactive prediction interface using Streamlit or Flask

---

## 👨‍💻 Author

**Syed Israr Hussain**

BS Software Engineering Graduate

Interested in:
- Data Science
- Machine Learning
- Artificial Intelligence
- Data Analysis

---
