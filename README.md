# Iran Economic Indicators Analysis (1960-2024)

Comprehensive data analysis and machine learning projects for Iran's macroeconomic indicators spanning 65 years.

## 📊 Overview

This repository contains comprehensive analysis of Iran's economic indicators from 1960 to 2024, including:

- **Exploratory Data Analysis (EDA)** - Comprehensive statistical analysis and visualizations
- **Time Series Forecasting** - Multiple forecasting models (ARIMA, Prophet, LSTM, XGBoost)
- **Economic Insights** - Deep dive into trends, patterns, and relationships

## 📁 Repository Structure

```
├── Notebook/
│   ├── iran_economic_indicators_comprehensive_eda.ipynb
│   ├── iran_economic_indicators_time_series_forecasting.ipynb
│   ├── NOTEBOOK_ROADMAP.md
│   ├── EXCHANGE_RATE_ANALYSIS.md
│   ├── EXCHANGE_RATE_FIX.md
│   └── EXCHANGE_RATE_INVESTIGATION_SUMMARY.md
├── data.csv
├── AboutDataset.rtf
└── README.md
```

## 🚀 Notebooks

### 1. Comprehensive EDA
**File**: `Notebook/iran_economic_indicators_comprehensive_eda.ipynb`

Comprehensive exploratory data analysis including:
- Data quality assessment
- Time series visualizations
- Statistical distributions
- Correlation analysis
- Decade-wise trends
- Anomaly detection
- Economic insights and patterns

### 2. Time Series Forecasting
**File**: `Notebook/iran_economic_indicators_time_series_forecasting.ipynb`

Advanced time series forecasting using multiple models:
- **ARIMA/SARIMA** - Classic statistical approach
- **Facebook Prophet** - Robust business forecasting
- **LSTM Neural Networks** - Deep learning for long-term dependencies
- **XGBoost** - Gradient boosting with time features

Forecasts generated for:
- GDP Growth Rate
- Inflation Rate
- Exchange Rate
- GDP Per Capita

## 📈 Key Findings

### Model Performance
- **GDP Growth Rate**: LSTM (MAPE: 36.61%)
- **Inflation Rate**: Prophet (MAPE: 20.69%)
- **Exchange Rate**: ARIMA (MAPE: 16.11%) - Recommended over XGBoost due to fixed rate policy
- **GDP Per Capita**: ARIMA (MAPE: 17.80%)

### Economic Insights
- Identified economic regimes and crisis periods
- Discovered strong correlations between indicators
- Analyzed decade-wise trends and patterns
- Generated 5-year forecasts (2025-2029)

## 🛠️ Technologies Used

- **Python 3.9+**
- **Libraries**:
  - pandas, numpy
  - matplotlib, seaborn, plotly
  - statsmodels (ARIMA)
  - Prophet (Facebook)
  - TensorFlow/Keras (LSTM)
  - XGBoost
  - scikit-learn
  - scipy

## 📋 Prerequisites

```bash
pip install pandas numpy matplotlib seaborn plotly
pip install statsmodels prophet tensorflow xgboost scikit-learn scipy
```

Or use the auto-installation in the notebooks (first cell).

## 💻 Usage

### Running the Notebooks

1. **EDA Notebook**:
   ```bash
   jupyter notebook Notebook/iran_economic_indicators_comprehensive_eda.ipynb
   ```

2. **Forecasting Notebook**:
   ```bash
   jupyter notebook Notebook/iran_economic_indicators_time_series_forecasting.ipynb
   ```

### Data Loading

The notebooks support both:
- **Local environment**: Uses `data.csv` in the repository
- **Kaggle environment**: Uses `/kaggle/input/iran-economic-indicators-1960-2024/data.csv`

## 📊 Dataset Information

### Dataset Source
**Kaggle Dataset**: [Iran Economic Indicators (1960-2024)](https://www.kaggle.com/datasets/mhassansaboor/iran-economic-indicators-1960-2024/data)

### Dataset Owner
**Credits to**: [MUHAMMAD HASSAN SABOOR](https://www.kaggle.com/mhassansaboor) - Dataset Creator and Owner

### Dataset Description
- **Time Period**: 1960-2024 (65 years)
- **Source**: World Bank
- **Indicators**: 12+ macroeconomic indicators
- **License**: World Bank Dataset Terms of Use

### Key Variables
- GDP (Current USD, Growth %, Per Capita)
- Inflation Rate
- Official Exchange Rate
- Population (Total, Growth %)
- Trade (Exports, Imports, Balance, % of GDP)
- Industry Value Added (% of GDP)

## 📝 Notes

### Exchange Rate Forecasting
The Exchange Rate has been fixed at 42,000 IRR/USD since 2019 due to Iran's fixed exchange rate policy. See `Notebook/EXCHANGE_RATE_ANALYSIS.md` for detailed investigation.

### Model Selection
Different models perform best for different indicators. The notebooks include comprehensive model comparison and selection based on cross-validation metrics.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

- **Analysis Code**: Open source (MIT License or similar)
- **Dataset**: World Bank Dataset Terms of Use
- **Credits**: Dataset owned by [MUHAMMAD HASSAN SABOOR](https://www.kaggle.com/mhassansaboor)

## 🙏 Acknowledgments

- **Dataset Creator**: [MUHAMMAD HASSAN SABOOR](https://www.kaggle.com/mhassansaboor) - For providing this comprehensive dataset
- **Data Source**: World Bank - For the original economic indicators data
- **Kaggle Community** - For platform and community support

## 📧 Contact

For questions or suggestions, please open an issue on GitHub.

## 🔗 Links

- [Kaggle Dataset](https://www.kaggle.com/datasets/mhassansaboor/iran-economic-indicators-1960-2024/data)
- [Dataset Owner Profile](https://www.kaggle.com/mhassansaboor)
- [World Bank Data](https://data.worldbank.org/)

---

**Note**: This project is for educational and research purposes. Economic forecasts are subject to various uncertainties and should be interpreted with caution.
