# Exchange Rate Constant Forecast - Investigation Summary

## 🔍 Root Cause

**Issue**: Exchange Rate forecast shows constant values (41,994.78 IRR/USD for all years)

**Cause**: 
1. Exchange Rate has been **FIXED at 42,000 IRR/USD since 2019** (5 consecutive years)
2. This reflects Iran's **fixed exchange rate policy**
3. XGBoost model correctly learns this pattern and predicts continuation
4. The extremely low MAPE (0.34%) is misleading - it's perfect because test data is also constant

## 📊 Data Evidence

### Historical Pattern
- **1961-1972**: Fixed at 75.75 IRR/USD (12 years)
- **Before 2019**: Highly volatile (avg 40.61% annual change)
- **2019-2023**: Fixed at 42,000 IRR/USD (5 years, current policy)

### Model Performance
| Model | MAPE | Assessment |
|-------|------|------------|
| XGBoost | 0.34% | Perfect on constant data, but unrealistic for policy changes |
| ARIMA | 16.11% | Better trend capture, more realistic |
| Prophet | 57.30% | Struggles with fixed rates |
| LSTM | 69.74% | Poor performance |

## ✅ Solution Options

### Option 1: Accept & Document (Recommended)
- Add note explaining fixed rate policy since 2019
- Explain that constant forecast reflects current policy
- Mention that if policy changes, forecasts would need updating

### Option 2: Use ARIMA Instead
- Switch to ARIMA for Exchange Rate (better MAPE: 16.11%)
- More realistic forecasts that account for potential policy changes
- Better captures underlying economic trends

### Option 3: Add Pattern Detection
- Detect constant patterns in recent data
- Automatically prefer ARIMA when constant pattern detected
- More robust model selection

## 📝 Recommendation

**Use ARIMA for Exchange Rate forecasts** because:
1. More realistic (16.11% MAPE vs 0.34% on constant data)
2. Better captures underlying trends
3. Accounts for potential policy changes
4. More appropriate for economic forecasting

The constant XGBoost forecast is technically correct if the fixed rate policy continues, but ARIMA provides a more balanced forecast that considers economic reality.

## 🎯 Conclusion

**The model is working correctly** - it's learning from the data pattern. The issue is that the data reflects a fixed policy, not a model failure. For more realistic economic forecasting, ARIMA should be preferred for Exchange Rate.
