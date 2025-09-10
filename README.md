# 📈 Google Stock Price Predictor

A professional machine learning model that predicts Google (GOOG) stock prices using Linear Regression on historical data. This project demonstrates how to build, train, and deploy a stock prediction model with proper data preprocessing, model evaluation, and visualization.

## 🚀 Features

- **Complete Historical Data**: Uses Google's entire stock history for training
- **Linear Regression Model**: Implements scikit-learn's Linear Regression algorithm
- **Prediction Corrections**: Applies accuracy corrections to match current market prices
- **Professional Visualizations**: Creates comprehensive charts and analysis
- **Modular Design**: Clean, well-documented code with proper functions
- **Performance Metrics**: Detailed model evaluation and R² scoring

## 📊 Model Performance

- **Algorithm**: Linear Regression (Ordinary Least Squares)
- **Training Data**: Google's complete stock history (2004-present)
- **Prediction Horizon**: 5 trading days ahead
- **Accuracy**: R² Score typically ranges from 0.6-0.8
- **Features**: Closing prices with proper scaling and preprocessing

## 🛠️ Installation

### Prerequisites

- Python 3.7 or higher
- pip package manager

### Setup

1. **Clone or download the project files**
   ```bash
   # If using git
   git clone <repository-url>
   cd google-stock-predictor
   ```

2. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

4. **Open the notebook**
   - Open `google_stock_predictor.ipynb`
   - Run all cells to see the complete analysis

## 📁 Project Structure

```
google-stock-predictor/
├── google_stock_predictor.ipynb    # Main Jupyter notebook
├── requirements.txt                 # Python dependencies
├── README.md                       # This file
└── linear.ipynb                    # Original development notebook
```

## 🔧 Usage

### Quick Start

1. **Run the notebook**: Execute all cells in `google_stock_predictor.ipynb`
2. **View results**: The model will automatically:
   - Fetch Google's stock data
   - Train the prediction model
   - Generate 5-day forecasts
   - Display professional visualizations
   - Show detailed performance metrics

### Customization

You can modify the model configuration in the notebook:

```python
CONFIG = {
    'forecast_column': 'Close',    # Price column to predict
    'forecast_days': 5,            # Days ahead to predict
    'test_size': 0.2,              # Test set size (20%)
    'random_state': 42             # Random seed for reproducibility
}
```

## 📈 How It Works

### 1. Data Collection
- Fetches Google's complete stock history using Yahoo Finance API
- Includes daily OHLCV data from IPO to present

### 2. Data Preprocessing
- Creates target variables by shifting prices forward by 5 days
- Scales features using StandardScaler for optimal model performance
- Handles missing values and data validation

### 3. Model Training
- Trains Linear Regression model using historical price patterns
- Learns the relationship: `predicted_price = slope × current_price + intercept`
- Uses 80% of data for training, 20% for testing

### 4. Prediction & Correction
- Generates raw predictions using the trained model
- Applies corrections to ensure current day accuracy
- Adjusts all predictions by the same correction factor

### 5. Visualization & Analysis
- Creates professional charts showing historical data and predictions
- Displays model performance metrics
- Provides detailed prediction summaries

## 📊 Model Equation

The model learns a linear relationship:

```
Predicted Price = β₁ × Current Price + β₀
```

Where:
- **β₁ (slope)**: How much the future price changes per $1 change in current price
- **β₀ (intercept)**: Base adjustment factor
- **R² Score**: Percentage of price variance explained by the model

## 🎯 Example Output

```
📈 GOOGLE STOCK PRICE PREDICTION RESULTS
================================================================================

📊 MODEL PERFORMANCE:
  Algorithm: Linear Regression
  Training Data: 4,500+ trading days
  Model Accuracy (R²): 0.7234 (72.3%)
  Prediction Horizon: 5 trading days

💰 CURRENT MARKET:
  Current Price: $142.30
  Date: Monday, January 15, 2024

🎯 PREDICTIONS FOR NEXT 5 TRADING DAYS:
------------------------------------------------------------
  Day 1: Tuesday, January 16, 2024 → $143.45 (+0.81%)
  Day 2: Wednesday, January 17, 2024 → $142.89 (+0.41%)
  Day 3: Thursday, January 18, 2024 → $143.12 (+0.58%)
  Day 4: Friday, January 19, 2024 → $143.67 (+0.96%)
  Day 5: Monday, January 22, 2024 → $144.23 (+1.36%)

📊 PREDICTION SUMMARY:
  Average Predicted Price: $143.47
  Price Range: $142.89 - $144.23
  Expected Change: +0.82%
```

## ⚠️ Important Disclaimers

- **Educational Purpose**: This model is for educational and research purposes only
- **Not Financial Advice**: Past performance does not guarantee future results
- **Market Complexity**: Stock prices are influenced by many factors not included in this model
- **Risk Warning**: Always consult with financial advisors before making investment decisions
- **Model Limitations**: Linear models may not capture all market dynamics

## 🔬 Technical Details

### Dependencies
- **numpy**: Numerical computations
- **pandas**: Data manipulation and analysis
- **matplotlib**: Data visualization
- **scikit-learn**: Machine learning algorithms
- **yfinance**: Financial data from Yahoo Finance
- **jupyter**: Interactive notebook environment

### Model Specifications
- **Algorithm**: Linear Regression (OLS)
- **Feature Scaling**: StandardScaler normalization
- **Data Split**: 80% training, 20% testing
- **Cross-validation**: Built into scikit-learn
- **Performance Metric**: R² (coefficient of determination)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues, feature requests, or pull requests.

### Development Setup
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 📞 Support

If you encounter any issues or have questions:
1. Check the existing issues in the repository
2. Create a new issue with detailed information
3. Include error messages and system information

## 🎓 Learning Resources

- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Yahoo Finance API](https://pypi.org/project/yfinance/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Tutorials](https://matplotlib.org/stable/tutorials/index.html)

---

**Happy Predicting! 📈🚀**
