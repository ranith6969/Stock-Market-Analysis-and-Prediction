**Stock Market Analysis & Prediction Using Deep Learning**

This repository presents a complete machine learning pipeline for forecasting stock price movements using advanced deep learning architectures. The project focuses on Apple Inc. (AAPL) as a case study and demonstrates how historical market data can be transformed into actionable predictive insights.

“A machine learning approach to forecasting stock price movements with deep learning models.”
— From the project presentation

**Project Overview**

Stock markets are inherently volatile and influenced by numerous economic, technical, and behavioral factors. This project aims to build a robust predictive system capable of modeling these complexities.

Goals
Forecast short‑term stock price movements

Analyze historical patterns and volatility

Compare deep learning architectures (LSTM, CNN, Hybrid)

Visualize trends and model predictions

Tools Used
Python

TensorFlow

Seaborn

Matplotlib

**Dataset Description**
Source: Kaggle – NASDAQ Stock Dataset
Ticker: AAPL (Apple Inc.)
Time Span: 1980–2020
Features:

Open, High, Low, Close

Adjusted Close

Volume

The dataset contains 40 years of trading data and was fully cleaned with no missing values in the final analysis.

**Exploratory Data Analysis (EDA)**

Time-Series Exploration
Visualized long‑term closing price trajectory

Analyzed monthly distribution patterns

Identified seasonal variations

Technical Indicators
MA50: 50‑day moving average

MA200: 200‑day long‑term trend

Price Change %: Daily volatility

Previous Day Price: Momentum indicator

“Identified seasonal variations in stock performance.”
— From the presentation

**Feature Engineering**
Created 50‑day and 200‑day moving averages

Computed daily price changes and percentage movements

Used .shift() and .rolling() for temporal features

Applied backfill to handle edge cases

**Data Preprocessing**

Normalization: MinMaxScaler applied to closing prices

Sequence Creation: 60‑day windows for prediction

Train/Test Split: 80% training, 20% testing

Reshaping: Converted to 3D format for LSTM compatibility

**Model Architecture**
A hybrid deep learning model combining CNN + LSTM layers was implemented.

Model Components
CNN + LSTM Layer (feature extraction)

LSTM Layer 2 (sequence learning)

Dropout layers (regularization)

Dense output layer

Optimizer: Adam

Loss: Mean Squared Error

**Model Performance**
Metric	Value
Training Loss	2.07e‑05
Validation Loss	0.00087
Best Epochs	15
RMSE (Test)	138.05
“The model accurately captured market trends with slight lag during high volatility periods.”

**Visualization Results**
Plotted actual vs predicted closing prices

Model captured overall trend direction

Slight lag observed during rapid market swings

**Key Insights**
Hybrid LSTM + CNN architecture performs best for financial time‑series

Moving averages (MA50, MA200) significantly improve trend detection

Model excels in short‑term forecasting

Predictions are most accurate during stable market conditions

**Conclusion & Future Work**
Achievements
Built a complete stock prediction pipeline

Deep learning models outperformed traditional regression methods

Next Steps
Integrate news sentiment analysis

Develop real‑time prediction system

Explore ensemble modeling for improved accuracy

“Working toward real-time prediction system with ensemble models.”
