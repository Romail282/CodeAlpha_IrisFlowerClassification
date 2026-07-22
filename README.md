A machine learning project that classifies Iris flowers into three species — *Iris-setosa*, *Iris-versicolor*, and *Iris-virginica* — based on their sepal and petal measurements.

This project was completed as **Task 1** of my Data Science Internship at **CodeAlpha**.

## 📌 Problem Statement

Given four flower measurements (sepal length, sepal width, petal length, petal width), build a machine learning model that can correctly predict the species of an Iris flower.

## 📊 Dataset

The dataset contains 150 samples, with 50 samples for each of the three species. Each sample includes:

- Sepal Length (cm)
- Sepal Width (cm)
- Petal Length (cm)
- Petal Width (cm)
- Species (target label)

## 🔍 Exploratory Data Analysis

Before modeling, I explored the dataset to understand its structure:

- Verified the dataset had no missing values across all 150 rows
- Confirmed the classes were perfectly balanced (50 samples per species)
- Visualized relationships between features using a pairplot

**Key insight:** Petal length and petal width showed much clearer separation between species than sepal measurements. *Iris-setosa* was linearly separable from the other two species using petal dimensions alone, while *Iris-versicolor* and *Iris-virginica* showed some overlap.

## 🤖 Model

- **Algorithm:** K-Nearest Neighbors (KNN), with k = 3
- **Train/Test Split:** 80% training, 20% testing
- **Accuracy:** 100% on the test set

A confusion matrix confirmed the model correctly classified every test sample with no misclassifications between species.

## 🛠️ Tools & Libraries

- Python
- Pandas — data loading and manipulation
- Seaborn & Matplotlib — data visualization
- Scikit-learn — model building and evaluation

## 🚀 How to Run

1. Clone this repository
2. Open `[CodeAlpha_Iris_Classification].ipynb` in Jupyter Notebook or Google Colab
3. Make sure `Iris.csv` is in the same directory
4. Run all cells

## 📝 Key Learnings

- How to perform exploratory data analysis (EDA) before jumping into modeling
- Why visualizing feature relationships helps in choosing/understanding a model
- How to train, test, and evaluate a classification model
- How to interpret model performance using accuracy and confusion matrices

## 🔗 Author

Romail — Computer Science student exploring Data Science  
Data Science Intern @ CodeAlpha

---
*This project is part of the CodeAlpha Data Science Internship.*
