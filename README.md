# Car Price Prediction Model

A comprehensive machine learning project for predicting car prices based on vehicle characteristics using multiple regression algorithms and advanced preprocessing techniques.

## Overview

This project implements a complete machine learning pipeline for car price prediction, including data exploration, feature engineering, model training, and evaluation. The pipeline evaluates multiple algorithms to identify the best-performing model for production deployment.

## Project Structure

```
CodeAlpha_price_pridiction_model/
├── Price_pridiction_model.ipynb      # Main Jupyter notebook with complete pipeline
├── practice.ipynb                     # Practice notebook for experimentation
├── dataset/
│   └── car_price_pridiction.csv       # Raw dataset
├── best_car_price_model.pkl           # Trained model artifact
├── scaler.pkl                         # Feature scaler artifact
├── car_price_model_report.txt         # Detailed technical report
└── README.md                          # This file
```

## Features

✨ **Data Processing**
- Numeric extraction from string columns
- Categorical variable encoding
- Missing value imputation
- Outlier removal using IQR method
- Feature scaling with StandardScaler

🤖 **Model Evaluation**
- Linear Regression
- Ridge Regression
- Lasso Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- XGBoost

📊 **Visualization**
- Price distribution analysis
- Correlation heatmaps
- Price analysis by fuel type and transmission
- Feature importance plots
- Actual vs predicted scatter plots
- Model comparison charts

🔧 **Hyperparameter Optimization**
- GridSearchCV for Random Forest tuning
- Cross-validation scoring
- Parameter grid search

## Installation

### Requirements
- Python 3.7+
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- xgboost (optional)
- joblib

### Setup

```bash
# Install required packages
pip install pandas numpy scikit-learn matplotlib seaborn xgboost joblib

# Navigate to project directory
cd CodeAlpha_price_pridiction_model
```

## Usage

### Running the Pipeline

```bash
# Launch Jupyter Notebook
jupyter notebook Price_pridiction_model.ipynb
```

### Key Pipeline Steps

1. **Data Loading** - Load and explore the dataset
2. **Feature Engineering** - Extract and create features
3. **Data Cleaning** - Handle missing values and outliers
4. **Encoding** - Encode categorical variables
5. **Scaling** - Normalize numerical features
6. **Model Training** - Train multiple algorithms
7. **Model Evaluation** - Compare performance metrics
8. **Hyperparameter Tuning** - Optimize best model
9. **Visualization** - Generate analysis plots
10. **Report Generation** - Create comprehensive documentation

## Model Performance

### Best Model Results
- **Algorithm**: Random Forest (tuned)
- **Performance Metric**: R² Score
- **Mean Absolute Error (MAE)**: Price prediction error in Lakhs
- **Root Mean Squared Error (RMSE)**: Prediction deviation
- **Cross-Validation Score**: Model generalization capability

### Model Comparison

| Model | R² Score | MAE | RMSE | CV R² |
|-------|----------|-----|------|-------|
| Linear Regression | - | - | - | - |
| Ridge | - | - | - | - |
| Lasso | - | - | - | - |
| Decision Tree | - | - | - | - |
| Random Forest | - | - | - | - |
| Gradient Boosting | - | - | - | - |
| XGBoost | - | - | - | - |

*Note: Run the notebook to populate actual values*

## Data Insights

### Dataset Information
- **Original Records**: Before cleaning
- **Cleaned Records**: After preprocessing
- **Training Samples**: 80% of cleaned data
- **Test Samples**: 20% of cleaned data

### Key Features
1. Location
2. Fuel Type
3. Transmission Type
4. Owner Type
5. Brand
6. Mileage (KM/L)
7. Engine (CC)
8. Power (BHP)
9. New Price (Lakh)
10. Car Age (Years)

### Important Findings

1. **Data Quality**: Outlier removal improved model robustness significantly
2. **Model Selection**: Tree-based models outperformed linear models for this dataset
3. **Feature Importance**: Engine power and mileage are key price predictors
4. **Cross-Validation**: Model generalizes well to unseen data
5. **Prediction Accuracy**: MAE represents reasonable error margin relative to average price

## Generated Artifacts

### Model Files
- `best_car_price_model.pkl` - Trained Random Forest model
- `scaler.pkl` - Fitted feature scaler for preprocessing

### Visualizations
- `price_distribution.png` - Target variable distribution
- `correlation_heatmap.png` - Feature correlation analysis
- `price_by_fuel.png` - Price breakdown by fuel type
- `price_by_transmission.png` - Price breakdown by transmission
- `model_comparison.png` - Model performance comparison
- `feature_importance.png` - Feature importance ranking
- `actual_vs_predicted.png` - Prediction accuracy visualization

### Reports
- `car_price_model_report.txt` - Comprehensive technical report
- `README.md` - Project documentation (this file)

## Making Predictions

### Using the Saved Model

```python
import joblib
import pandas as pd
from sklearn.preprocessing import StandardScaler

# Load model and scaler
model = joblib.load('best_car_price_model.pkl')
scaler = joblib.load('scaler.pkl')

# Prepare your data
# Make sure features match training data structure and order
new_car_data = pd.DataFrame({
    'Location': [encoded_location],
    'Fuel_Type': [encoded_fuel],
    'Transmission': [encoded_transmission],
    # ... other features
})

# Normalize features
new_car_scaled = scaler.transform(new_car_data)

# Make prediction
predicted_price = model.predict(new_car_scaled)
print(f"Predicted Price: {predicted_price[0]:.2f} Lakh")
```

## Recommendations

1. **Production Deployment**: Deploy the tuned Random Forest model for real-world predictions
2. **Performance Monitoring**: Track model accuracy with new data periodically
3. **Feature Enhancement**: Collect additional vehicle features for improved predictions
4. **Model Retraining**: Retrain quarterly with updated market data
5. **Data Collection**: Use feature importance scores to guide focused data collection

## Technical Stack

| Component | Technology |
|-----------|-----------|
| Data Processing | pandas, numpy |
| Machine Learning | scikit-learn |
| Gradient Boosting | xgboost |
| Visualization | matplotlib, seaborn |
| Model Persistence | joblib |
| Notebook Environment | Jupyter |

## Preprocessing Pipeline

```
Raw Data
   ↓
[Numeric Extraction]
   ↓
[Feature Engineering]
   ↓
[Missing Value Imputation] (Median strategy)
   ↓
[Categorical Encoding] (LabelEncoder)
   ↓
[Outlier Removal] (IQR method)
   ↓
[Feature Scaling] (StandardScaler)
   ↓
[Train-Test Split] (80-20)
   ↓
Clean Data Ready for Modeling
```

## Performance Metrics Explained

- **R² Score**: Proportion of variance explained (0-1, higher is better)
- **MAE**: Average absolute difference between predicted and actual values
- **RMSE**: Root mean squared error, penalizes larger errors more
- **Cross-Validation Score**: Model performance across multiple data folds

## Future Enhancements

- [ ] Implement ensemble voting strategy
- [ ] Add feature selection/elimination techniques
- [ ] Deploy as REST API
- [ ] Add real-time prediction dashboard
- [ ] Implement model versioning system
- [ ] Add automated retraining pipeline

## Troubleshooting

### Common Issues

**Issue**: XGBoost import error
- **Solution**: Install XGBoost with `pip install xgboost`

**Issue**: Missing dataset file
- **Solution**: Ensure `dataset/car_price_pridiction.csv` exists in project directory

**Issue**: Memory errors with large dataset
- **Solution**: Reduce dataset size or increase available system memory

## Contributing

This project welcomes improvements and enhancements. Areas for contribution:

- Feature engineering improvements
- Algorithm optimizations
- Visualization enhancements
- Documentation updates
- Bug fixes

## License

This project is developed for educational and training purposes.

## Author

**CodeAlpha** - Machine Learning Project Series

## Contact & Support

For questions, issues, or suggestions, please refer to the project documentation or contact the development team.

---

**Last Updated**: May 2026  
**Model Version**: 1.0  
**Status**: Production Ready ✅
# CodeAlpha_PRICE_PRICDTION_MODEL
