# Customer Churn Prediction Project

## Project Overview
This project focuses on predicting **customer churn for a bank**.  
The primary goal is to build a **deep learning model** that can identify customers who are likely to close their accounts. By analyzing **customer demographics** and **account information**, the model provides valuable insights that can help the business take proactive steps to retain customers.  

---

## Dataset
The dataset used for this project is the **"Churn Modelling" dataset**, which contains **10,000 records of bank customers**.  

Each record includes details such as:
- **Customer Demographics**: Geography, Gender, Age  
- **Account Information**: Credit Score, Tenure, Balance, Number of Products  
- **Churn Status**: Exited  

 The dataset was downloaded from Kaggle: *Credit Card Customer Churn Prediction*  

---

## Methodology
The project follows a structured **machine learning workflow**:

### 1. Data Loading & Exploration
- Load dataset using `pandas`
- Perform initial analysis to understand structure, features, and check for **missing values** or **duplicates**  

### 2. Data Preprocessing
- Drop irrelevant columns: `RowNumber`, `CustomerId`, `Surname`  
- Convert categorical variables (`Geography`, `Gender`) into numerical format using **one-hot encoding**  

### 3. Train-Test Split
- Split the data into **training (80%)** and **testing (20%)** sets  

### 4. Feature Scaling
- Apply **StandardScaler** from `scikit-learn` to normalize the feature set  
- Scaling ensures better performance for the neural network  

### 5. Model Building
A **sequential neural network** is constructed using **TensorFlow & Keras**:  
- **Input Layer**: 11 features  
- **Hidden Layers**: 2 layers with **sigmoid activation**  
- **Output Layer**: 1 neuron with **sigmoid activation** (binary classification)  

### 6. Model Training & Evaluation
- **Optimizer**: Adam  
- **Loss Function**: Binary Crossentropy  
- **Epochs**: 100  
- **Accuracy Achieved**: ~84% on test set  

---

## How to Run This Project
To run the `CustomerChurnPredictor.ipynb` notebook, you will need the following Python libraries installed:

```bash
pip install pandas numpy scikit-learn tensorflow matplotlib
