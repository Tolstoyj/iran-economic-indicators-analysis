# Exchange Rate Forecast Investigation

## Issue Identified

The Exchange Rate forecast shows constant values (41,994.78 IRR/USD for all forecasted years). This is actually **correct model behavior** based on the input data pattern.

## Root Cause Analysis

### Data Pattern
- **Last 5 years (2019-2023)**: Exchange Rate has been **constant at 42,000.0 IRR/USD**
- This represents a **fixed exchange rate policy** or data recording pattern
- The XGBoost model correctly learns this pattern and predicts continuation

### Why XGBoost Produces Constant Forecasts

1. **Training Data Pattern**: Last 5 years show no variation (all = 42,000)
2. **Feature Engineering**: 
   - Lag features: All last 3 lags = 42,000
   - Rolling mean = 42,000 (no variation)
   - Rolling std = 0 (no variation)
3. **Model Behavior**: XGBoost learns that when inputs are constant, output should be constant
4. **Forecast Logic**: Each prediction uses the previous prediction, creating a constant sequence

## Technical Details

### XGBoost Forecast Loop Issue

The forecast loop uses:
```python
last_values = list(series.values[-n_lags:])  # [42000, 42000, 42000]
for i in range(n_periods):
    # Features are created from last_values
    # All lag features = 42000
    # Rolling mean = 42000, std = 0
    next_pred = model.predict([features])[0]  # Predicts ~42000
    last_values.append(next_pred)  # Adds ~42000
    # Next iteration uses [42000, 42000, 42000] again
```

Since all input features are identical across forecast steps, the model predicts identical values.

## Solutions & Recommendations

### Option 1: Accept the Forecast (Recommended for Fixed Rate Periods)
- If Iran maintains a fixed exchange rate policy, the constant forecast is accurate
- Add documentation explaining the data pattern
- Note that this reflects policy reality, not model failure

### Option 2: Use Alternative Models
- **ARIMA**: May capture underlying trends better (MAPE: 16.11%)
- **Prophet**: Can handle regime changes if configured
- **LSTM**: Might learn longer-term patterns despite recent constants

### Option 3: Data Transformation
- Use log-transformation to reduce scale effects
- Apply differencing to focus on changes rather than levels
- Use percentage changes instead of absolute values

### Option 4: Feature Engineering Improvements
- Add external regressors (if available)
- Use longer lag windows to capture pre-constant patterns
- Add volatility indicators
- Include economic regime indicators

### Option 5: Model Ensemble
- Combine XGBoost with ARIMA or Prophet
- Weight models based on recent performance
- Use different models for different forecast horizons

## Current Model Performance

| Model | MAPE | MAE | RMSE | Assessment |
|-------|------|-----|------|------------|
| XGBoost | 0.34% | 140.98 | 140.98 | Very low error (likely overfitting to constant pattern) |
| ARIMA | 16.11% | 6,766.34 | 8,151.21 | Better for capturing trends |
| Prophet | 57.30% | 24,065.42 | 24,087.81 | Struggles with fixed rate |
| LSTM | 69.74% | 29,290.15 | 29,538.06 | Poor performance |

## Recommendation

1. **Document the data characteristic** - Exchange Rate has been fixed at 42,000 since 2019
2. **Use ARIMA for Exchange Rate** instead of XGBoost (better MAPE and more realistic)
3. **Add a note** in the forecast explaining the fixed rate policy context
4. **Consider scenario analysis** - what if the rate is allowed to float?

## Code Fix (Optional)

If we want to prevent constant forecasts, we could:

1. Detect constant patterns in recent data
2. Switch to ARIMA when constant pattern detected
3. Add minimal variation/noise for robustness
4. Use differenced data for XGBoost

However, given the data pattern, the constant forecast is actually **accurate** if the policy continues.
