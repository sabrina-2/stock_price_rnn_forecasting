# Stock Price Forecasting with RNNs

This project uses Recurrent Neural Networks (RNNs) implemented with TensorFlow and Keras to forecast stock closing prices using historical time-series data.

## Features
- Time-series preprocessing
- Sequence generation using rolling windows
- Multi-layer SimpleRNN architecture
- Dropout regularization
- Hyperparameter tuning
- Forecast visualization

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib

## Model Overview
The model was trained using approximately 10 years of historical stock data. Previous 22 trading days were used to predict the next day’s closing price.

## Results
The model achieved low prediction loss and generated forecasts closely aligned with actual stock price trends on the test dataset.
