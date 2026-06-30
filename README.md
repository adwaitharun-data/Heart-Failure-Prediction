# Heart Failure Prediction Model 🫀

## Overview
This repository contains a machine learning project that predicts the likelihood of heart failure based on patient health data. The model was built using Python and Scikit-Learn in a Jupyter Notebook environment.

## Dataset
The model is trained on a heart disease dataset (`heart.csv`) containing various patient metrics such as:
* Age
* Resting Blood Pressure
* Cholesterol levels
* Maximum Heart Rate achieved

## Methodology
1. **Data Preprocessing:** Features were scaled using Min-Max Normalization to ensure distance-based calculations were accurate and no single feature dominated the model.
2. **Algorithm:** K-Nearest Neighbors (KNN) Classifier.
3. **Hyperparameter Tuning:** Evaluated multiple values of `k` to find the optimal number of neighbors. 

## Results
The finalized KNN model (`k=5`) achieved an accuracy of **85.3%** on the testing data, a significant improvement from the baseline unscaled model.
