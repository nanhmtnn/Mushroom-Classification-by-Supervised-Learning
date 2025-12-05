# 🍄 Mushroom Classification using Machine Learning

This project builds a Machine Learning pipeline to classify mushrooms as **edible** or **poisonous** using supervised learning.  
Multiple classification models were trained, evaluated, and compared to determine which performs best on the Kaggle Dataset.

The project includes:
- Exploratory Data Analysis (EDA)
- Categorical encoding
- Model training and comparison
- Evaluation using accuracy, classification report, and confusion matrices

## 📂 Dataset

The dataset used in this project comes from the **Kaggle**:

🔗 **Dataset Link:** https://www.kaggle.com/datasets/vishalpnaik/mushroom-classification-edible-or-poisonous/data

The dataset contains **61,069 mushroom samples**, each labeled as **edible (e)** or **poisonous (p)**, and described using ** 20 attributes** such as cap-shape, stem-color, does-bruise-or-bleed, gill-color, etc.

## 🤖 Machine Learning Models Used

Five different supervised learning models were implemented and evaluated:

1. **Logistic Regression**
2. **Support Vector Machine (SVM)**
3. **Decision Tree Classifier**
4. **Random Forest Classifier**
5. **XGBoost**

Each model was trained using the same processed dataset to ensure a fair comparison.

## 🧠 Methodology

The workflow for this project includes:

### 1️⃣ Data Loading & Cleaning
- Import dataset
- Handle missing values 
- Map categorical values into numerical format (LabelEncoder / One-Hot Encoding)

### 2️⃣ Exploratory Data Analysis (EDA)
- Frequency plots for categorical features
- Class imbalance check

### 3️⃣ Feature Engineering
- Convert all categorical variables to numerical
- Split into training/testing sets
- Standardize features for models that require scaling

### 4️⃣ Model Training
Each model was trained using `train_test_split()` with 80/20 split.

### 5️⃣ Evaluation Metrics
- Accuracy score
- Precision, Recall, F1-score
- Confusion matrix

