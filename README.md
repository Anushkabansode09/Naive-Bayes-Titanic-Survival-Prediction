# Naive-Bayes-Titanic-Survival-Prediction
Titanic survival prediction using Naive Bayes with data preprocessing, feature engineering, and model evaluation.
# Titanic Survival Prediction using Naive Bayes

##  Overview

This project predicts whether a passenger survived the Titanic disaster using the Naive Bayes classification algorithm. It demonstrates a complete machine learning workflow including data preprocessing, feature engineering, model training, and evaluation.

## 📊 Dataset

* Dataset used: Titanic - Machine Learning from Disaster
* Source: Kaggle
* Target Variable: `Survived`

  * 0 → Did not survive
  * 1 → Survived

##  Steps Performed

### 1. Data Exploration

* Checked dataset structure, data types, and missing values
* Visualized survival distribution and feature relationships

### 2. Data Preprocessing

* Handled missing values in Age and Embarked
* Dropped irrelevant columns (PassengerId, Name, Ticket, Cabin)
* Encoded categorical variables (Sex, Embarked)

### 3. Model Building

* Applied Naive Bayes (GaussianNB) algorithm
* Trained model using training dataset

### 4. Model Evaluation

* Accuracy score
* Confusion matrix
* Classification report (precision, recall, F1-score)

---

## 📈 Results

* The model achieved an accuracy of approximately **XX%**
* The confusion matrix shows reasonable prediction performance
* Naive Bayes performed well due to its probabilistic nature

---

## 🛠️ Technologies Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn

---

##  Key Insights

* Female passengers had higher survival rates
* Passenger class and fare influenced survival
* Data preprocessing significantly improved model performance

---

## Future Improvements

* Hyperparameter tuning
* Try other models (Logistic Regression, Random Forest)
* Feature engineering for better accuracy

---

## 📎 Author

Anushka
