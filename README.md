# Social Network Ads Classification

## Project Overview

This project predicts whether a customer will purchase a product based on **Age** , **Estimated Salary** and **Gender**  using Machine Learning classification algorithms.

The project includes data preprocessing, feature scaling, model training, and comparison between different classification algorithms.

---

## Dataset

Social Network Ads Dataset

Features:

- Gender
- Age
- Estimated Salary

Target:

- Purchased (0 = No, 1 = Yes)

---

## Data Preprocessing

- Removed the **User ID** column.
- Encoded the **Gender** column using LabelEncoder.
- Split the dataset into training and testing sets.
- Applied **StandardScaler** to normalize numerical features.

---

## Models Used

- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes

---

## Model Evaluation

The models were evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report

After comparing both models, **Gaussian Naive Bayes** achieved better accuracy on this dataset.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## Files

- `Social_Network_Ads.ipynb`
- `Social_Network_Ads.csv`

## model result 

## Gaussian NB
<img width="488" height="288" alt="image" src="https://github.com/user-attachments/assets/c2726d49-a1d4-4765-a8e9-b4dc9fdbb897" />

## KNN 
<img width="513" height="287" alt="image" src="https://github.com/user-attachments/assets/e846ba3a-fbc2-4c9c-a94b-6c17b98539df" />

