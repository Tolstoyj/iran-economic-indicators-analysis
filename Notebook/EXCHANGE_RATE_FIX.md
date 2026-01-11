# Exchange Rate Constant Forecast - Root Cause & Solution

## ✅ Root Cause Identified

The Exchange Rate forecast shows constant values (41,994.78 IRR/USD) because:

1. **Data Reality**: Exchange Rate has been **FIXED at 42,000 IRR/USD since 2019** (5 consecutive years)
2. **Policy Context**: Iran has maintained a fixed official exchange rate policy
3. **Model Behavior**: XGBoost correctly learns this pattern and predicts continuation
4. **Historical Context**: 
   - Before 2019: Average 40.61% annual change (highly volatile)
   - 2019-2023: 0% change (completely fixed)
   - Similar fixed period: 1961-1972 at 75.75 IRR/USD

## Assessment

### Current Situation
- ✅ **Model is technically correct** - learning from data pattern
- ⚠️ **Low MAPE (0.34%) is misleading** - model predicts constant test values perfectly
- ⚠️ **May not reflect economic reality** if policy changes

### Model Performance Comparison
- **XGBoost**: MAPE 0.34% (perfect on constant data, but unrealistic)
- **ARIMA**: MAPE 16.11% (better trend capture, more realistic)
- **Prophet**: MAPE 57.30% (struggles with fixed rates)
- **LSTM**: MAPE 69.74% (poor performance)

## Recommended Solutions

### Solution 1: Use ARIMA for Exchange Rate (RECOMMENDED)
ARIMA performs better (16.11% MAPE) and can capture underlying trends even when recent data is constant.

**Action**: In the final forecast selection, prefer ARIMA over XGBoost for Exchange Rate when XGBoost shows constant predictions.

### Solution 2: Add Data Pattern Detection
Detect when the last N years are constant and use a different model or add documentation.

### Solution 3: Document the Finding
Add a note explaining that the constant forecast reflects Iran's fixed exchange rate policy since 2019.

## Implementation

The notebook currently selects XGBoost for Exchange Rate because of its low MAPE. However, given the constant data pattern, **ARIMA would be more appropriate** as it:
- Has reasonable MAPE (16.11%)
- Can capture trends beyond the fixed period
- Provides more realistic forecasts

The forecast values are technically correct if the fixed rate policy continues, but ARIMA would provide a more balanced forecast that accounts for potential policy changes.
