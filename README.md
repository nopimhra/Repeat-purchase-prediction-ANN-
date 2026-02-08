# Repeat Purchase Prediction (ANN)

## Overview
This project builds a **binary classification model** to predict whether an e-commerce user will make a **repeat purchase**, using data from **BigQuery Public Dataset (`thelook_ecommerce`)**.  
The model applies **Artificial Neural Network (ANN)** and highlights challenges in **imbalanced classification problems**.

---

## Objective
- Predict repeat purchase behavior
- Apply feature engineering on transactional & behavioral data
- Build and evaluate an ANN model
- Analyze the impact of class imbalance on model performance

---

## Dataset
- Source: BigQuery Public Dataset – `thelook_ecommerce`
- Tables used: `users`, `orders`, `order_items`, `products`
- Data integrated using SQL joins

---

## Feature Engineering
- Purchase behavior: total spending, item count, unique brands & categories
- Transaction experience: delivery time, shipping duration, return status
- Time features: order hour & day

---

## Modeling
- Model: Artificial Neural Network (ANN)
- Activation: ReLU (hidden), Sigmoid (output)
- Loss: Binary Crossentropy
- Optimizer: Adam
- Train/Test Split: 80/20 (stratified)
- Handling imbalance: undersampling (training data)

---

## Results & Insights
- Accuracy: **~92%**
- Strong performance on majority class (non-repeat users)
- Failed to detect minority class (repeat users)
- Accuracy alone is misleading for imbalanced datasets

---

## Key Takeaways
- Class imbalance heavily affects classification results
- Behavioral features are critical for purchase prediction
- Further improvements require resampling or class-weight strategies

---

## Tech Stack
Python · BigQuery · Pandas · Scikit-learn · TensorFlow/Keras

