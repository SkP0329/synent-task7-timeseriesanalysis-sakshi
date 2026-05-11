# Time Series Analysis - Tesla Stock Prices

## Problem Statement
The objective of this project is to analyze Tesla stock price data using Time Series Analysis techniques. The project focuses on identifying trends, patterns, and seasonal behavior in stock prices over time.

---

## Dataset Details
- Dataset Name: Tesla Stock Price Dataset
- Source: Yahoo Finance / Kaggle
- Total Records: 1692
- Features:
  - Date
  - Open
  - High
  - Low
  - Close
  - Adj Close
  - Volume

The dataset contains historical Tesla stock prices collected over multiple years.

---

## Tools & Technologies Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Google Colab

---

## Approach

### 1. Data Loading
The dataset was loaded using Pandas.

### 2. Data Preprocessing
- Checked for missing values
- Converted the Date column into datetime format
- Sorted records based on date

### 3. Trend Analysis
A line plot was created to visualize Tesla stock closing prices over time.

### 4. Moving Average Analysis
A 30-day moving average was calculated to smooth short-term fluctuations and identify long-term trends.

### 5. Seasonality Detection
Monthly average stock prices were analyzed to identify recurring seasonal patterns.

### 6. Data Visualization
Multiple visualizations were created using Matplotlib and Seaborn to better understand stock price behavior.

---

## Results

### Key Insights
1. Tesla stock prices show significant fluctuations over time.
2. The 30-day moving average helps smooth short-term volatility.
3. Certain months recorded higher average stock prices, indicating seasonal behavior.
4. Time series analysis helps identify trends and supports future forecasting.

---

## Conclusion
This project demonstrates how Time Series Analysis can be used to analyze stock market trends and patterns. The visualizations and moving average analysis provide useful insights into Tesla stock price behavior over time.

---

## Project Structure

```text
synent-task7-timeseriesanalysis-sakshi
│
├── dataset
│   └── tesla_stock.csv
│
├── notebook
│   └── task7_timeseries.ipynb
│
├── images
│
├── README.md
│
└── requirements.txt
