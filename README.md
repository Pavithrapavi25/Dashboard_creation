# Dashboard_creation
# Sales Intelligence & Analytics Dashboard

A data analytics and business intelligence project built with Python that transforms raw Superstore sales data into meaningful business insights through KPI analysis, interactive visualizations, time-series forecasting, machine learning predictions, and automated insight generation.

## 🚀 Live Demo

**Notebook Demo:**

https://colab.research.google.com/drive/1chwpm8CNzvYmp3q8izjCUB0Q3MkDM6uJ

**Dataset Source:**

https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

---

## 📌 Problem Statement

Businesses often rely on raw sales transaction data or spreadsheet exports to understand their performance.

This can make it difficult to:

* Monitor overall sales performance
* Identify top-performing products and regions
* Detect seasonal sales patterns
* Forecast future sales
* Generate business KPIs
* Analyze large datasets efficiently
* Perform region- and product-level analysis

This project addresses these challenges by transforming raw sales data into a structured analytics workflow with visualizations, KPIs, forecasting, machine learning predictions, and automated business insights.

---

## 💡 Solution

The project provides an end-to-end sales analytics pipeline:

**Raw Data → Data Cleaning → Feature Engineering → KPI Analysis → Visualization → Forecasting → ML Prediction → Business Insights**

It enables users to analyze historical sales performance, identify important trends, forecast future sales, and explore the data through interactive visualizations.

---

## ✨ Key Features

### 📊 KPI Dashboard

* Total Sales
* Average Sales per Order
* Maximum Sale
* Minimum Sale
* Total Orders

### 📈 Sales Trend Analysis

* Monthly sales trend analysis
* Region vs Month sales comparison
* Seasonal pattern identification
* Peak sales period analysis

### 🏆 Product Analysis

* Top 10 best-selling products
* Revenue-based product ranking
* Visual comparison of product performance

### 🔥 Regional Analysis

* Region-level sales performance
* Region vs Month heatmap
* Identification of high-performing regions

### 🔮 Sales Forecasting

* ARIMA-based time-series forecasting
* Forecasts future sales
* Actual vs forecast comparison

### 🤖 Machine Learning Prediction

* Linear Regression model
* Historical sales trend analysis
* Future sales prediction
* Prediction visualization

### 💡 Automated Business Insights

* Top-performing region
* Best-selling product
* Highest-sales month
* Extendable automated insight generation

### 🎛️ Data Filtering

* Region-based filtering
* Product-based filtering
* Drill-down analysis

---

## 🛠️ Technology Stack

### Programming Language

* Python 3.10+

### Data Analysis

* Pandas
* NumPy

### Visualization

* Plotly
* Matplotlib
* Seaborn

### Machine Learning & Forecasting

* Scikit-learn
* Statsmodels
* ARIMA
* Linear Regression

### Development Environment

* Jupyter Notebook
* Google Colab
* VS Code

### Dataset

* Sample Superstore Sales Dataset

---

## 📸 Screenshots

### 📈 Monthly Sales Trend

![Monthly Sales Trend](screenshots/monthly-sales-trend.png)

### 🔥 Region vs Month Sales Heatmap

![Sales Heatmap](screenshots/region-month-heatmap.png)

### 🏆 Top Products

![Top Products](screenshots/top-products.png)

### 📊 ARIMA Sales Forecast

![Sales Forecast](screenshots/sales-forecast.png)

### 🔮 ML Sales Prediction

![ML Prediction](screenshots/ml-prediction.png)

### 💡 Business Insights

![Insights](screenshots/insights.png)

---

## 🏗️ Project Architecture

```text
sales-intelligence-dashboard/
│
├── data/
│   └── Sample - Superstore.csv
│
├── notebooks/
│   └── superstore_analysis.ipynb
│
├── screenshots/
│   ├── monthly-sales-trend.png
│   ├── region-month-heatmap.png
│   ├── top-products.png
│   ├── sales-forecast.png
│   ├── ml-prediction.png
│   └── insights.png
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🔄 Analytical Workflow

```text
Load Sales Dataset
        ↓
Data Cleaning & Preprocessing
        ↓
Feature Engineering
        ↓
KPI Generation
        ↓
Sales Trend Analysis
        ↓
Regional & Product Analysis
        ↓
ARIMA Forecasting
        ↓
Machine Learning Prediction
        ↓
Automated Business Insights
        ↓
Filtered Drill-Down Analysis
```

---

## 🧪 Testing

The project was tested across the complete analytics workflow:

* Dataset loading and encoding handling
* Date parsing and validation
* Feature engineering
* KPI calculations
* Monthly sales aggregation
* Region-month analysis
* Product ranking
* ARIMA forecasting
* Linear Regression prediction
* Automated insight generation
* Region and product filtering
* Plotly visualization rendering
* Complete notebook execution

The notebook was tested in both Google Colab and VS Code environments.

---

## 💻 Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/sales-intelligence-dashboard.git
cd sales-intelligence-dashboard
```

### 2. Create Virtual Environment

**Windows:**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
notebooks/superstore_analysis.ipynb
```

### 5. Run in VS Code

* Open the project folder in VS Code
* Install Python and Jupyter extensions
* Select the `venv` kernel
* Run all notebook cells

---

## 📦 Requirements

```txt
pandas
numpy
matplotlib
seaborn
plotly
statsmodels
scikit-learn
jupyter
ipykernel
```

---

## ⚙️ Environment Notes

* No API keys or secrets are required
* Dataset should be placed inside:

```text
data/Sample - Superstore.csv
```

For Plotly rendering in VS Code:

```python
import plotly.io as pio
pio.renderers.default = "vscode"
```

---

## 🌐 Deployment / Sharing

### Option 1 — Google Colab

https://colab.research.google.com/drive/1chwpm8CNzvYmp3q8izjCUB0Q3MkDM6uJ

### Option 2 — VS Code

Run the notebook locally using the Jupyter extension.

### Option 3 — Static HTML Report

Export the notebook using:

```bash
jupyter nbconvert --to html notebooks/superstore_analysis.ipynb
```

### Option 4 — Streamlit Dashboard

The analytics workflow can be extended into a Streamlit application for interactive dashboard-based analysis.

---

## 🎯 Project Objective

The main objective of this project is to demonstrate how raw transactional sales data can be transformed into meaningful business intelligence using Python.

The project combines:

* Data cleaning
* Feature engineering
* KPI analysis
* Interactive visualization
* Regional and product analysis
* Time-series forecasting
* Machine learning prediction
* Automated business insights

The focus is on solving practical business analytics problems rather than performing analysis only as a technical exercise.

---

## 📚 What I Learned

Through this project, I worked with:

* Data cleaning and preprocessing using Pandas
* Datetime feature engineering
* KPI development
* Sales trend analysis
* Interactive visualization using Plotly
* Pivot tables and heatmap analysis
* ARIMA time-series forecasting
* Machine learning using Linear Regression
* Automated business insight generation
* Notebook-based analytics workflows
* Data quality debugging
* Python environment setup
* Google Colab and VS Code workflows

---

## 🔮 Future Improvements

Potential future enhancements include:

* Streamlit interactive dashboard
* Advanced forecasting using Prophet or LSTM
* Customer segmentation using RFM analysis
* Profit and discount impact analysis
* Product recommendation system
* Automated Excel and PDF reports
* Scheduled analytics reports
* Cloud deployment

---

## 👩‍💻 Developer

**Pavithra**

Full-Stack Developer | AI & Data Science Graduate

This project was developed as a practical data analytics and business intelligence solution focused on transforming raw sales transactions into actionable insights through visualization, forecasting, and machine learning.
