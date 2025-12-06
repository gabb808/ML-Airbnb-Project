# Airbnb Price Prediction

This project implements a machine learning pipeline to predict the logarithmic rental price (`log_price`) of Airbnb listings based on property characteristics, location, and host data. A primary technical focus is the feature engineering of unstructured text fields—specifically `amenities` and `description`—transforming them into vector representations suitable for regression analysis.

The repository contains scripts for data preprocessing, model training, and inference. The final output matches the `sample_prediction.csv` format, ensuring that the model predicts and exports the natural logarithm of the price rather than the raw value, as required for the evaluation metric.