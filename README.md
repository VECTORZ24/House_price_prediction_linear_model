# 🏠 House Price Prediction using Linear Regression

A simple Machine Learning project that predicts house sale prices using **Linear Regression** and a subset of housing features from the **House Prices Dataset**.

This project demonstrates the complete ML workflow, including data preprocessing, feature engineering, missing value handling, model training, and prediction.

---

## 📌 Project Overview

The objective of this project is to build a regression model capable of estimating the **Sale Price** of residential houses based on several important features such as:

* 🛁 Number of Bathrooms
* 🛏️ Number of Bedrooms
* 📏 Lot Frontage
* 🌳 Lot Area

The model is trained using **Scikit-Learn's Linear Regression** algorithm.

---

## 🚀 Features

* Data loading using Pandas
* Data cleaning and preprocessing
* Handling missing values
* Feature engineering
* Linear Regression model training
* House price prediction
* Simple data visualization

---

## 📂 Project Structure

```text
├── Task1.ipynb      # Jupyter Notebook containing the complete workflow
├── train.csv        # Training dataset
├── test.csv         # Test dataset
└── README.md
```

---

## 📊 Dataset

The project uses the **House Prices** dataset.

Target variable:

```text
SalePrice
```

Features used:

| Feature      | Description                                    |
| ------------ | ---------------------------------------------- |
| Bathrooms    | Total number of bathrooms (engineered feature) |
| BedroomAbvGr | Bedrooms above ground                          |
| LotFrontage  | Linear feet connected to property              |
| LotArea      | Total lot size                                 |

### Feature Engineering

A new feature called **Bathrooms** is created by combining:

```python
Bathrooms =
BsmtFullBath +
BsmtHalfBath +
FullBath +
HalfBath
```

This provides a more meaningful representation of the total number of bathrooms.

---

## 🧹 Data Preprocessing

The preprocessing pipeline includes:

* Selecting relevant features
* Checking for missing values
* Filling missing values in **LotFrontage** using the median
* Preparing data for model training

---

## 🤖 Model

The project uses:

* **Linear Regression**
* Library: **Scikit-Learn**

Workflow:

1. Load data
2. Clean data
3. Engineer features
4. Train the model
5. Predict house prices

---

## 📈 Visualization

The notebook includes visualizations to better understand feature distributions, including:

* Distribution plot of **LotFrontage**
* Missing value inspection

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

---

## ▶️ Getting Started

### Clone the repository

```bash
git clone https://github.com/yourusername/House-Price-Prediction.git
cd House-Price-Prediction
```

### Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Run the notebook

```bash
jupyter notebook Task1.ipynb
```

---

## 📚 Machine Learning Pipeline

```text
Dataset
    │
    ▼
Data Cleaning
    │
    ▼
Feature Engineering
    │
    ▼
Missing Value Handling
    │
    ▼
Model Training
    │
    ▼
Prediction
```

---

## 🎯 Learning Outcomes

This project demonstrates practical experience with:

* Data preprocessing
* Feature engineering
* Exploratory Data Analysis (EDA)
* Regression models
* Scikit-Learn workflow
* Machine Learning fundamentals

---

## 📌 Future Improvements

* Add train/test split evaluation
* Calculate MAE, RMSE, and R² score
* Compare multiple regression models
* Perform feature scaling
* Add cross-validation
* Hyperparameter tuning
* Deploy the model as a web application using Flask or Streamlit

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

Feel free to fork the repository, create a new branch, and submit a pull request.

---

## 📄 License

This project is intended for educational purposes.

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub!
